# `telegram-bridge` 상세 설계 명세서

> 이 문서는 원본 저장소의 소스코드를 직접 전달하지 않고도 다른 AI 에이전트가 동일한 유즈케이스, 보안 경계, 프로토콜, 운영 흐름을 독립적으로 구현·재현할 수 있도록 작성한 클린룸 설계 명세서입니다.  
> 기준 버전: `v0.12.0` (저장소 커밋 기준 UX 기능 포함).  
> 짝 문서: 작업 구역 운영 규칙은 [telegram-bot-design.md](./telegram-bot-design.md)를 참고하세요.

---

## 1. 목적, 핵심 원칙 및 아키텍처 개요

### 1.1 핵심 설계 원칙
1. **무의존 런타임**: Python `>= 3.14` 표준 라이브러리만 사용해 데몬·CLI·IPC·어댑터를 구현한다(외부 런타임 패키지 0개).
2. **에이전트·모델 100% 비의존 코어**: Python 코어 코드에 특정 에이전트 이름, 모델명, 프로바이더명, 개인 경로를 하드코딩하지 않는다. 모든 에이전트 연동은 범용 설정 기반 `command` 어댑터, HTTP 호환 `chat_http` 어댑터, `module:Class` 플러그인, 선택적 외부 TOML 프리셋으로 해결한다.
3. **1 봇 = 1 토큰 = 1 프로세스 = 1 고정 에이전트**: 봇마다 독립된 OS 프로세스(`systemd` 템플릿 인스턴스)와 고유 BotFather 토큰을 갖는다. 채팅에서는 해당 에이전트가 제공하는 모델·사고 수준만 전환한다.
4. **기본 보안(Secure by Default)**:
   - 1:1 `private` 채팅만 허용하며 `from.id`(`user_id`) 기준으로 소유자를 검증한다.
   - `init-bot` 기본 동작은 랜덤 24자 페어링 코드 자동 생성이다.
   - `TokenGuard`가 모든 외부 출력·로그·에러·CLI 출력·자식 프로세스 환경변수에서 토큰 유출을 차단한다.
   - 재시작/크래시 시 중복 실행을 막는 **at-most-once** offset 커밋을 적용한다.
5. **로컬 환경 정보 분리**: 운영자 계정, 서비스 계정, 봇 ID, 토큰, 페어링 코드, 개인 경로는 저장소와 코어 코드에 두지 않고, gitignore된 로컬 프로필(`.local/install.json`, `0600`)·환경변수·CLI 플래그로만 주입한다.
6. **3가지 배포 모드 호환**: 동일한 설정 스키마와 채팅 명령으로 ① 단일 사용자 모드(`systemd --user`), ② 전용 시스템 계정 모드(`tgbot`), ③ 2-UID 권한 분리 모드(`tgbridge` 컨트롤 플레인 ↔ `tgbot` 워커)를 지원한다.

### 1.2 전체 아키텍처 (2-UID 분리 모드 기준)

```mermaid
flowchart LR
    TG["Telegram Bot API"] <-->|"Long Polling / HTTPS"| CP["tgbridge Control Plane\n(adapter=worker)"]
    CP -->|"상태/소유자/대화 저장"| ST["/var/lib/tgbridge/state/<id>"]
    CP -->|"토큰 읽기 + TokenGuard"| TK["/etc/telegram-bridge/tokens/<id>"]
    CP <-->|"AF_UNIX + SO_PEERCRED\nLength-Prefixed JSON v1"| WK["tgbot Worker Server\n(command adapter)"]
    WK -->|"shell=False, 새 프로세스 그룹"| CLI["Agent CLI Subprocess"]
    CLI -->|"stream-json / ndjson / text"| WK
    EXT["외부 프로듀서 CLI"] -->|"telegram-bridge notify"| CP
    CP -.->|"선택: 로컬 STT HTTP"| ASR["Loopback Whisper ASR\n127.0.0.1:52625"]
```

---

## 2. 유즈케이스 카탈로그

| ID | 유즈케이스 | 핵심 동작 |
| :--- | :--- | :--- |
| UC-01 | 봇 초기화 및 소유자 등록 | `init-bot`으로 랜덤 24자 페어링 코드가 포함된 `bot.toml`(`0600`) 생성 → 토큰 저장·`getMe` 검증 → 개인 채팅 `/start <code>` 1회로 소유자 등록(실패 누적 시 잠금). |
| UC-02 | 프롬프트 실행 및 취소 | 백그라운드 단일 슬롯 실행(선택적 대기열 `queue_size`), 타이핑 표시, `/cancel` 시 프로세스 그룹 `SIGTERM→SIGKILL` 종료. |
| UC-03 | 실시간 한 줄 진행 상태 | 에이전트 스트림 이벤트를 설정 기반 `progress_rules`로 매칭, 델타 버퍼링으로 완전한 문장만 추출, 최소 1.5초 간격 `editMessageText`, 종료 시 완료/취소/오류 확정. |
| UC-04 | 모델 및 사고 수준 전환 | `/models`·`/model <id\|alias\|index>`(TTL 캐시 + 강제 갱신), `/thinking [level\|default]`(alias `/effort`), 인라인 버튼 지원. 비호환 사고 수준 자동 정리. |
| UC-05 | 대화 보존 및 메타데이터 관리 | `/new [name]`으로 기존 세션을 비파괴 보존 후 새 대화 시작, `/resume`으로 복귀, `/rename`, `/delete`, `/pin`/`/unpin`, `/archive`/`/unarchive`, `/memo`, `/export`(Markdown 문서). |
| UC-06 | 답장 컨텍스트 및 첨부파일 | 답장 대상 메시지 요약(최대 400자) 자동 프리펜드. 사진/문서 첨부를 `<workdir>/.telegram_attachments/`(`0700`/`0600`)에 다운로드 후 실행 뒤 자동 삭제. |
| UC-07 | 음성 메시지 STT 연동 | `[voice].enabled = true`일 때 Telegram 음성 파일 다운로드 → 로컬 OpenAI 호환 STT HTTP 엔드포인트 전송 → 인식 텍스트를 에코(선택) 후 프롬프트로 실행. |
| UC-08 | HTML 서식 출력 | `[features].html_formatting = true` 시 Markdown을 Telegram HTML로 안전 변환(청킹 선행), Telegram HTTP 400 시 평문 자동 폴백. |
| UC-09 | 외부 능동 알림(`notify`) | 외부 프로듀서가 토큰·소유자 ID를 몰라도 `--text`/`--file`/`--stdin`으로 봇 소유자에게 안전하게 청킹 전송(`--dry-run`, `--json` 지원). |
| UC-10 | 런타임 후속 능동 발화 | `[proactive].enabled = true`이고 어댑터가 지원할 때(`chat_http`), 턴 종료 후 후속 메시지 스케줄링 및 유휴 시 정오 폴백 발화. |
| UC-11 | 토큰 유출 방어 | 원문/시크릿/URL인코딩/Base64/Hex/역순/구분자 난독화/Bot API URL 패턴 차단(`block`) 또는 마스킹(`redact`), 형제 봇 토큰 교차 보호, 자식 env 정화. |
| UC-12 | 2-UID 권한 분리 | `tgbridge`(토큰·상태·폴링)와 `tgbot`(에이전트 실행)를 다른 UID로 분리해 프롬프트 인젝션 시에도 토큰·소유자 상태·브리지 메모리 접근을 커널 수준에서 차단. |
| UC-13 | 안전한 토큰 설정/교체 | `set-token.sh`가 TTY 숨김 입력, SHA-256 중복 경고, `getMe` 단독 검증 실패 시 자동 롤백, 권한(`0600`/`0640`) 유지, 서비스 재시작 수행. |
| UC-14 | 대화형 봇 추가 및 이전 | `add-bot.sh` 8단계 마법사, `setup-tgbot.sh`의 `cutover`/`rollback`/`migrate-split`/`isolation`/`verify`/`uninstall`. |
| UC-15 | 로컬 상태 점검 | `doctor`(오프라인 로컬 헬스체크), `validate`(전체/토큰 단독 검증), `probe`/`configure`(읽기 전용 탐지 및 `.local/install.json` 작성). |

---

## 3. 논리 모듈 구조

타 에이전트가 구현 시 아래 책임 단위로 모듈을 분리한다.

