# 옷모아

옷모아 웹앱의 GitHub Pages 배포 파일입니다.

## GitHub에 올리는 방법
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. 이 폴더 안의 `index.html`과 `otmoa-icon.png`를 저장소 최상위(root)에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Deploy from a branch**를 선택하고 `main` 브랜치 / `/(root)`를 지정한 뒤 저장합니다.
5. 잠시 기다린 뒤 표시되는 GitHub Pages 주소로 접속합니다.

## 참고
- `index.html`은 같은 폴더에 있는 `otmoa-icon.png`를 앱 아이콘으로 사용합니다.
- Tailwind CSS, Lucide 아이콘, 웹폰트는 외부 CDN을 사용하므로 인터넷 연결이 필요합니다.
- 현재 HTML에는 Firebase 프로젝트 설정값이 포함되어 있지 않습니다. 따라서 클라우드 계정/동기화 기능을 실제로 사용하려면 Firebase 설정이 별도로 필요합니다.
