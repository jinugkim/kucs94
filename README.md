# kucs94

정적 단일 페이지(`index.html`) 기반의 GitHub Pages 웹사이트입니다.

## 품질 게이트 및 배포
- **로컬 커밋 훅**:
  ```bash
  git config core.hooksPath .githooks
  ```
  커밋 시 민감 파일/평문 시크릿 차단 및 `index.html` 내 인라인 `<script>` 구문 검사(`node --check`)를 자동 수행합니다.
- **자동 배포**: `main` 푸시 시 `.github/workflows/deploy.yml`이 인라인 JS 구문 검증 후 GitHub Pages에 자동 배포합니다.
- **자동 업데이트 감시**: `.github/dependabot.yml`로 매주 월요일 09:00 KST `github-actions` 버전을 점검합니다.
