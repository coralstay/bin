---
title: docs-index
description: coralstay/bin 전체 문서 색인, 역할별 경로 및 bin/README.md 감사 파싱 규약 안내
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-19'
updated_date: '2026-12-19'
---
<!--
[왜] ~/githubs/bin 저장소의 대문·보안 경계·검증 리포트·매니페스트 위치와 README 자동 파싱 계약을 한곳에서 확인할 수 있는 색인이 필요하다.
[동작] 저장소 내 모든 운영·보안·검증·라이선스 문서를 역할별로 연결하고 dev-toolchain tools audit가 기대하는 README 섹션 규약을 명시한다.
[확인] docsync check --strict . 및 source-header lint --strict 실행으로 상대 링크 실존, 표 정합성, 머리말 규격 통과를 검증한다.
[한계] 개별 도구의 상세 사용법과 카탈로그 스키마 원본은 각 소속 저장소 및 dev-tools/engineering-baselines에서 관리한다.
-->

# 문서 색인 (`coralstay/bin`)

## 1. 저장소 문서 목록

| 구분 | 문서 | 경로 | 설명 |
| :--- | :--- | :--- | :--- |
| **대문** | 통합 허브 루트 안내 | [`README.md`](../README.md) | 5단 요약, 3계층 구조, 자체 제작 19종 표, 외부 `@oss` 39종 목록, 빠른 시작 |
| **보안** | 보안 · 권한 경계 | [`docs/security-boundary.md`](security-boundary.md) | `R1`·`R2` 단일 허브 불변식, 심볼릭 링크 경계, 운영체제 명령 충돌 차단, 도메인 제외 기준 |
| **검증** | 실측 검증 리포트 | [`docs/docsync/VERIFICATION.md`](docsync/VERIFICATION.md) | `docsync` 기계 검증 요약, 사실 원장 `SHA-256` 해시 및 재현 명령 |
| **원장** | 단일 사실 원장 | [`docs/docsync/facts.v1.json`](docsync/facts.v1.json) | `VERIFICATION.md` 생성에 사용되는 오프라인 결정론 JSON 원장 |
| **증거** | 증거 매니페스트 | [`docs/docsync/evidence.v1.json`](docsync/evidence.v1.json) | 원시 증거 출처 및 `facts_sha256` 해시 매니페스트 |
| **설정** | 문서일치 매니페스트 | [`.docsync.json`](../.docsync.json) | `docsync v2` (`project_type: meta_ops`) 선언적 검증 설정 |
| **설정** | 머리말 린트 설정 | [`.source-header.json`](../.source-header.json) | `source-header` 마크다운 검사 포함·제외 경로 선언 |
| **법무** | 라이선스 전문 | [`LICENSE`](../LICENSE) | `AGPL-3.0-only` 전문 |

## 2. `README.md` 자동 감사 파싱 규약

`dev-toolchain workspace tools audit`의 `readme_parser.py`는 루트 [`README.md`](../README.md)에서 다음 두 섹션을 기계적으로 파싱해 실제 `~/githubs/bin/*` 심볼릭 링크 `58종`과 대조합니다.

- **`## 2. 저장소 구조`**: 마크다운 표의 첫 열이 백틱 코드(`` | `<명령>` | ``)인 행에서 자체 제작 명령 `19종`을 추출합니다. 이 절에는 명령 표 외의 백틱 첫 열 표를 추가하지 않습니다.
- **`## 3. 빠른 시작`**: 줄 첫 글자가 백틱(`` ` ``)으로 시작하는 목록 줄에서 외부 오픈소스(`@oss`)·시스템 번들 명령 `39종`을 추출합니다.