| 논리 모듈 | 책임 |
| :--- | :--- |
| `config` | `bot.toml`·`worker.toml` 파싱/검증, 프리셋 딥머지, 알 수 없는 키 경고, 봇 디렉터리 탐색 |
| `presets` | 프리셋 디렉터리 우선순위 탐색, 이름/경로 해석, 중첩 프리셋 차단 |
| `state` | 원자적 상태 파일 영속화(`RLock`+`fsync`+`0600`+`os.replace`), `schema_version=1`, 자동 백업, `reconcile_agent` |
| `auth` | `private` 채팅 검증, 고정/동적 소유자 인증, `hmac.compare_digest` 페어링 코드 검증, 메모리 기반 무차별 대입 잠금 |
| `security` | `TokenGuard`(다중 난독화 패턴 탐지, `block`/`redact`, 형제 토큰 스캔, env 정화) |
| `telegram_api` | stdlib `urllib` 기반 Bot API 클라이언트(`getMe`, `getUpdates`, `sendMessage`, `editMessageText`, `sendDocument`, `sendChatAction`, `setMyCommands`, `answerCallbackQuery`, `getFile`, `download_file`), 재시도, HTML→평문 폴백 |
| `formatting` | 평문/HTML 청킹, 제한적 Markdown→Telegram HTML 변환, 답장 컨텍스트 포맷터 |
| `keyboards` | 인라인 키보드 빌더 및 `callback_data`(<=64B) 코덱, 대화 8자 해시 토큰 |
| `attachments` | 사진/문서 선택, 크기 제한 스트리밍 다운로드, 안전한 파일명 정제, `O_EXCL\|O_NOFOLLOW` 저장 및 정리 |
| `stt` | 로컬 OpenAI 호환 `/v1/audio/transcriptions` 멀티파트 HTTP 클라이언트 |
| `progress` | `ProgressRule` 검증, `ProgressExtractor` 델타 누적, `summarize_one_sentence`, ANSI/제어문자 정제, `ProgressUpdater` 스로틀 편집 |
| `model_catalog` | TTL 모델 캐시, `allowed_models` 필터링, 인덱스/별칭 해석, 사고 수준 검증 및 모델 변경 시 사고 수준 조정 |
| `conversations` | `conversations.json` v1 관리, 자동 명명, 정렬/검색, 핀/보관/메모/이름변경/삭제/Markdown 내보내기, 레거시 편입 |
| `prompt_runner` | 단일 슬롯 백그라운드 실행, 선택적 대기열, 타이핑 표시, 진행 상태 연동, 취소/종료 처리 |
| `proactive` | 외부 `notify`용 입력 읽기·크기/청크 검증·전송 |
| `runtime` | `bot`(폴링 루프·백오프·at-most-once·능동 스케줄링·시그널), `commands`(명령/콜백/음성/첨부 라우터), `state`(기동 시 스키마·에이전트 정합) |
| `adapters/base` | `AgentAdapter` 추상 계약, `ModelInfo`, `AgentResponse`, `AdapterError`, `module:Class` 동적 로딩 |
| `adapters/process` | `ProcessRunner`, `start_new_session=True`, 프로세스 그룹 종료 에스컬레이션, 스트리밍 리더 스레드 |
| `adapters/command*` | 설정 기반 범용 CLI 어댑터(옵션 파싱, 템플릿 스플라이싱, 모델 탐색/별칭, 사고 수준, 출력 파싱, 세션 관리, 실행) |
| `adapters/chat_http` | OpenAI 호환 `/v1/chat/completions` 직접 채팅 어댑터 + 슬라이딩 히스토리 + 능동 스케줄링 메서드 |
| `worker_protocol` / `worker_server` / `worker_session` / `adapters/worker` | 2-UID 분리 모드용 길이 프리픽스 JSON IPC v1, 양방향 `SO_PEERCRED`, systemd 소켓 액티베이션, 진행 상태 스트리밍 |
| `cli` / `provisioning` / `migration` | 12개 CLI 서브커맨드, 로컬 프로필 `probe`/`configure`, 단일→분리 설정 분할기 |

---

## 4. 설정 스키마 명세 (`bot.toml` 및 `worker.toml`)

최상위 허용 테이블: `bot`, `agent`, `security`, `voice`, `proactive`, `features`.  
`bot.toml`에서는 `[bot]`과 `[agent]`가 필수다. 알 수 없는 최상위/섹션 키는 오류로 중단하지 않고 정렬된 `config_warnings` 목록에 모아 기동 로그에 경고로 출력한다.

### 4.1 `[bot]`
| 키 | 타입 | 필수 | 기본값 | 검증/규칙 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `str` | 선택 | `bot_dir.name` | `^[A-Za-z0-9_-]{1,32}$` |
| `name` | `str` | 선택 | `id` | strip 후 비어 있지 않음 |
| `token_file` | `str` | **필수** | — | `bot_dir` 기준 해석, **`follow_symlinks=False`**(심볼릭 링크 디렉터리에서 형제 토큰 스캔 유지) |
| `workdir` | `str` | 선택 | `bot_dir` | `follow_symlinks=True` |
| `state_dir` | `str` | 선택 | `~/.local/state/telegram-bridge/<bot_id>` | `follow_symlinks=True` |
| `timeout_seconds` | `int` | 선택 | `1800` | 양의 정수 (`bool` 거부) |
| `poll_seconds` | `int` | 선택 | `50` | 양의 정수 |
| `owner_user_id` | `int` | 선택 | `None` | 지정 시 양의 정수 |
| `pairing_code` | `str` | 선택 | `""` | 비어 있지 않으면 `^[\x21-\x7e]{12,128}$` (공백 없는 출력 가능 ASCII 12~128자) |

### 4.2 `[agent]`
`preset`이 있으면 프리셋 TOML의 `[agent]` 위에 봇의 `[agent]`를 비파괴 딥머지한다(프리셋 안에 또 다른 `preset` 참조는 금지).

| 키 | 타입 | 기본값 | 규칙 |
| :--- | :--- | :--- | :--- |
| `preset` | `str` | `""` | `/`, `\`, `~`, `.`로 시작하거나 `.toml`로 끝나면 파일 경로; 아니면 `^[A-Za-z0-9_-]{1,64}$` |
| `name` | `str` | 프리셋 파일명 stem | 프리셋이 없으면 필수 |
| `adapter` | `str` | `name`에 `:` 포함 시 `name`, 아니면 `"command"` | `"command"`, `"chat_http"`, `"worker"`, 또는 `"module.path:ClassName"` |
| `default_model` | `str` | `""` | `allowed_models`가 비어 있지 않으면 필수이며 목록에 포함돼야 함 |
| `default_thinking_level` | `str` | `""` | 초기 사고 수준 |
| `allowed_models` | `list[str]` | `[]` | 모든 원소가 비어 있지 않은 문자열 |
| `model_cache_ttl_seconds` | `int` | `300` | 양의 정수 |
| `options` | `table` | `{}` | 어댑터별 옵션 (봇·프리셋 모두 테이블 타입 필수) |

### 4.3 `[security]`
| 키 | 타입 | 기본값 | 규칙 |
| :--- | :--- | :--- | :--- |
| `token_leak_action` | `str` | `"block"` | `"block"` 또는 `"redact"` |
| `protect_sibling_tokens` | `bool` | `true` | `token_file` 부모 디렉터리의 다른 토큰 파일도 감시 |

### 4.4 `[voice]`
| 키 | 타입 | 기본값 | 규칙 |
| :--- | :--- | :--- | :--- |
| `enabled` | `bool` | `false` | 로컬 STT 활성화 |
| `endpoint` | `str` | `"http://127.0.0.1:52625/v1/audio/transcriptions"` | `http://` 또는 `https://` + non-empty netloc |
| `model` | `str` | `"whisper-v3:turbo"` | 비어 있지 않음 |
| `language` | `str` | `"ko"` | 빈 문자열 허용 |
| `max_bytes` | `int` | `20971520` (20 MiB) | 양의 정수 |
| `max_duration_seconds` | `int` | `300` | 양의 정수 |
| `timeout_seconds` | `int` | `120` | 양의 정수 |
| `echo_transcript` | `bool` | `true` | 인식 결과를 `🎤 <텍스트>`로 먼저 회신 |

