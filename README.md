---
title: bin
description: ~/githubs 워크스페이스 횡단 공통 명령줄 인터페이스 진입점 허브 (자체 제작 도구 21종 + 외부 @oss·시스템 번들 도구 39종 POSIX 상대 심볼릭 링크 저장소)
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-10'
updated_date: '2026-12-20'
---
<!--
[왜] 여러 저장소와 외부 번들에 흩어진 공통 실행 스크립트 경로를 단일 상대 심볼릭 링크 허브로 모아 PATH 오염과 전역 바이너리 버전 드리프트를 차단한다.
[동작] ~/githubs/bin 아래 자체 제작 21종과 외부 @oss·시스템 번들 39종의 POSIX 상대 심볼릭 링크(120000)를 유지하고 ~/.local/bin/*에서 단일 허브 불변식(R1·R2)으로 연결한다.
[확인] cli-catalog verify --strict, dev-toolchain workspace tools audit, cli-audit --catalog --strict, docsync check --strict, source-header lint --strict 실행으로 전수 정합성을 검증한다.
[한계] 상대 심볼릭 링크만 추적하므로 단독 클론으로 실행되지 않으며 상위 ~/githubs 배치(dev-toolchain workspace bootstrap·sync)가 필요하다.
-->

# bin

- **소개**: `~/githubs` 워크스페이스 전역에서 저장소 종류와 무관하게 사용하는 총 60종의 공통 명령줄 인터페이스(자체 제작 도구 21종 + 버전 고정 외부 `@oss`·시스템 번들 도구 39종)를 POSIX 상대 심볼릭 링크(`120000`)로 통합 관리하는 단일 실행 허브 저장소입니다.
- **실측 · 특징**: 추적 심볼릭 링크 `60종`(`github-repo` 21종 · `oss-bundle`/시스템 39종), 비실행 문서·설정 `0644` 고정, `cli-catalog verify --strict`·`dev-toolchain workspace tools audit`·`cli-audit`(`CLI-01~CLI-09`) 드리프트 `0건` 검증; 단독 클론 불가(상위 `~/githubs` 배치 필요).
- **색인 · 설치**: `dev-toolchain workspace bootstrap` · `cli-catalog list --kind all` · [전체 문서 색인 (`docs/README.md`)](docs/README.md)
- **운영 · 보안 경계**: [보안 · 권한 경계 (`docs/security-boundary.md`)](docs/security-boundary.md) · [`R1`·`R2` 단일 허브 불변식 및 도메인 제외 경계](docs/security-boundary.md#1-단일-허브-및-심볼릭-링크-경계)
- **검증 · 근거**: [표준 검증 리포트 (`docs/docsync/VERIFICATION.md`)](docs/docsync/VERIFICATION.md) · [단일 사실 원장 (`docs/docsync/facts.v1.json`)](docs/docsync/facts.v1.json) · [`LICENSE`](LICENSE)

## 1. 핵심 구조

모든 전역 호출은 `~/.local/bin/<명령>`에서 `~/githubs/bin/<명령>`을 경유해 각 저장소 또는 `../opensource/in-use/<패키지>/current/...`로 연결되는 2단계 단일 허브(`R1`·`R2` 불변식)를 따릅니다.

| 계층 (`origin`) | 수량 | 심볼릭 링크 규칙 및 경계 | 조회 · 감사 기준 |
| :--- | :---: | :--- | :--- |
| **자체 제작 도구 (`github-repo`)** | `21종` | `../<저장소>/...` 상대 심볼릭 링크 (`120000`), 운영체제 기본 명령과 이름 충돌 금지 | `cli-catalog list --kind self` · `cli-audit --catalog` |
| **외부 오픈소스 · 시스템 번들 (`oss-bundle`)** | `39종` | `../opensource/in-use/<패키지>/current/...` 버전 고정 번들(`dev-toolchain/.tool-versions`, `jq`는 `/usr/bin/jq`) | `cli-catalog list --kind oss` · `dev-toolchain workspace tools status` |
| **운영체제 · 셸 빌트인 (`os-builtin`)** | 비복제 | `cd`, `pwd`, `grep`, `sed`, `awk`, `git`, `python3` 등은 심볼릭 링크를 만들지 않고 시스템 경로 사용 | `cli-catalog list --kind builtin` |

## 2. 저장소 구조

```text
bin/
├── <자체 제작 명령 21종>         # POSIX 상대 심볼릭 링크 (120000, ../<저장소>/...)
├── <외부 @oss·시스템 명령 39종>  # POSIX 상대 심볼릭 링크 (120000, ../opensource/in-use/...)
├── docs/
│   ├── README.md                 # 저장소 전체 문서 색인 및 파싱 규약 안내
│   ├── security-boundary.md      # R1·R2 단일 허브 불변식, 심볼릭 링크·도메인 분리 보안 경계
│   └── docsync/                  # facts.v1.json · evidence.v1.json · VERIFICATION.md
├── .docsync.json                 # docsync v2 선언적 매니페스트 (meta_ops)
├── .source-header.json           # source-header 문서 머리말 검증 범위 설정
├── README.md                     # 통합 명령 목록 및 5단 요약 대문 (0644)
└── LICENSE                       # AGPL-3.0-only 전문 (0644)
```

### 자체 제작 명령줄 도구 진입점 (`21종`, `origin: github-repo`)

| 명령 (`bin/*`) | 상대 심볼릭 링크 대상 | 소속 저장소 및 역할 |
| :--- | :--- | :--- |
| `agent-orchestrator` | `../coralstay-software-factory/components/agent-orchestrator/build/install/agent-orchestrator/bin/agent-orchestrator` | 격리 `git worktree` 에이전트 프로세스 스폰·회수·독립 `Verdict` 판정기 |
| `agile-hooks-install` | `../coralstay-software-factory/components/claude-code-agile-hooks/install.sh` | 애자일·테스트 주도 개발·Touch ID 계획 승인 런타임 훅 설치기 |
| `build-diagrams` | `../coralstay-software-factory/design/build-diagrams.py` | 소프트웨어 설계서용 테마 적응형 Graphviz/Mermaid SVG 다이어그램 빌더 |
| `central-docs` | `../dev-tools/central-docs-collector/central-docs-collector.py` | 전 채널 프롬프트·결정·커밋 다계층 개인식별정보 정화 수집기 |
| `ck` | `../session-checkpoints/ckpt.py` | 전 저장소 에이전트 세션 체크포인트 3명령(`ls`·`go`·`save`) 및 프로그래머블 파이프 명령줄 도구 |
| `cli-audit` | `../dev-tools/engineering-baselines/cli-audit.py` | POSIX·GNU·`NO_COLOR`·JSON Schema 2020-12·표준 도움말·닫힌 파이프 블랙박스 계약 감사기 (`CLI-01`~`CLI-09`) |
| `cli-catalog` | `../dev-tools/engineering-baselines/cli-catalog.py` | `~/githubs/bin` 60종 명령 단일 정본 카탈로그(`bin-cli-catalog.json`)·파이프 조합·JSON 스키마 조회기 |
| `cli-matrix` | `../dev-tools/engineering-baselines/cli-matrix.py` | 에이전트 매 턴 명령어 실행 매트릭스·스냅샷(`NDJSON`) 기록 및 실험 루브릭 자동 채점기 |
| `dev-toolchain` | `../dev-tools/dev-toolchain/install.sh` | 언어 런타임(`asdf`)·`@oss` 46종 번들·워크스페이스 심링크/담당·다중 저장소 런타임(`runtime`)·역방향 감사(`tools audit`) 매니저 |
| `dev-toolchain-uninstall` | `../dev-tools/dev-toolchain/uninstall.sh` | `dev-toolchain` 관리 심링크 및 런타임 정리 스크립트 |
| `docsync` | `../docsync/docsync.py` | 오프라인 결정론적 프로젝트 유형별 문서 매트릭스·`README` 5단 포맷 검증·스캐폴딩·구조화 사실 원장·`SVG` 배지 엔진 |
| `eng-standards` | `../dev-tools/engineering-standards/eng-standards.py` | SWEBOK·PMBOK·ISO 29119·ISTQB·IEEE 1012·OWASP ASVS 표준 문서·템플릿 조회·검색·검증기 |
| `git-commit-tool` | `../coralstay-software-factory/components/coding-agent-git-commit-tool/install.sh` | `prepare-commit-msg` 기반 태스크·에이전트 프로비넌스 트레일러 훅 설치기 |
| `krayctl` | `../dev-tools/ebpf-wire-to-code-tracer/bin/kray` | `L2 XDP ~ L7 Uprobe` 커널 eBPF 나노초 지연 추적 컨트롤러 |
| `refactoring-domain` | `../dev-tools/refactoring-domain/refactoring-domain.py` | 반례 주도 이중 진화 루프 기반 도메인 로직 리팩토링(Domain Refactoring) 보편 검증 명령줄 인터페이스 |
| `refactoring-mechanical` | `../dev-tools/refactoring-mechanical/refactoring-mechanical.py` | 기계적 리팩토링(Mechanical Refactoring) 전용 13개 언어·8개 프레임워크·PostgreSQL 단일 고정 순서 강제 전략 선택·검증기 (도메인 리팩토링 제외) |
| `req-lint` | `../dev-tools/requirements-engineering/req-lint.py` | `ISO/IEC/IEEE 29148` · `RFC 2119` · `EARS` 요구사항 명세 및 양방향 추적성 매트릭스 린터 |
| `source-header` | `../dev-tools/source-header/source-header.py` | 23종 확장자 SPDX·YAML 머리말 및 `[왜·동작·확인·한계]` 4절 주석 린터 |
| `troubleshooting` | `../troubleshooting/troubleshooting.py` | 근본 원인 분석 기록(`troubleshooting-N.md`)·재현 폴더 조회·검색·검증·스캐폴딩 도구 |
| `upkeep` | `../upkeep/upkeep.py` | `~/githubs` 운영 런북·스크립트·에이전트 규칙 동기화 읽기 전용 점검 도구 |
| `work-order` | `../coralstay-software-factory/components/claude-code-agile-hooks/scripts/work_order.py` | `Backlog.md` 태스크 위상 정렬 작업 순서 조회·검증기 |

## 3. 빠른 시작

```bash
cli-catalog list --kind all                                                      # 자체 21종 · @oss 39종 · 빌트인 3계층 조회
cli-catalog verify --strict                                                      # bin-cli-catalog.json vs ~/githubs/bin 정합성 검증
dev-toolchain workspace tools audit                                              # 미분류 후보 · 낡은 제외 · README 목록 · OS 충돌 감사
dev-toolchain workspace status                                                   # 저장소 배치 및 R1·R2 심볼릭 링크 상태 점검
cli-audit --catalog --jobs 4 --timeout 15 --help-contract --broken-pipe --strict # 자체 21종 CLI-01~CLI-09 블랙박스 계약 감사
docsync check --strict . && source-header lint --strict                          # 문서 포맷 · 매트릭스 · 머리말 일괄 검증
```

### 외부 오픈소스(`@oss`) · 시스템 번들 명령 진입점 (`39종`, `origin: oss-bundle` / `/usr/bin/jq`)

외부 도구는 `../opensource/in-use/<패키지>/current/...` 상대 링크를 통해 `dev-toolchain/.tool-versions`에 버전 고정된 오프라인 번들을 가리킵니다(`jq`는 macOS 기본 `/usr/bin/jq` 시스템 바이너리).

`actionlint`, `asdf`, `backlog`, `bat`, `bats`, `btop`, `checkov`, `conftest`, `docker-compose`, `fzf`, `fzf-tmux`, `gh`, `gitleaks`, `hyperfine`, `infracost`, `jq`, `k3d`, `k6`, `kubeconform`, `nvim`, `podman`, `rg`, `ruff`, `shellcheck`, `shellspec`, `shfmt`, `sqlfluff`, `terraform`, `terraform-docs`, `tflint`, `tig`, `tldr`, `tmux`, `tmuxinator`, `tokei`, `trivy`, `vim`, `vulture`, `yq`

## 4. 문서 지도

| 문서 | 경로 | 내용 |
| :--- | :--- | :--- |
| **보안 · 권한 경계** | [`docs/security-boundary.md`](docs/security-boundary.md) | `R1`·`R2` 단일 허브 불변식, 심볼릭 링크 경계, 운영체제 명령 충돌 차단, 도메인 제외 기준 |
| **전체 문서 색인** | [`docs/README.md`](docs/README.md) | 저장소 전체 문서 역할 목록 및 `bin/README.md` 자동 감사 파싱 규약 |
| **실측 검증 리포트** | [`docs/docsync/VERIFICATION.md`](docs/docsync/VERIFICATION.md) | `docsync` 결정론 검증 결과, 단일 사실 원장 해시 및 재현 명령 |
| **단일 사실 원장** | [`docs/docsync/facts.v1.json`](docs/docsync/facts.v1.json) | `VERIFICATION.md` 생성에 사용되는 오프라인 결정론 JSON 원장 |
| **문서일치 매니페스트** | [`.docsync.json`](.docsync.json) | `schema_version: 2`, `project_type: meta_ops` 선언적 검증 설정 |
| **라이선스 전문** | [`LICENSE`](LICENSE) | `AGPL-3.0-only` 전문 |

## 5. 적용 경계 및 라이선스

- **포함 · 제외 경계**: 저장소 종류와 무관하게 전역에서 사용하는 `@oss` 공용 도구와 횡단 공학·거버넌스 명령만 등록합니다. 특정 도메인 종속 앱(`freeride` 전용 `doctree`·`hc`, `omnivim` 전용 `omnivim`/`omnivim-ai`/`practice`/`check`/`reset`)은 `dev-toolchain/workspace/tools-ignore.tsv`에 사유를 명시해 제외하고 각 도메인 경로에서 실행합니다.
- **빌트인 · 실행 한계**: `cd`, `pwd`, `echo`, `printf`, `export`, `read`, `test`, `cat`, `ls`, `find`, `grep`, `sed`, `awk`, `sort`, `uniq`, `wc`, `head`, `tail`, `git`, `python3` 등 운영체제·셸 빌트인은 심볼릭 링크로 복제하지 않습니다. 이 저장소는 상대 심볼릭 링크만 Git으로 추적하므로 단독 클론만으로는 실행되지 않으며 상위 `~/githubs` 배치(`dev-toolchain workspace bootstrap`·`sync`)가 필요합니다. 문서·설정 파일은 `0644` 비실행 모드로 유지합니다.
- **라이선스**: `AGPL-3.0-only` ([`LICENSE`](LICENSE)).
