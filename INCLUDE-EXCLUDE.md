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
| design 스킬 (42개 파일) | 로고 생성 스크립트가 외부 이미지 생성 API(외부 서비스) 호출 |
| slides 스킬 (6개 파일) | 템플릿이 Chart.js를 외부 CDN에서 로드 |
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

## 폐쇄망 수정판 2026-12-24

CSV의 패키지 설치 및 통신 예시를 정리했습니다. 검색 행과 파일 구성은 유지했습니다.
스킬 지침을 강화하고 저장 시 기존 파일 교체를 막았습니다. HTML 미리보기에는 콘텐츠 보안 정책을 추가했습니다.
원본 검증 보고서는 원본에만 적용됩니다. 별도 수정판 검증 결과를 확인하세요.