### 4.5 `[proactive]`
| 키 | 타입 | 기본값 | 규칙 |
| :--- | :--- | :--- | :--- |
| `enabled` | `bool` | `false` | 런타임 후속 능동 발화 활성화 |
| `timezone` | `str` | `"Asia/Seoul"` | `zoneinfo.ZoneInfo` 검증 |
| `fallback_idle_seconds` | `int` | `86400` | 양의 정수 |
| `fallback_noon_hour` | `int` | `12` | `0..23` 정수 (`bool` 거부) |
| `fallback_jitter_minutes` | `int` | `30` | `>= 0` 정수 |

### 4.6 `[features]`
| 키 | 타입 | 기본값 | 규칙 |
| :--- | :--- | :--- | :--- |
| `register_commands` | `bool` | `true` | 기동 시 `setMyCommands` 호출 |
| `inline_keyboards` | `bool` | `true` | `/models`, `/thinking`, `/resume`, 삭제 확인 인라인 버튼 및 `callback_query` 폴링 |
| `typing_indicator` | `bool` | `true` | 실행 중 4초마다 `sendChatAction: typing` |
| `html_formatting` | `bool` | `false` | Markdown→Telegram HTML 변환 + HTTP 400 시 평문 폴백 |
| `reply_context` | `bool` | `true` | 답장 대상 메시지 스니펫(400자) 프리펜드 |
| `attachments_enabled` | `bool` | `true` | 사진/문서 다운로드 및 실행 후 삭제 |
| `attachment_max_bytes` | `int` | `10485760` (10 MiB) | 양의 정수 |
| `queue_size` | `int` | `0` | `>= 0` 정수 (`0` = 대기열 비활성, busy 응답) |

### 4.7 `worker.toml` 서브셋 (`WorkerConfig`)
워커 디렉터리 로드 시 `worker.toml`을 `bot.toml`보다 우선한다.
- **포함**: `[bot].id`, `[bot].workdir`, `[agent]`(프리셋 딥머지 포함)
- **제외/무시**: `token_file`, `state_dir`, `pairing_code`, `owner_user_id` 등 Telegram 전용 비밀/상태 키
- **봇 탐색(`discover_bots`)**: `--bots-root` 바로 아래에서 `.` 또는 `_`로 시작하지 않고 `bot.toml`을 포함하는 디렉터리를 정렬해 반환.

---

## 5. 프리셋 및 인스톨러 메타데이터

### 5.1 프리셋 검색 우선순위 (최초 일치 승)
1. CLI `--presets-dir` 인자
2. 환경변수 `TELEGRAM_BRIDGE_PRESETS_DIR` (`os.pathsep` 구분 목록)
3. `~/.config/telegram-bridge/presets`
4. 저장소 내장 `<repo>/presets`

탐색 시 `.`/`_`로 시작하거나 파일명 stem이 `[A-Za-z0-9_-]{1,64}`에 맞지 않는 파일은 제외한다.

### 5.2 인스톨러 메타데이터 (`presets_install/<name>.toml`)
런타임 코어는 완전히 무시하며, `probe`와 `add-bot.sh`만 읽는다. `[installer]` 테이블에 다음 선택 키를 둔다.
- `runtime_dirs`: 워커 `HOME` 기준 상대 디렉터리 목록 (`--rw-dir`로 전달)
- `env`: `KEY=VALUE` 목록 (`--env`로 전달; 예: 자동 업데이트 비활성 변수)
- `credential`: 자격증명 온보딩 유형 선택자 (예: `"agy"`, `"opencode"`)
- `models_helper`: `/opt/<worker>/bin/` 아래에 설치된 선택적 모델 조회 헬퍼 바이너리명

### 5.3 기본 제공 프리셋 레퍼런스 패턴
- **JSON-last + Variant-suffix 패턴 (`agy` 유형)**: `--output-format stream-json`, `output_format = "json_last"`, `result.*` 점 경로 폴백, `session_mode = "dynamic"`, `thinking_mode = "model_variant_suffix"`, `flag_options`, 진행 규칙 4개(도구 시작/완료, 에이전트 응답 델타 누적 `accumulate=true`+`group_path`+`flush_match`, 시작 상태).
- **NDJSON + Model-append 패턴 (`opencode` 유형)**: `models_format = "json"`(아이템 경로/ID 템플릿/`variants` 사고 수준), `output_format = "ndjson"` + `ndjson_text_match`, `session_mode = "dynamic"` + `legacy_session_id_template = "sestelegram-{bot_id}"`, `thinking_mode = "model_append"` (`{model}#{thinking_level}`), `error_rules`(무료 한도 등), 진행 규칙 3개(`reasoning`, `tool_use`, `text`).

---

## 6. 상태 저장소 및 스키마 마이그레이션

### 6.1 원자적 영속화 규약
- `state_dir` 권한 `0700`.
- `RLock` 보호 하에 같은 디렉터리의 임시 파일(`.<name>.tmp.*`)에 UTF-8 기록 → `flush()` + `os.fsync()` → `chmod 0600` → `os.replace()`. 실패 시 임시 파일 삭제.
- JSON은 `ensure_ascii=False, indent=2` + 끝 개행. 손상/비-dict JSON은 경고 로그 후 `{}`로 취급.

### 6.2 상태 파일 목록
| 파일 | 형식 | 설명 |
| :--- | :--- | :--- |
| `owner_chat_id` | 정수 + `\n` | 등록된 소유자 개인 채팅 ID |
| `owner_user_id` | 정수 + `\n` | 소유자 `from.id` (파일 없고 `owner_chat_id > 0`이면 하위 호환 폴백) |
| `offset` | 정수 + `\n` | 다음 `getUpdates` offset (기본 `0`) |
| `model` | 문자열 + `\n` | 활성 모델 ID |
| `thinking_level` | 문자열 + `\n` | 활성 사고 수준 |
| `meta.json` | `{"agent": "<agent_name>", ...}` | 에이전트 변경 감지용 |
| `adapter_state.json` | JSON dict | 어댑터 불투명 세션 상태 (`session_id`, `messages` 등) |
| `conversations.json` | v1 JSON dict | 9장 참조 |
| `proactive.json` | JSON dict | `{"plan_seq", "last_activity_ts", "needs_plan", "plan", "fallback_at"}` |
| `schema_version` | 정수 + `\n` | `STATE_SCHEMA_VERSION = 1` |
| `backups/<label>/` | 디렉터리 `0700`, 파일 `0600` | `proactive.json`·`schema_version` 제외 나머지 상태 파일 백업 |

### 6.3 스키마 업그레이드 및 에이전트 정합(`reconcile_startup_state`)
1. `ensure_schema()`: `schema_version == 1`이면 무동작. `< 1`이고 기존 상태 파일이 하나라도 있으면 `backups/pre-v1-<YYYYMMDDTHHMMSSZ>/`에 백업 후 `1` 기록.
2. `reconcile_agent()`:
   - `meta["agent"] != agent_name`이면 `adapter_state.json` 초기화, 기존 `conversations.json` 초기화, `model`/`thinking_level` 기본값 재설정, `meta["agent"]` 갱신.
   - 같은 에이전트면 `model`이 비어 있거나 `allowed_models` 밖일 때만 기본값으로 복원.
3. 기동 시 활성 모델에 내재적 사고 수준(`inherent`)이 있고 저장값과 다르면 내재 값으로 동기화한다.

### 6.4 단일 → 2-UID 분리 설정 변환(`migration`)
`python3 -m telegram_bridge.migration --src ... --worker-dst ... --bridge-dst ... --bot-id ... --bridge-home-rel ... --service-user ...`
- **`worker.toml`**: `[bot].id`, `[bot].workdir`, `[agent]`만 남김(`token_file`, `pairing_code`, `owner_user_id`, `state_dir`, `[security]` 완전 제거).
- **브리지 `bot.toml`**: `[bot]`(토큰 `/etc/telegram-bridge/tokens/<id>`, 상태 `<bridge_home>/state/<id>`, 타임아웃·소유자·페어링 코드), `[agent]`(`name="worker"`, `adapter="worker"`, 모델/사고 기본값·허용 목록·캐시 TTL), `[agent.options]`(`socket_path="/run/telegram-bridge-worker/<id>/worker.sock"`, `expected_peer_user=<service_user>`), `[security]` 원본 복사.

---

## 7. 인증·인가 및 보안 계층

