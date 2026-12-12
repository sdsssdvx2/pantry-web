# AGENTS.md — pantry-web

이 문서는 2026-12-12 기준 코드·워크플로·설정을 읽고 적었다. 확인하지 못한 것은 '확인 못 함'으로 표시했다.

## 1. 이 저장소가 하는 일

보유 식재료·레시피·요리 노트를 관리하고 지금 만들 수 있는 메뉴를 찾는 개인용 주방 사이트의 공개 소스 트리다. Cloudflare Worker(`src/`, 진입점 `src/access-entry.js`)와 정적 화면(`public/`), D1 스키마(`migrations/`)로 되어 있다(`wrangler.jsonc`). 실제 주방 데이터 대신 작은 샘플 데이터가 들어 있고, 루트의 `.kitchen-sample-data` 표시 파일이 있으면 운영 배포를 거부한다(`.kitchen-sample-data`, `scripts/sample-data.mjs`). 운영 배포는 별도 비공개 저장소에서 한다(`scripts/sample-data.mjs` 주석). 저장소는 공개(public)이다. 코드는 2026-11-15 첫 내보내기 뒤 갱신되지 않았다(GitHub 커밋 기록). 라이선스 없음, All rights reserved(`NOTICE`).

## 2. 운영 브랜치와 배포 방식

- 기본 브랜치이자 유일한 브랜치: `main`.
- 이 저장소에서 운영 배포는 일어나지 않게 되어 있다. `wrangler deploy`는 `wrangler.jsonc`의 빌드 명령 `node scripts/cloudflare-build.mjs`를 먼저 돌리는데, 여기서 Cloudflare CI 밖 배포는 막고(`scripts/remote-d1-migration-guard.mjs`의 `classifyBuildForD1Inspection`), CI의 `main` 빌드는 샘플 데이터 표시 파일 때문에 거부한다(`scripts/sample-data.mjs`의 `assertProductionDataset`). CI의 `main` 외 브랜치 빌드는 "nonproduction"으로 분류되어 통과한다.
- 이 저장소가 Cloudflare Workers Builds에 연결되어 있는지는 확인 못 함. `main` 커밋에 Cloudflare 체크 실행 기록은 없다(커밋 check-runs API).
- `wrangler.jsonc`의 Worker 이름·D1 이름은 운영 쪽 이름과 같다. 다른 Cloudflare 계정에서 이 트리를 배포하려면 이름과 `public/site-config.js`의 `d1DatabaseId`부터 바꿔야 한다(현재 값은 0으로 채운 자리표시자).
- GitHub Actions: `.github/workflows/repo-check.yml`이 모든 브랜치 push와 수동 실행에서 돈다. 배포는 하지 않는다(`wrangler deploy --dry-run`, 자격 증명 제거). 공개 저장소에서는 push마다 실행되고, 비공개 저장소에서는 수동 실행만 된다(`if: !github.event.repository.private || …`).
- 문서 PR 대상: `main`. 병합하면 `repo-check.yml`이 한 번 돈다. 배포는 일어나지 않는다.

## 3. 로컬에서 시험 돌리는 명령

Node.js 24 기준(`README.md`, `repo-check.yml`). 의존성 설치 단계는 없다(`package.json`에 dependencies 없음).

```
npm run check        # = node scripts/run-checks.mjs, scripts/check-*.mjs 전부 실행
npm test             # 같은 명령
```

샘플 데이터 트리에서는 실제 데이터가 필요한 검사는 `SKIP`으로 끝난다(`scripts/sample-data.mjs`의 `requireKitchenDataset`).

로컬 Worker 실행(`README.md`, `repo-check.yml`; 로컬 D1만 사용):

```
npx wrangler d1 migrations apply DB --local
npx wrangler dev --local --var OWNER_PASSWORD:<로컬용 비밀번호>
```

CI의 dry-run 번들 검사는 `npx --yes wrangler@4.160.1 deploy --dry-run --outdir .wrangler-dry-run`이며, 실행 전에 환경 변수 `MLK_REPO_CHECKS_ALREADY_PASSED`·`WRANGLER_COMMAND`·`WORKERS_CI`·`WORKERS_CI_BRANCH`·`WORKERS_CI_COMMIT_SHA`와 `.mlk-repo-checks-passed` 파일을 준비한다(`repo-check.yml`). 로컬에서 그대로 재현하는 절차는 저장소에 따로 없다.

## 4. 건드리면 안 되는 것

