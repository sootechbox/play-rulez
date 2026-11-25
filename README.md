# Play-Rulez

놀이 데이터를 활용한 그래픽 실험 프로젝트 **Play-Rulez**의 소개 웹사이트입니다. 직접 만든 서체(Chart-play)를 타이핑해 보며 크기와 레이아웃 변화를 확인할 수 있습니다.

- 타이핑 미리보기의 문구를 클릭해서 직접 수정할 수 있습니다(영문만 입력됩니다).
- 슬라이더로 글자 크기를 조절합니다. 작을수록 더 많은 문장이, 최소 크기에서는 3단으로 보입니다.
- 초기화 버튼을 누르면 크기 75와 기본 문장으로 돌아갑니다.

## 구성

- `index.html`: 페이지 전체(HTML, CSS, JS 한 파일)
- `assets/fonts/`: Chart-play, ITC Avant Garde 서체
- `assets/images/hero.jpg`: 상단 이미지

빌드 과정이 없는 정적 사이트입니다. `index.html`을 브라우저로 열면 바로 동작합니다.

## 배포 (Vercel)

1. 이 저장소를 GitHub에 push합니다.
2. Vercel에서 **Add New → Project**로 이 저장소를 가져옵니다. Framework Preset은 **Other**, Build Command와 Output Directory는 비워 둡니다.
3. 배포 후 **Settings → Domains**에서 구입한 도메인을 연결합니다.

`main` 브랜치에 push할 때마다 자동으로 다시 배포됩니다.
