# `kucs94` Agent Guidelines

상위 워크스페이스 규칙([AGENTS.md](file:///Users/miracleyujoo/yuja-soft/AGENTS.md))을 상속합니다.

## 1. 아키텍처
- **역할**: 고려대 컴퓨터학과 94동기회 경조사 기금 및 근조기 운영 안내 정적 단일 페이지(`index.html`) 기반 GitHub Pages 웹 사이트 (빌드 도구 없음).

## 2. 결정론적 품질 게이트 & 검증
- **커밋 훅**: 최초 1회 `git config core.hooksPath .githooks` 활성화 (`.githooks/pre-commit`이 `.env`/키 차단 + `index.html` 인라인 `<script>` `node --check` 구문 검증 자동 실행).
- **배포 파이프라인**: `.github/workflows/deploy.yml` (`@v7`)에서 인라인 `<script>` `node --check` 통과 후 GitHub Pages 자동 배포.
- **의존성 감시**: `.github/dependabot.yml` (매주 월요일 09:00 KST, `github-actions`).