- `.kitchen-sample-data` 삭제 금지: 운영 배포 차단 장치다(`scripts/sample-data.mjs`, `scripts/check-sample-data-guard.mjs`).
- 원격 D1: `wrangler d1 migrations apply … --remote`, `wrangler d1 execute … --remote` 같은 원격 명령을 돌리지 말 것. 빌드는 원격 D1을 SELECT로만 읽고(`scripts/remote-d1-migration-guard.mjs`), 자동 마이그레이션 적용은 막혀 있다(`scripts/cloudflare-build.mjs`의 `MLK_APPLYING_D1_MIGRATIONS` 검사).
- 서버 백업 복원 `POST /api/backups/restore`는 운영 상태를 덮어쓴다(`src/backup-service.js`). 시험은 로컬 D1에서만.
- Worker cron(`wrangler.jsonc`, 매시 55분)은 배포된 환경에서 오래된 백업·이력·접속 기록·공유 링크를 삭제한다(`src/backup-service.js`, `src/worker.js`, `src/access-service.js`, `src/share-service.js`의 `DELETE FROM`). 보존 기간을 바꾸면 데이터가 지워질 수 있다.
- 과금·외부 호출: Cloudflare Browser Rendering 바인딩 `BROWSER`(공유 화면 스크린샷, `src/share-entry.js`), OpenRouter·Gemini API(`src/food-ai.js`), 공공데이터포털 API(`src/food-research.js`), GitHub API 쓰기(`src/ai-snapshot-service.js`, `AI_SNAPSHOT_GITHUB_TOKEN`이 있을 때만). 코드상 OpenRouter는 무료 모델(`openrouter/free`)만 쓴다(`src/food-ai.js`).
- 비밀값은 Cloudflare Secret에만 둔다. 이 저장소는 공개이므로 값이 커밋되면 바로 노출된다.
- `AI_SNAPSHOT_REPO`는 비공개 저장소여야 한다. 공개 대상이면 코드가 거부한다(`src/ai-snapshot-service.js` 주석).

## 5. 되돌리는 방법

- 이 저장소에는 배포가 없으므로 되돌릴 운영 배포도 없다. 코드는 `git revert <커밋>` 후 `main`에 push.
- 앱 데이터 복원 수단은 앱 안의 서버 백업(일일·수동·복원 직전 snapshot)과 `/api/backups/restore`다(`src/backup-service.js`). 이 저장소와는 별개로 배포된 환경에서만 의미가 있다.
- D1 마이그레이션에는 되돌리기(down) 파일이 없다(`migrations/`).

## 6. 환경 변수·시크릿 이름

| 이름 | 어디서 쓰는지 |
| --- | --- |
| `DB` | D1 바인딩(`wrangler.jsonc`, `src/*.js` 전반) |
| `ASSETS` | 정적 자산 바인딩(`wrangler.jsonc`, `src/access-entry.js`, `src/worker.js`) |
| `BROWSER` | Browser Rendering 바인딩(`wrangler.jsonc`, `src/share-entry.js`) |
| `OWNER_PASSWORD` | 소유자 로그인·세션 HMAC(`src/auth-service.js`, `src/login-security.js`, `src/worker.js`) |
| `PURCHASE_INTAKE_TOKEN` | 구매 수집기 입구 인증(`src/food-intake.js`, `scripts/purchase-intake-client.mjs`) |
| `OPENROUTER_API_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `FOOD_AI_PROVIDER` | 라벨 사진 AI 판독(`src/food-ai.js`) |
| `PUBLIC_DATA_SERVICE_KEY` | 공공데이터포털 영양 API(`src/food-research.js`) |
| `AI_SNAPSHOT_GITHUB_TOKEN`, `AI_SNAPSHOT_REPO`, `AI_SNAPSHOT_BRANCH`, `AI_SNAPSHOT_ORIGIN`, `AI_SNAPSHOT_MIN_HOURS`, `AI_SNAPSHOT_DISPATCH_AUDIT`, `AI_SNAPSHOT_AUDIT_MIN_HOURS`, `AI_SNAPSHOT_SHARE_TOKEN`, `AI_SNAPSHOT_LITE` | cron AI 스냅샷 게시(`src/ai-snapshot-service.js`) |
| `MLK_PURCHASE_INTAKE_ENDPOINT` | 구매 수집 클라이언트 전송 주소(`scripts/purchase-intake-client.mjs`) |
| `WRANGLER_COMMAND`, `WORKERS_CI`, `WORKERS_CI_BRANCH`, `WORKERS_CI_COMMIT_SHA`, `MLK_REPO_CHECKS_ALREADY_PASSED`, `MLK_APPLYING_D1_MIGRATIONS` | 빌드 게이트(`scripts/cloudflare-build.mjs`, `scripts/remote-d1-migration-guard.mjs`, `repo-check.yml`) |

GitHub Actions의 `secrets.*`·`vars.*`는 쓰지 않는다(`repo-check.yml`).

## 7. 지금 실패 중인 워크플로·눈에 띄는 문제

- 실패 중인 워크플로는 없다. "Repository consistency check"는 2026-11-15 `main` push 때 `skipped`(그때 비공개)였고, 공개 상태의 첫 실제 실행(2026-12-12, 이 문서 PR 브랜치 push)은 `success`였다(Actions API).
- `repo-check.yml`의 브라우저 검사 단계는 `scripts/browser-nutrition-ui-smoke.mjs`가 있을 때만 도는데, 이 트리에는 그 파일이 없어 항상 건너뛴다.
- 이 트리는 비공개 저장소의 내보내기 스크립트로 만들어진다. 그 스크립트의 갱신 모드는 이 저장소의 `.git` 밖 파일을 모두 지우고 새 트리로 다시 채운 뒤 커밋한다. 그래서 이 `AGENTS.md`는 비공개 저장소의 내보내기 overlay에도 같은 내용으로 넣어 두었다(2026-12-12) — 이 파일을 고칠 때는 그쪽도 같이 고쳐야 다음 갱신 때 되돌아가지 않는다. 그 스크립트는 이 저장소에 없다.
- 2026-11-15 이후 갱신이 없어 운영 쪽 코드보다 뒤처졌을 수 있다(확인 못 함).