### 7.1 `OwnerAuth`
- **개인 채팅 강제**: `message.chat.type` 및 `callback_query.message.chat.type`이 `"private"`여야 하며, `bool`이 아닌 유효한 정수 `chat_id`/`user_id` 필수. 비개인 채팅은 무시(로그만 기록).
- **고정 소유자(`[bot].owner_user_id`)**: 상태 파일보다 우선. 일치하는 `user_id`만 허용하며 첫 인가 시 `owner_chat_id`/`owner_user_id`를 상태에 기록.
- **동적 등록(`/start [pairing_code]`)**:
  - 이미 소유자가 있으면 일치 사용자만 `ALREADY_REGISTERED`, 그 외 `IGNORED`.
  - 미등록 + `pairing_code` 설정 시 `hmac.compare_digest` (UTF-8 `surrogatepass`)로 상수 시간 비교.
  - 등록 성공 시 `owner_chat_id`/`owner_user_id` 저장, 잠금 카운터 전체 초기화, 정합 실행 후 환영 메시지 발송.
  - **모든 거부 결과(`IGNORED`, `PAIRING_FAILED`, `LOCKED_OUT`, `PAIRING_DISABLED`)는 무응답 드롭**(정보 유출 방지).
- **미등록 상태 일반 프롬프트**: `pairing_code`가 비어 있으면 `"먼저 /start 로 소유자를 등록해주세요."` 안내, 설정되어 있으면 무응답 드롭.
- **무차별 대입 잠금(메모리 기반, 단조 시계, 재시작 시 초기화)**:
  - 슬라이딩 윈도우: `600s` (10분)
  - 사용자별: 10분 내 실패 `5회` → 해당 사용자 `600s` 잠금
  - 전역: 10분 내 실패 `20회` → 모든 사용자 페어링 `600s` 중지
  - 잠금 진입 경고는 기간당 1회만 로그.

