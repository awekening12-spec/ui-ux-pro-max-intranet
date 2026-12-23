# ui-ux-pro-max — 폐쇄망(내부망) 버전

nextlevelbuilder/ui-ux-pro-max-skill(MIT)의 핵심 스킬만 분리해, 외부 네트워크 없이 동작하도록 정리한 버전입니다.

## 무엇이 다른가
- 핵심 스킬 `ui-ux-pro-max`만 포함 (design/slides/ui-styling 등 외부 API·CDN·외부 문서 참조 스킬 제외)
- 데이터·스크립트·문서에서 외부 URL 전부 제거, Google Fonts 참조 제거(시스템 폰트 대체)
- Python 표준 라이브러리만 사용, 패키지 설치 불필요
- 검증 410건 통과 (VALIDATION.md 참고)

## 사용법
Python 3만 있으면 됩니다.

    cd ui-ux-pro-max/scripts
    python3 search.py "semiconductor fab equipment monitoring dashboard" --design-system
    python3 search.py "keyboard focus modal" --domain ux

업종 규칙 194개, 스타일 80개, 색상 팔레트 194개, 타이포 조합 74개 중에서 맞는 조합을 골라 패턴·색상·타이포·피할 것·납품 체크리스트를 출력합니다.
폰트 추천은 이름만 나오므로 실제 폰트는 보유 폰트로 대체하세요.

자세한 설치·사용법은 README-KR.md, 포함/제외 목록은 INCLUDE-EXCLUDE.md를 보세요.

## 라이선스
원본 MIT 라이선스 (ui-ux-pro-max/LICENSE)
