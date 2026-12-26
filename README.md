# kucs94

고려대 컴퓨터학과 94동기회 경조사 기금 및 근조기 운영 안내를 위한 정적 단일 페이지(`index.html`) 기반 GitHub Pages 웹사이트입니다.

## 구성
- `index.html`: 반응형 단일 HTML/CSS 정적 페이지 (별도 빌드 단계 및 외부 런타임 의존성 없음)

## 품질 게이트 및 배포
- **로컬 커밋 훅**:
  ```bash
  git config core.hooksPath .githooks
  ```
  커밋 시 `.env`/개인키 등 민감 파일·평문 시크릿 차단 및 `index.html` 내 인라인 `<script>` 구문 검사(`node --check`)를 자동 수행합니다.
- **자동 배포**: `main` 푸시(또는 수동 `workflow_dispatch`) 시 `.github/workflows/deploy.yml` (`actions/checkout@v7`, `upload-pages-artifact@v3`, `deploy-pages@v4`)이 인라인 JS 구문 검증 후 GitHub Pages에 자동 배포합니다.
- **의존성 감시**: `.github/dependabot.yml`로 매주 월요일 09:00 KST `github-actions` 버전을 점검합니다.
