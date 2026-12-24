# UI UX Pro Max 스킬 — 내부망(폐쇄망)용 정리본

원본: nextlevelbuilder/ui-ux-pro-max-skill  (MIT, 커밋 8b5fb8ca)
핵심 스킬 `ui-ux-pro-max`만 분리하고 외부 참조를 제거한 오프라인 정리본의 v1.0.0 기반 수정판입니다.

## 설치
1. zip을 풀어 `ui-ux-pro-max` 폴더를 스킬 디렉터리에 복사합니다.
   (예: Claude Code 기준 `.claude/skills/ui-ux-pro-max`)
2. 승인된 Python 3 환경만 필요합니다. 외부 패키지 설치는 없습니다(표준 라이브러리만 사용).

## 사용
스킬 폴더에서 실행합니다.

```
python -I -B -S scripts/search.py "internal analytics dashboard" --design-system -p "Ops Console"
python -I -B -S scripts/search.py "keyboard focus modal" --domain ux
python -I -B -S scripts/search.py "beauty spa wellness service" --design-system --persist --preview -p "Serenity Spa" --output-dir "<프로젝트 경로>"
```

## 오프라인 변경 사항
- 데이터(CSV/JSON) 안의 외부 URL 전부 제거 (문서 링크, Google Fonts URL/CSS import 포함)
- 미리보기 HTML의 Google Fonts 링크 제거, 시스템 폰트만 사용
- 디자인 토큰의 외부 스키마 URL 제거
- 테스트 코드와 개발용 검증 스크립트 제외
- 폰트 이름 추천(typography/google-fonts 도메인)은 이름만 나오며, 실제 폰트 파일은 내부 보유 폰트로 대체해야 합니다.

## 폐쇄망 사용 범위

- 검색에는 가상의 일반 용어만 입력합니다. 명령줄과 저장 결과에 입력 내용이 남을 수 있습니다.
- 승인된 로컬 AI와 로컬 Python에서만 사용합니다. AI 도구 자체의 외부 통신은 사내 정책으로 별도 차단합니다.
- 검색 결과에 나온 코드를 실행하지 않습니다. 신규 저장은 요청한 경우에만 링크가 없는 새 로컬 폴더로 지정합니다. 출력 폴더는 하드 링크를 지원해야 합니다.
- 강제 덮어쓰기는 지원하지 않습니다. 미리보기 파일은 자동으로 열리지 않습니다.
- Windows 반입 전 사내 보안 검사 및 사용 승인을 받으세요. 이 수정판은 외부에 게시된 공식 릴리스가 아닙니다.
