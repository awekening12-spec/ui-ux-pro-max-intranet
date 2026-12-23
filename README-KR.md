# UI UX Pro Max 스킬 — 내부망(폐쇄망)용 정리본

원본: nextlevelbuilder/ui-ux-pro-max-skill (GitHub) (MIT, 커밋 8b5fb8ca)
핵심 스킬 `ui-ux-pro-max`만 분리하고 외부 참조를 제거한 오프라인 정리본입니다.

## 설치
1. zip을 풀어 `ui-ux-pro-max` 폴더를 스킬 디렉터리에 복사합니다.
   (예: Claude Code 기준 `.claude/skills/ui-ux-pro-max`)
2. Python 3.x만 필요합니다. 외부 패키지 설치는 없습니다(표준 라이브러리만 사용).

## 사용
스킬 폴더에서 실행합니다.

```
python scripts/search.py "internal analytics dashboard" --design-system -p "Ops Console"
python scripts/search.py "keyboard focus modal" --domain ux
python scripts/search.py "beauty spa wellness service" --design-system --persist --preview -p "Serenity Spa" --output-dir "<프로젝트 경로>"
```

## 오프라인 변경 사항
- 데이터(CSV/JSON) 안의 외부 URL 전부 제거 (문서 링크, Google Fonts URL/CSS import 포함)
- 미리보기 HTML의 Google Fonts 링크 제거, 시스템 폰트만 사용
- 디자인 토큰의 외부 스키마 URL 제거
- 테스트 코드와 개발용 검증 스크립트 제외
- 폰트 이름 추천(typography/google-fonts 도메인)은 이름만 나오며, 실제 폰트 파일은 내부 보유 폰트로 대체해야 합니다.

## 주의
- 스택 데이터(react, threejs 등)에는 예시 코드로 `fetch('/api/...')`, 패키지 설치 안내 문구가 텍스트로 들어 있습니다. 스킬이 실행하는 코드가 아니라 추천 결과에 표시되는 예시입니다.
- 자세한 포함/제외 목록은 INCLUDE-EXCLUDE.md를 보십시오.
