# 그린캠퍼스 — 서비스 디자인 시연용 웹앱

배달의민족 UI를 참고한 비공식 학생 디자인 프로젝트입니다. 실제 배달·결제·학교 인증·채팅·포인트 적립 서비스가 아닙니다. 데이터는 브라우저에 저장되는 시연용입니다. 실제 학생증 등 개인정보는 입력하지 마세요.

## GitHub Pages 배포
1. GitHub에서 새 Public 저장소 `green-campus`를 생성합니다.
2. 이 폴더 안의 파일과 폴더를 저장소의 main 브랜치 루트에 업로드합니다. ZIP 자체를 올리지 마세요.
3. `.github/workflows/deploy.yml`이 존재하는지 확인합니다. 없으면 GitHub Add file → Create new file에서 해당 경로로 파일을 생성하고 제공된 YAML을 붙여넣습니다.
4. Settings → Pages → Build and deployment → Source → GitHub Actions를 선택합니다.
5. Actions → Deploy Green Campus to GitHub Pages → Run workflow를 선택합니다. 이후 main 브랜치 수정 시 자동 재배포됩니다.
6. 배포가 성공하면 Settings → Pages → Visit site에서 접속합니다.

## 로컬 실행
Node.js 24 및 pnpm 10 환경에서 `pnpm install --frozen-lockfile` 후 `pnpm dev`를 실행합니다. `pnpm build`는 dist를 생성합니다.

## 참고
최신 반납 완료 화면 버전의 App.tsx, 기존 스크롤바 CSS, 원본 이미지와 의존성 잠금 파일을 사용합니다. 외부 폰트는 접속 환경에 따라 대체 폰트로 표시될 수 있습니다.
