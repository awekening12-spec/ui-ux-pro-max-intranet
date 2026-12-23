# 포함 / 제외 목록

원본 커밋: 8b5fb8cac306bca82d2842e99231f3ff561955ef (2026-12-23 확인)
원본 레포 전체: 파일 813개, 32MB / 핵심 스킬 폴더: 파일 92개, 3.9MB

## 포함 (49개 파일 + README 2개)
| 항목 | 내용 |
|---|---|
| ui-ux-pro-max/SKILL.md | 스킬 본문 (오프라인 주의 문구 추가) |
| ui-ux-pro-max/references/ 2개 | quick-reference, pro-rules (외부 URL 없음) |
| ui-ux-pro-max/scripts/ 5개 | search, core, design_system, preview, reasoning_contract (전부 Python 표준 라이브러리만 사용, 네트워크 호출 없음) |
| ui-ux-pro-max/data/ 40개 | CSV 38개 + JSON 2개 등 로컬 데이터 (외부 URL 제거 후 포함) |
| ui-ux-pro-max/LICENSE | MIT 라이선스 원문 |
| README-KR.md, INCLUDE-EXCLUDE.md | 이 문서들 |

## 제외
| 항목 | 사유 |
|---|---|
| design 스킬 (42개 파일) | 로고 생성 스크립트가 외부 이미지 생성 API(api.muapi.ai, api.atlascloud.ai 등) 호출 |
| slides 스킬 (6개 파일) | 템플릿이 Chart.js를 CDN(jsdelivr)에서 로드 |
| ui-styling 스킬 (98개 파일) | 외부 문서(shadcn, Tailwind 등) 참조 구조 |
| banner-design, brand, design-system 스킬 | 핵심 스킬이 아니며, design-system은 배경 이미지 fetch 스크립트 포함. 보수적으로 전부 제외 |
| ui-ux-pro-max/scripts/tests/ 43개 파일 | 테스트 코드, 실행에 불필요 |
| ui-ux-pro-max/scripts/validate_data.py | 개발용 데이터 검증 스크립트, Google Fonts URL 포함 |
| CLI(npm), gallery, preview, screenshots 등 레포 나머지 | 스킬 실행에 불필요, npm 설치 전제 |

## 수정 (외부 참조 제거)
| 파일 | 변경 |
|---|---|
| data/*.csv, data/*.json 28개 | http/https URL 전부 제거, typography의 CSS @import 제거 |
| scripts/preview.py | Google Fonts preconnect/stylesheet 링크 제거, 시스템 폰트만 사용 |
| scripts/design_system.py | 외부 토큰 스키마 URL 제거, Google Fonts URL 출력 제거 |
| SKILL.md | 오프라인 빌드 주의 문구 추가 |

## 검증 (2026-12-23, 네트워크 없는 샌드박스)
- grep: 포함 파일 전체에서 `https?://` 0건, 네트워크 호출(urllib.request/requests/socket/subprocess) 0건
- import 전수 확인: 표준 라이브러리 + 내부 모듈만
- 실행 1: `search.py "internal analytics dashboard" --design-system` → 디자인 시스템 정상 출력 (Enterprise Gateway / Data-Dense Dashboard, 색상·타이포 포함)
- 실행 2: `search.py "keyboard focus modal" --domain ux` → 3건 정상 출력
- 실행 3: `--persist --preview` → MASTER.md, preview.html 생성, 생성물 내 URL 0건
