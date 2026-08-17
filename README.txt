표대리의 인생곡 찾기 - API 없는 버전

YouTube Data API 키 없이 바로 사용할 수 있습니다.
앨범아트는 iTunes Search API를 이용합니다.
YouTube는 API 없이 각 곡의 검색 버튼으로 YouTube 검색 결과를 엽니다.

중요한 제한:
YouTube 임베드 플레이어는 특정 VIDEO_ID가 필요합니다. YouTube 공식 문서도 iframe 임베드를 https://www.youtube.com/embed/VIDEO_ID 형태로 설명합니다.
따라서 API 없이 1,678곡의 VIDEO_ID를 자동 검색하는 기능은 넣지 않았고, 대신 곡별 YouTube 검색 버튼을 제공합니다.

PWA:
HTTPS로 배포하면 휴대폰 홈 화면에 추가하여 앱처럼 사용할 수 있습니다.
GitHub Pages에는 압축을 풀어 index.html이 저장소 최상위에 오도록 업로드하세요.