### 7.2 `TokenGuard`
- **항상 탐지**: Bot API URL 패턴 `https?://api\.telegram\.org/bot\d+(?::|%3A)[A-Za-z0-9_-]+` → `https://api.telegram.org/bot[REDACTED]`.
- **토큰 로딩**: `token_file` + (`protect_sibling_tokens=true` 시) 부모 디렉터리의 모든 dotfile 제외 일반 파일(`<=4096B`, 단일 비공백 라인, 형제 파일은 내부 공백 없음, 시크릿 길이 `>=12`). `(resolved_path, st_mtime_ns, st_size)` 기준 캐시, `OSError` 시 `5.0s` 후 재시도.
- **난독화 탐지 변형**(전체 토큰과 `:` 뒤 시크릿 부분 각각):
  1. 원문 리터럴
  2. 역순 문자열
  3. URL 인코딩(`quote(..., safe="")`)
  4. 표준/URL-safe Base64 (`<item>` 및 `<item>\n`, 패딩 유/무 모두)
  5. Hex 인코딩 (대소문자 무관, 최소 24자)
  6. 문자 사이 구분자 난독화 (`[\s.,|/\\:;*`'"-]{0,3}`)
- **조치**:
  - `block`(기본): 전체 발신 메시지를 `"보안 정책에 의해 응답이 차단되었습니다: 봇 토큰 노출 시도가 감지되었습니다."`로 교체.
  - `redact`: 매칭 구간만 `[REDACTED_BOT_TOKEN]`으로 치환.
  - 적용 지점: 발신 메시지, 진행 상태 편집, 콜백 토스트, 문서 캡션, 로그, 오류, CLI 출력(`validate`, `list-models`, `run`).
- **환경변수 정화**: 이름 정규식 `(?:^|_)(?:TELEGRAM.*TOKEN|BOT_TOKEN)(?:$|_)` (대소문자 무관) 또는 값이 토큰 패턴을 포함하는 모든 변수를 서브프로세스 실행 전 제거.

### 7.3 권한·경로 안전성
- `validate`/`doctor`는 `token_file` 권한이 `0600` 초과면 경고. 단, 환경변수 `TELEGRAM_BRIDGE_TOKEN_SHARED_GROUP`이 설정되어 있고 `mode & 0o027 == 0`(최대 `0640`)이며 파일 그룹명이 해당 값과 정확히 일치하면 예외적으로 경고 억제.
- `bot.toml` 권한이 `0600` 초과면 경고.
- `download_file()`은 빈 경로, 선행 `/`, `..` 세그먼트, 제어문자(`<0x20`, `0x7F`)를 거부.
- 첨부 저장소는 심볼릭 링크 거부 + `0700` 디렉터리 + `O_EXCL|O_NOFOLLOW` + `0600` 파일.

---

## 8. Telegram 클라이언트, 메시지 수명 주기 및 UX

### 8.1 Long Polling, 백오프 & At-Most-Once
- `getUpdates`: `timeout=poll_seconds`, `allowed_updates=["message", "callback_query"]`(`inline_keyboards=true`일 때, 아니면 `["message"]`), HTTP 타임아웃 `poll_seconds + 15`.
- 오류 백오프(성공 시 `0.0s` 리셋):
  - HTTP `401`: `60s → 120s → 240s → 300s`(상한)
  - HTTP `429`: `clamp(retry_after, 1.0, 300.0)`
  - 기타 오류: `10s → 20s → 40s → 60s`(상한)
- **At-most-once**: 정수 `update_id`를 처리하기 **전에** `offset = update_id + 1`을 상태 파일에 영속화한다.
- **시그널 종료(`SIGTERM`/`SIGINT`)**: 실행 중인 작업에 `CancelReason.SHUTDOWN` 취소 요청(대기열 전체 폐기+첨부 정리), `cancel_current()` 호출 후 `0.2s` 뒤 재시도, 추가 `2.8s` 대기. 중단된 작업의 상태 메시지는 `"⏹ 취소됨"`, 답신은 `"봇 재시작/종료로 실행 중이던 작업이 중단되었습니다. 필요하면 다시 보내 주세요."`.

### 8.2 프롬프트 실행(`PromptRunner`)
- 봇당 단일 슬롯 데몬 스레드(`bridge-prompt-<bot_id>`).
- `queue_size == 0`: 실행 중이면 첨부 정리 후 busy 응답(`"이미 이전 요청을 처리 중입니다. 취소하려면 /cancel 을 입력하세요."`).
- `queue_size > 0`: 여유 있으면 큐 적재 + 대기 건수 안내, 가득 차면 첨부 정리 후 거절.
- 실행 전/직전 취소 플래그 이중 체크.
- `typing_indicator=true`: 별도 데몬 스레드로 `4.0s` 간격 `sendChatAction("typing")`.
- `sendMessage` 재시도: `429`/`5xx`/네트워크 오류 시 최대 3회 재시도(`429`는 `min(retry_after, 30)s`, 그 외 `3s`).
- 종료 시 최종 상태 편집: `"✅ 처리 완료"` / `"⏹ 취소됨"` / `"⚠️ 오류 발생"`.

### 8.3 채팅 명령 명세
명령어 파싱: `/`로 시작하고 첫 토큰에 두 번째 `/`가 없으며(파일 경로 오인 방지), `@botname` 접미사를 제거·소문자화해 알려진 명령 목록과 대조한다. `register_commands=true`일 때 `setMyCommands`로 16개 기본 명령을 등록한다(내부 추가 인식: `/start`, `/effort`, `/agent`).

| 명령 | 동작 |
| :--- | :--- |
| `/start [code]` | 1회 소유자 등록 |
| `/status` | 봇 ID/이름, 에이전트, 모델, 사고 수준, 실행 상태, 현재 대화/턴/메모/플래그, 대기 건수, 마지막 응답 시간, 최근 오류, 세션 요약, `workdir` |
| `/models` | 모델 목록 강제 갱신 + 번호 목록 + 인라인 버튼 |
| `/model [id\|alias\|index]` | 인자 없으면 `/models`. 있으면 1-based 인덱스 또는 별칭 해석(캐시 미스 시 1회 강제 갱신), 사고 수준 재조정 |
| `/thinking [level\|default]` (`/effort`) | 인자 없으면 지원 수준 + 인라인 버튼. `default`/`기본`/`기본값`은 초기화. 대소문자 무관 매칭 |
| `/new [name]` | 실행 중 차단. 재개 가능 어댑터는 현재 대화 보존 후 `detach_session`(비재개형은 `reset_session`), `pending_name` 설정 |
| `/resume [all\|archived\|name\|index]` | 인자 없거나 `all`/`archived`(동명 대화 제외)면 목록+버튼. 대상 지정 시 실행 중 차단, `verify_session` 확인 후 전환 |
| `/rename [old] <new>` | 실행 중 차단. 1개 인자는 현재/대기 대화 변경, 2+ 인자는 공백 포함 기존 이름 최장 접두사 매칭 |
| `/delete [name\|index]` | 실행 중 차단. 목록에서 제거(활성 대화면 detach). `delete_session` 훅 성공 시 백엔드 삭제 안내 |
| `/pin` / `/unpin [name\|index]` | 고정 플래그 토글(보관 대화 포함 검색) |
| `/archive` / `/unarchive [name\|index]` | 보관 플래그 토글(보관 대화 포함 검색) |
| `/memo [name\|index] <text\|clear>` | 메모 설정(최대 120자, 마스킹 변경되는 민감 문자열 거부) 또는 `clear` |
| `/export [name\|index]` | Markdown 렌더링 → `TokenGuard` → `sendDocument`(`<stem>.md`) |
| `/cancel` | `cancel_by_user()` 호출(미실행 시 재시도 1회) |
| `/agent` | 런타임 에이전트 변경 거부 안내(`/models` 유도) |
| `/help` | 16개 명령 도움말 출력 |

### 8.4 인라인 키보드 콜백 코덱
`callback_data` 최대 `64` UTF-8 바이트 (`<action>` 또는 `<action>:<value>`). 대화 토큰은 `sha1(name)[:8]`.  
최대 버튼 수: 모델 `24`, 사고 수준 `12`(3열 + 초기화 행), 대화 `10`(복귀 + 삭제 행).

| 프리픽스 | 동작 |
| :--- | :--- |
| `mdl:<1-based idx>` | 모델 전환 |
| `thk:<0-based idx>` / `thk:default` | 사고 수준 전환/초기화 |
| `rsm:<8-char tok>` | 대화 복귀 |
| `delq:<8-char tok>` | 삭제 확인 프롬프트 표시(`delc:<tok>` / `delx`) |
| `delc:<8-char tok>` | 삭제 확정 |
| `delx` | 삭제 취소(확인 메시지 편집) |

### 8.5 답장 컨텍스트, 첨부파일, 음성(STT), HTML 포맷팅
- **답장 컨텍스트**: `reply_to_message`의 `text`/`caption` 공백 축약 후 최대 `400자`(말줄임 `…`)를 `"[답장 대상 메시지]\n> <내용>\n\n"`으로 프리펜드.
- **첨부파일**: `photo`(최대 `(file_size, width*height)`) 또는 `document` 선택. 선언 크기 및 스트리밍(64KiB 청크) 이중 검사(`attachment_max_bytes`). 파일명은 `[A-Za-z0-9._-]+`, 최대 80자(확장자 최대 12자), 기본 `attachment.bin`. 저장 경로 `<workdir>/.telegram_attachments/<12-hex>_<name>`. 프롬프트에 로컬 경로 주입. `finally`/큐 폐기/busy 시 파일 삭제 및 빈 폴더 `rmdir`.
- **음성(STT)**: 실행 중이면 즉시 거절. `duration <= max_duration_seconds`, `file_size <= max_bytes` 이중 검증. `multipart/form-data`(`response_format=json`, `model`, `language`, `file`)로 `voice.endpoint` POST. JSON `"text"` 추출. 트랜스코딩/재시도/폴백 없음.
- **HTML 포맷팅 & 청킹**:
  - 평문: `4000`자 기준 줄바꿈 우선 분할.
  - HTML: 원본 Markdown을 **`3500`자**로 먼저 분할(태그 확장 여유) → 펜스 코드 블록(`language-` 정규식 `^[A-Za-z0-9_+-]{1,32}$`) 및 인라인 코드를 스태시 후 `html.escape` + `**bold**`→`<b>` + `*italic*`→`<i>`. Telegram HTTP `400` 시 해당 청크를 평문으로 자동 재전송. `reply_markup`은 마지막 청크에만 부착.

### 8.6 실시간 진행 상태 편집 (`progress`)
- 상수: `DEFAULT_SUMMARY_MAX_CHARS = 500`, `DEFAULT_STATUS_MAX_CHARS = 600`, `MAX_ACCUMULATOR_CHARS = 16384`.
- **`ProgressRule` 필드**: `match`(필수, 쉼표 구분 `점.경로=값`), `text_path`, `template`, `summary_max_chars`(500), `kind`(`"thought"`/`"tool"` 등; 템플릿 없을 때 `💭`/`🔧` 접두어), `accumulate`(`bool`, `text_path` 필수), `group_path`(값 변경 시 버퍼 초기화), `flush_match`(일치 시 잔여 버퍼 출력 후 비움).
- **`ProgressExtractor`**: 비-JSON/비-dict 줄 무시, 첫 매칭 규칙 승. `accumulate=true` 규칙은 델타를 버퍼(`MAX_ACCUMULATOR_CHARS` 초과 시 앞부분 폐기)에 쌓고 완성된 문장/줄만 방출하며, `flush=true`일 때 잔여 버퍼를 내보낸다. 완성 문장이 없는데 정제 길이가 `max_chars`에 도달하면 `[0.5*max, max)` 마지막 공백에서 강제 분할한다.
- **`summarize_one_sentence` 경계 보존**:
  - 문장 부호(`.`, `!`, `?`, `。`) 보존.
  - 오분할 방지: 말줄임표(`..`/`...`), 약어(`e.g`, `i.e`, `vs`, `etc`, `mr`, `mrs`, `ms`, `dr`, `prof`, `st`, `fig`, `no`, `inc`, `ltd`, `approx`, `dept`, `vol`), 단일 문자 이니셜(`U.S`), 번호 목록(`1. `), 소수·버전·파일명(`v1.2`, `config.toml`).
  - 마크다운 가장자리(`#`, `>`, 불릿, 번호, 감싼 `` ``` ``/`` ` ``/`**`/`__`) 제거.
  - 초과 시 단어 경계(`limit * 0.7` 이상) 우선 절단 후 `...`.
- **`ProgressUpdater`**: ANSI CSI/OSC 및 Unicode `Cc`/`Cf`/`Cs`/`Co` 제거, 스로틀 `1.5s`, 중복 텍스트·오래된 `seq` 무시, `finish()` 이후 편집 차단, `editMessageText`의 `"message is not modified"` 무시.

---

## 9. 대화 보존 및 메타데이터 (`conversations`)

`conversations.json` 구조: `{"version": 1, "next_seq": int>=1, "active_name": str, "pending_name": str, "items": {<name>: <entry>}}`.

### 엔트리 스키마
| 필드 | 타입 | 제약/기본값 |
| :--- | :--- | :--- |
| `name` | `str` | 최대 64자, 제어문자(`<32`) 금지, 마스킹 변경 시 거부 |
| `adapter_state` | `dict` | 어댑터 세션 상태 깊은 복사본 |
| `summary` | `str` | 첫 프롬프트 공백 축약 최대 40자 (`…`), 기본 `"(이전 대화)"` |
| `memo` | `str` | 최대 120자, 마스킹 변경 시 거부 |
| `pinned` / `archived` | `bool` | 기본 `false` |
| `created_at` / `updated_at` | `str` | 로컬 `YYYY-MM-DD HH:MM` |
| `updated_ts` | `float` | Unix epoch 초 |
| `turn_count` | `int` | 턴마다 +1 |
| `last_duration_ms` | `int \| None` | 최근 응답 시간(ms) |
| `last_error` | `str` | 실패 턴 최근 오류(최대 120자, 마스킹) |

- **자동 명명**: `chat-<seq>` (대소문자 무관 충돌 및 `reserved_lower` 건너뜀).
- **정렬**: `pinned` 우선 → `updated_ts` 내림차순 → `name` 오름차순.
- **검색**: 대소문자 무관 정확 이름 → 정렬 목록의 1-based 번호. (`/resume`/`/rename`/`/delete`/`/export`는 보관 제외, `/pin`/`/unpin`/`/archive`/`/unarchive`/`/memo`는 보관 포함).
- **Markdown 내보내기**: `# <name>` + 메타데이터 불릿. `adapter_state["messages"]`가 비어 있지 않은 dict 목록이면 `## 대화 내역` 아래 `### 사용자` / `### 어시스턴트` 출력(`chat_http` 대화 등), 아니면 백엔드 기록 미보관 안내 인용문 출력.
- **레거시 세션 편입 (2단계, `version` 미존재 시에만 실행)**:
  1. 인라인 마이그레이션: 활성 세션이 있고 `active_name`/`pending_name`이 비어 있으면 자동 명명으로 연결.
  2. `adopt_legacy_session(workdir)`: `legacy_session_id_template`(또는 `session_id` 오버라이드)로 생성한 세션에 대해 `check_session()` 호출 → `None`(미확인)이면 보류, `False`(없음)면 빈 v1 저장, `True`(존재)면 자동 명명으로 편입(`turn_count=1`).

---

## 10. 능동 메시지 전달

1. **외부 프로듀서 인터페이스 (`notify`)**:
   - 입력: `--text`, `--file`(또는 `-`), `--stdin` 중 정확히 1개. CRLF/CR → LF. 최대 `1048576B`(1 MiB). 공백 전용 거부.
   - 옵션: `--parse-mode plain|HTML`, `--disable-web-page-preview`, `--chunk-limit 500..4000`, `--dry-run`, `--json`.
   - 등록된 `owner_chat_id`와 토큰을 브리지가 직접 해석, `TokenGuard` 통과 후 청킹 전송.
2. **런타임 턴 이후 능동 스케줄링 (`[proactive].enabled = true`)**:
   - 사용자 활동 시 `plan_seq` 증가 및 기존 예약/폴백 초기화.
   - 성공 턴 완료 시 `needs_plan=True`. 유휴 시 `adapter.plan_proactive()` 실행(결과 `plan_seq` 불일치/실행 중이면 폐기).
   - 계획이 없으면 `last_activity_ts + fallback_idle_seconds` 이후 지정 `timezone`의 `fallback_noon_hour:00 ± jitter`분으로 정오 폴백 예약.
   - 시각 도래 시 전송 후 `adapter.append_proactive_message()`로 히스토리에 병합.

---

## 11. 어댑터 아키텍처 및 서브프로세스 실행

### 11.1 `AgentAdapter` 계약
- 예외: `AdapterError(RuntimeError)`
- 데이터 클래스: `ModelInfo(id, label="", thinking_levels=())`, `AgentResponse(ok, text, error="")`
- 속성: `name`, `requires_model`, `validates_workdir_remotely`
- 필수 메서드: `list_models()`, `invoke(prompt, model, state, workdir, timeout)`, `reset_session(state, workdir)`
- 주요 선택 메서드: `cancel_current()`, `session_summary()`, `supports_session_resume()`, `has_active_session()`, `detach_session()`, `verify_session()`, `check_session()`, `legacy_session_state()`, `rename_session()`, `delete_session()`, `invoke_with_options(..., thinking_level="", on_progress=None)`, `get_thinking_levels()`, `inherent_thinking_level()`, `display_thinking_level()`, `resolve_thinking_selection()`, `resolve_model_alias()`, `check_and_list_models()`, `health_check()`
- 내장 레지스트리: `"command"`, `"chat_http"`, `"worker"`. `:` 포함 시 `importlib`로 동적 클래스 로딩 및 `issubclass(..., AgentAdapter)` 검증.

### 11.2 `ProcessRunner` 서브프로세스 수명 주기
- `shell=False`, `start_new_session=True`로 독립 프로세스 그룹 생성.
- 종료 에스컬레이션: `SIGTERM` → `1.5s`(`DEFAULT_GRACE_SECONDS`) 대기 → `SIGKILL` → 최대 `5.0s` 대기 + 잔존 자식 그룹 `killpg(pid, 0)` 스윕(필요 시 추가 `1.0s`).
- 스트리밍 모드(`on_stdout_line` 지정): stdout/stderr 전용 데몬 리더 스레드 2개가 줄 단위 드레인, 메인은 `0.05s` 폴링하며 취소·타임아웃 감지. 종료 후에도 파이프 보유 자손이 남으면 그룹 재종료.
- `session()` 컨텍스트로 다중 호출 간 취소 상태(`_session_active`, `_cancel_requested`)를 원자적으로 관리.

### 11.3 `GenericCommandAdapter` (`command`)
- **핵심 옵션**: `invoke_argv`(필수), `binary`, `resume_argv`, `models_argv`, `reset_argv`, `extra_args`, `static_models`, `flag_options`, `vars`, `extra_paths`, `extra_env`.
- **템플릿/스플라이싱**: `{binary}`, `{bot_id}`, `{session_id}`, `{workdir}`, `{model}`, `{base_model}`, `{thinking_level}`, `{title}`(이름변경 시), `[vars]`. `{prompt}`는 **최종 단계**에만 치환해 프롬프트 내 `{key}` 재치환 방지. 배열 원소 `{*flag_args}`, `{*thinking_args}`, `{*extra_args}` 스플라이싱(생략 시 비어 있지 않으면 끝에 순서대로 추가).
- **모델 탐색 & 필터링**: `models_format` = `"tsv_or_whitespace"` | `"line"` | `"json"`(`items_path`, `id_path`/`id_template`, `label_path`, `enabled_path`, `thinking_levels_path`, `thinking_level_item_path`). JSON 응답 `raw_count == 0`이면 `1.0s` 후 1회 재시도. `model_id_regex`, `allowed_prefixes`(+ `model_prefix_delimiter`), `strip_model_prefixes`, `aliases`, `alias_default_suffix`, `alias_suffixes`.
- **사고 수준 4모드**: `"none"`, `"flag"`(`thinking_flag` / `thinking_args_template`, `thinking_join_equals`), `"model_append"`(`{model}#{thinking_level}`), `"model_variant_suffix"`(`thinking_suffix_delimiter`, `thinking_known_levels`). 우선순위: `model_thinking_levels[id]`(빈 목록 명시 존중) → `ModelInfo.thinking_levels` → `default_thinking_levels`.
- **출력 파싱 3모드**:
  - `"text"`: stdout 그대로(`max_output_chars=64000`), 오류 시 trailing `max_error_chars=1500`.
  - `"json_last"`: stdout 끝줄부터 역순 JSON dict 탐색(폴백: 전체 파싱). `status_fields`/`success_status`/`text_fields`/`error_fields`/`session_id_fields` 점 경로 폴백 체인.
  - `"ndjson"`: 줄 단위 파싱, `ndjson_type_field`/`ndjson_text_type`/`ndjson_text_path`/`ndjson_text_match`/`ndjson_error_type`/`ndjson_error_path`/`ndjson_session_id_path`.
  - 공통 `error_rules`: `match_regex`, `duration_ms_regex`(`/3600000`), `default_duration_hours`, `message`(`{hours}` 치환).
- **세션 3모드**: `"none"`, `"static"`, `"dynamic"`(`state_session_key`, `session_exists_argv`, `session_exists_field_index`, `retry_without_session_regex` 1회 무세션 재시도, `rename_session_argv`, `delete_session_argv`, `delete_ignore_error_regex`, `reset_ignore_error_regex`, `session_id_summary`: `"head"`/`"head_tail"`/`"tail"`).
- **`flag_options`**: `{option, flag, default, type("bool"|"str"), join_equals}`.
- **`ModelCatalog`**: TTL 캐시(기본 `300s`, 빈 목록은 캐시 미적중), `allowed_models` 필터, 미스 시 1회 강제 갱신, `/models`·`/thinking` 조회는 항상 강제 갱신.

### 11.4 `ChatHTTPAdapter` (`chat_http`)
- OpenAI 호환 `POST /v1/chat/completions` + `GET /v1/models` (stdlib `urllib`, 비스트리밍).
- 옵션: `endpoint`, `models_endpoint`(자동 유도), `api_key`(Bearer 헤더), `system_prompt` / `system_prompt_file`, `max_history_messages`(기본 `40`, `0`=무제한), `max_tokens`(`2048`), `temperature`, `top_p`, `repeat_penalty`, `thinking_levels`(요청 바디 패치 dict 매핑), `default_thinking_body`, `timezone`(현재 시각 자동 추가).
- 상태: `state["messages"]` (`user`/`assistant` 슬라이딩 윈도우). `supports_session_resume() = True`, `verify_session() = True`.
- 취소: 협력적 세대 카운터(`_cancel_gen`). 블로킹 HTTP 읽기는 즉시 중단하지 않으며 완료 시 취소 결과 반환.
- 능동 메서드: `append_proactive_message`(연속 assistant 방지 병합), `plan_proactive`(JSON `send`/`send_at` 파싱), `generate_fallback_proactive`.

---

## 12. 2-UID 분리 모드 Worker IPC 프로토콜 (`v1`)

### 12.1 프레이밍 및 주요 상수
- 전송: `AF_UNIX`, `SOCK_STREAM`. `4바이트 big-endian 길이` + compact UTF-8 JSON (`allow_nan=False`, lone surrogate 거부).
- 요청: `{"v": 1, "op": "<op>", "params": {...}}`
- 응답: `{"ok": true, "result": {...}}` 또는 `{"ok": false, "error": "<bounded>"}`
- 진행 이벤트(`invoke` + `stream_progress: true`일 때 최종 응답 전): `{"ok": true, "event": "progress", "text": "<sanitized>"}`

| 상수 | 값 |
| :--- | :--- |
| `PROTOCOL_VERSION` | `1` |
| `MAX_FRAME_BYTES` / `MAX_FRAME_DEPTH` | `4 MiB` / `32` |
| `MAX_STATE_BYTES` / `MAX_STATE_KEYS` / `MAX_STATE_DEPTH` | `16 KiB` / `32` / `4` (키 길이 `1..128`) |
| `MAX_MODELS` | `2048` |
| `PROGRESS_MIN_INTERVAL` / `MAX_PROGRESS_EVENTS` / `MAX_PROGRESS_CHARS` | `0.4s` / `500` / `1024` |
| `connect_timeout` / `rpc_timeout` | `5.0s` / `65.0s` (`invoke`: `max(rpc, timeout+30)`, `cancel`: `min(rpc, 5)`) |
| 서버 `max_connections` / `_FRAME_TIMEOUT` | `16` / `5.0s` (최종 응답 쓰기 `30.0s`) |
| 소켓 권한 제약 | `0 <= mode <= 0o660`, `(mode & 0o117) == 0` (실행·world 비트 금지) |
| 일시 오류 재시도 | 2회(`0.2s` 간격), 제외: `invoke`, `reset_session`, `detach_session`, `delete_session` |
| thinking 수준 제한 | 모델/응답당 최대 `64`개, 각 최대 `64`자 |

### 12.2 19개 RPC 오퍼레이션
`get_info`, `list_models`, `check_and_list_models`, `invoke`, `cancel`, `reset_session`, `detach_session`, `verify_session`, `check_session`, `session_summary`, `has_active_session`, `legacy_session_state`, `rename_session`, `delete_session`, `get_thinking_levels`, `inherent_thinking_level`, `display_thinking_level`, `resolve_thinking_selection`, `resolve_model_alias`.

- `get_info` 확인: 클라이언트는 `protocol_version == 1` 및 `bot_id` 일치 검증.
- `invoke`: 비블로킹 `_invoke_lock` 획득(사용 중이면 즉시 `Worker busy` 반환). `cancel`은 `_invoke_lock`을 잡지 않고 동시 실행.
- 내부 예외는 트레이스백을 절대 전송하지 않고 고정된 제한 메시지로 매핑.

### 12.3 양방향 `SO_PEERCRED` 및 systemd 소켓 액티베이션
- `SO_PEERCRED`(`struct "iII"`)로 `(pid, uid, gid)` 검증.
- **서버**: `uid == allowed_peer_uid` 엄격 일치(불일치 시 무응답 종료, PID 1 예외 없음).
- **클라이언트**: `uid == expected_peer_uid` 또는 (`allow_systemd_peer=true`(기본)이고 `pid == 1` 및 `uid == 0`). `_PeerCredentialError`는 절대 삼키거나 폴백하지 않음.
- **systemd FD 3 인계**: `LISTEN_PID`, `LISTEN_FDS`, `LISTEN_FDNAMES`를 환경에서 **제거**하고, `FD 3`을 `set_inheritable(False)`로 인수, 초과 FD(`4..3+count-1`)는 즉시 닫음.
- **직접 바인드 시**: `0700` 임시 디렉터리에 바인드 + `chmod` + `listen` 후 `os.replace`로 원자 배치. 종료 시 자체 바인드 소켓만 unlink.

---

## 13. CLI 명세 (12개 서브커맨드)

전역 옵션: `--version`, `--bots-root PATH`(기본 `~/workspace/telegram-bot`), `--presets-dir PATH`.  
공통 종료 코드: 성공 `0`, 도메인 오류(`ConfigError`/`PresetError`/`AdapterError`/`TelegramAPIError`/`ProvisioningError`) `1`, argparse 오류 `2`.

| 서브커맨드 | 주요 옵션 및 동작 |
| :--- | :--- |
| `run [bot] [--bot-dir]` | 브리지 데몬 실행 (`TokenGuard` + 어댑터 + 폴링 루프) |
| `doctor [bot] [--bot-dir]` | 오프라인 로컬 점검(토큰 파일/권한, `workdir`, `state`/`schema_version`, 소유자 등록 여부). 토큰 오류/누락 `workdir`만 exit `1` |
| `notify [bot] [--text\|--file\|--stdin]` | 외부 능동 발송 (`--parse-mode`, `--disable-web-page-preview`, `--chunk-limit`, `--dry-run`, `--json`) |
| `validate [bot] [--check-telegram] [--token-only]` | 설정·권한·미등록 오픈 경고·어댑터/모델/사고 수준·`workdir`(`worker`는 원격 검증)·`getMe` |
| `list-models [bot]` | `id\tlabel\tthinking=...` TSV 출력(`TokenGuard` 마스킹) |
| `reset-owner [bot]` | 소유자 상태 파일 삭제 + 고정 소유자/페어링 코드 교체/오픈 등록 경고 안내 |
| `list-bots` | 봇 목록 TSV(손상된 개별 봇은 stderr 출력 후 계속 진행, exit `0`) |
| `list-presets` | 탐색된 프리셋 목록 TSV |
| `init-bot <id> --preset\|--agent ...` | `bot.toml`(`0600`) 원자 생성. 소유자 옵션 미지정 시 랜덤 24자 `pairing_code` 생성 (`--no-pairing-code` 시 경고) |
| `worker [bot] [--config\|--socket\|--socket-mode\|--allowed-peer-user\|--allowed-peer-uid]` | 분리 모드 워커 소켓 데몬(환경변수 토큰 패턴 제거, `--socket` 생략 시 소켓 액티베이션) |
| `probe [--json] [--root ...]` | 읽기 전용 로컬 호스트 컨텍스트 탐지(토큰 내용은 열지 않고 파일명만 조회) |
| `configure [--profile ...]` | `.local/install.json`(`0700` dir, `0600` file, `schema_version=1`, `operator`/`worker_user`/`bridge_user`) 작성 |

---

## 14. 배포 모드, systemd 하드닝 및 프로비저닝 스크립트

### 14.1 3개 배포 모드 경로 비교
| 항목 | 단일 사용자 | 전용 시스템 계정(`tgbot`) | 2-UID 분리(`tgbridge` ↔ `tgbot`) |
| :--- | :--- | :--- | :--- |
| 유닛 | `~/.config/systemd/user/telegram-bridge@.service` | `/etc/systemd/system/telegram-bridge@.service` (`%I`) | `telegram-bridge@.service` (`tgbridge`, `%i`) + `worker@.socket` + `worker@.service` (`tgbot`) |
| 봇 설정 | `~/workspace/telegram-bot/<id>/bot.toml` | `/var/lib/tgbot/workspace/telegram-bot/<id>/bot.toml` | 브리지: `/var/lib/tgbridge/bots/<id>/bot.toml` / 워커: `/var/lib/tgbot/workspace/telegram-bot/<id>/worker.toml` |
| 토큰 | `~/.config/telegram-bridge/tokens/<id>` | `/etc/telegram-bridge/tokens/<id>` (`0750 tgbot:tgbot`) | `/etc/telegram-bridge/tokens/<id>` (`0750 tgbridge:tgbridge`) |
| 상태 | `~/.local/state/telegram-bridge/<id>/` | `/var/lib/tgbot/.local/state/telegram-bridge/<id>/` | `/var/lib/tgbridge/state/<id>/` |

### 14.2 systemd 하드닝 핵심
- **공통**: `NoNewPrivileges=yes`, `Restart=on-failure`, `RestartSec=5`, `StartLimitIntervalSec=120`, `StartLimitBurst=5`, `TimeoutStopSec=20`, `MemoryHigh=4G`/`MemoryMax=6G`/`TasksMax=1024` (분리 브리지는 `512M`/`1G`/`128`).
- **시스템/분리 추가**: `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `PrivateDevices=yes`, `PrivateUsers=no`(실제 UID 기반 `SO_PEERCRED` 필수), 빈 `CapabilityBoundingSet`/`AmbientCapabilities`, `RestrictNamespaces=yes`, `RestrictSUIDSGID=yes`, `RestrictRealtime=yes`, `LockPersonality=yes`, `ProtectKernel{Tunables,Modules,Logs}=yes`, `ProtectControlGroups=yes`, `ProtectClock=yes`, `ProtectProc=invisible`, `SystemCallFilter=@system-service`(`EPERM`), `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`, `UMask=0077`, `bot.toml`/`worker.toml` `ReadOnlyPaths=-...`.
- **JIT 주의**: `MemoryDenyWriteExecute`는 일부 에이전트 런타임(W+X 매핑) 호환을 위해 **의도적으로 미설정**.
- **소켓 유닛(`worker@.socket`)**: `ListenStream=/run/telegram-bridge-worker/%i/worker.sock`, `SocketUser=tgbridge`, `SocketGroup=tgbridge`, `SocketMode=0600`, `RemoveOnStop=yes`.
- **로컬 STT 유닛(`flm-asr.service`)**: `127.0.0.1:52625` 루프백 바인드, `render` 보조 그룹, `DevicePolicy=closed`, `DeviceAllow=/dev/accel/accel0 rw`, `LimitMEMLOCK=infinity` (`PrivateDevices=yes` 미사용).

### 14.3 프로비저닝 스크립트
1. **`setup-tgbot.sh`** (전역: `--service-user`, `--bridge-user`, `--root`, `--code-from`, `--dry-run`):
   - `install [--agent-bin PATH]... [--no-systemctl]`: 계정/디렉터리/`/opt/telegram-bridge`/`/opt/<svc>/bin`+`MANIFEST.sha256`/유닛/심볼릭 링크(`telegram-bridge`, `telegram-set-token`, `telegram-add-bot`) 멱등 설치.
   - `add-bot <id> [--rw-dir REL]... [--env K=V]... [--bind-ro SRC:NAME]... [--bind-rw SRC:NAME]...`: `agent-runtime.conf`, `workspaces.conf` 생성 및 `isolation.conf` 재생성.
   - `isolation`: 형제 봇의 설정·상태·런타임 전용 디렉터리를 `InaccessiblePaths=-...`로 여집합 차단(분리 모드에선 워커/브리지 양쪽 모두 생성).
   - `cli -- <args...>`: 적절한 계정으로 실행, 분리 모드에서 `--bots-root` 자동 주입.
   - `verify [<id>]`: 계정·권한·`systemd-analyze verify`·`validate --check-telegram` 결과의 종료 코드를 그대로 전파.
   - `cutover` / `rollback`: 단일 사용자 ↔ `tgbot` 계정 안전 이전(중복 폴러 방지, 토큰 해시 불일치 시 중단, 백업 후 심볼릭 링크 전환/복원).
   - `migrate-split`: `v0.9` 단일 계정 봇을 2-UID 분리 모드로 변환(원본 백업, 상태·토큰 소유권 이전, drop-in 이동, 소켓+브리지 기동).
   - `uninstall [--purge]`: 유닛/설치 파일 삭제(`--purge` 시 계정·데이터까지 삭제).
2. **`set-token.sh`**:
   - `--service-user` 시 `<home>/bots` 레이아웃 자동 감지, 기존 `0640` 그룹 읽기 권한 보존, `printf` 내장 명령으로 기록(argv 노출 금지), 형제 토큰 SHA-256 중복 경고.
   - `validate --token-only`(`getMe`) 실패 시에만 자동 롤백. 이후 전체 `validate` 실패는 경고만 출력하고 유효 토큰 유지.
3. **`add-bot.sh`**:
   - 2-UID 분리 모드 8단계 대화형 마법사: 사전 점검 → ID/이름/workdir → 프리셋·바이너리 검증 → 계획 확인 → drop-in → 워커 전용 자격증명(운영자 파일 복사 금지, OpenCode는 `active != false` 항목만 파이프 이식) → 모델 조회·`init-bot` → `systemctl` 스텁으로 `migrate-split`(토큰 전 기동 방지) → `set-token` + 소켓/브리지 기동 + `verify`.
4. **`opencode-models.sh`**:
   - `opencode` v2 비동기 카탈로그 대응: 임시 루프백 포트로 `serve` 기동 → stdout의 임시 비밀번호 추출(메모리 전용) → `opencode models` 기대 목록 수집(`OPENCODE_MODELS_EXCLUDE` 제외) → `0.5s` 간격 `/api/model` 폴링(기대 목록 충족 또는 첫 비어 있지 않은 응답 후 `8s` 안정화 대기) → 누락 라우트 폴백 병합 → `SIGTERM→SIGKILL` 정리.

---

## 15. 타 에이전트 구현 권장 순서 및 검증 기준

### 15.1 단계별 구현 로드맵
1. **기반**: `config` + `presets` + `state` + `security`(`TokenGuard`) + `auth`
2. **채널**: `telegram_api` + `formatting` + `keyboards` + `attachments` + `stt`
3. **실행**: `adapters/base` + `adapters/process` + `progress` + `adapters/command*` + `model_catalog` + `prompt_runner`
4. **대화 & UX**: `conversations` + `runtime/state` + `runtime/commands` + `runtime/bot` + `adapters/chat_http` + `proactive`
5. **분리 보안**: `worker_protocol` + `worker_session` + `worker_server` + `adapters/worker` + `migration`
6. **CLI & 운영**: `cli`(12개 서브커맨드) + `provisioning` + `systemd/*` + `scripts/*`

### 15.2 CI 및 테스트 수용 기준
- Python `3.14` 표준 라이브러리만 사용, `python3 -W error::ResourceWarning -m unittest discover -s tests` 경고/리소스 누수 없이 통과.
- `compileall`, `ruff check .`(`E`/`F`/`W`, `line-length=110`), `bash -n`, `shellcheck` 모두 통과.
- **필수 검증 영역 (원본 25개 테스트 스위트 대응)**:
  - 설정/프리셋/독립성, 상태 원자성·마이그레이션, `OwnerAuth`·페어링 잠금, `TokenGuard` 다중 난독화/환경변수 정화
  - `ProcessRunner` 실제 자식/손자 프로세스 그룹 종료·스트리밍, `GenericCommandAdapter` 3개 출력 포맷/4개 사고 모드/세션 재개·재시도, `ModelCatalog` TTL 캐시, `ChatHTTPAdapter` 및 능동 발화/정오 폴백
  - `ProgressExtractor` 델타 누적·오분할 방지·`ProgressUpdater` 스로틀/순서 역전 방지
  - Telegram API 재시도·청킹·HTML 폴백, 인라인 키보드, 첨부 정리, 음성 STT, `ConversationManager` 보존/메타/내보내기/레거시 편입
  - Worker IPC 프레이밍·상태 제한·`SO_PEERCRED`·PID-1 옵션·소켓 액티베이션·동시 취소·진행 스트리밍 왕복
  - `notify`, `doctor`, `probe`/`configure`, `set-token.sh` 롤백, `setup-tgbot.sh` 스테이징(`--root`) 격리·이전, `opencode-models.sh`

### 15.3 재현 시 주의할 알려진 세부 동작
- `doctor` 탐색 모드에서 개별 봇의 `bot.toml` 로드 실패는 `config: error`를 출력하지만 전체 종료 코드를 `1`로 만들지 않는다(재구현 시 명시적 정책 결정 권장).
- `setup-tgbot.sh rollback`의 도움말은 `--backup-dir`을 언급하지만 실제 파싱하지 않으며, `uninstall`은 `telegram-add-bot` 심볼릭 링크를 자동 삭제하지 않는다.
- `proactive.json`은 `ensure_schema()` 백업 대상 목록에 포함되지 않는다.
- `chat_http`의 `/cancel`은 블로킹 HTTP 소켓을 강제 중단하지 않고 완료 시 취소 결과를 반환하는 협력적 방식이다.
- `worker`의 `allow_systemd_peer`는 기본 `true`(systemd 소켓 액티베이션의 `(pid=1, uid=0)` 허용)이며, 직접 바인드 소켓 사용 시 `false`로 끌 수 있다.
