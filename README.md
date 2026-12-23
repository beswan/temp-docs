# Telegram 시스템 재현용 설계 문서

원본 소스코드 없이도 동일한 유즈케이스와 보안 경계를 독립적으로 구현할 수 있도록 정리한 클린룸 설계 명세서입니다.

- [telegram-bot-design.md](./telegram-bot-design.md) — Telegram 봇 세션 전용 작업 구역 정책, 보안 경계, 출력 규약, 템플릿 구조
- [telegram-bridge-design.md](./telegram-bridge-design.md) — `telegram-bridge` (`v0.12.0`) 아키텍처, 설정 스키마, 인증/보안, 어댑터, Worker IPC v1, CLI, 배포 및 하드닝 명세
