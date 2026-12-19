---
title: bin
description: ~/githubs 워크스페이스 횡단 공통 CLI 진입점 허브 (~/githubs 저장소 자체 제작 도구 19종 + 외부 @oss·시스템 번들 도구 39종 POSIX 상대 심볼릭 링크 저장소)
authors: [coralstay]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-10'
updated_date: '2026-12-19'
---

# bin (`~/githubs/bin`)

`~/githubs` 워크스페이스 전역에서 저장소 종류와 무관하게 가로질러 쓰는 **총 58종의 공통 CLI 명령(`~/githubs` 저장소 자체 제작 도구 `19종` + 버전 고정 외부 `@oss`/시스템 번들 도구 `39종`)** 을 단일 디렉터리 상대 심볼릭 링크로 묶어 관리하는 통합 실행 허브 저장소입니다. 운영체제·셸 빌트인 명령어(`cd`, `pwd`, `grep`, `awk`, `sed`, `git`, `python3` 등)는 심볼릭 링크로 복제하지 않으며 `cli-catalog list --kind builtin`으로 명확히 구분해 조회합니다.

---

## 1. 설계 결정 (`Why · How · Verify · Limit`)

| 항목 | 내용 |
| :--- | :--- |
| **1. 왜 필요한가 (`Why`)** | 여러 저장소(`dev-tools/*`, `coralstay-software-factory/*`, `opensource/in-use/*`)마다 공통 실행 스크립트 경로가 흩어져 있으면 `PATH`가 오염되고 시스템 전역 바이너리와 버전이 섞이는 드리프트가 발생합니다. |
| **2. 어떻게 동작하는가 (`How`)** | 워크스페이스 전역에서 공통으로 쓰는 횡단 CLI 진입점만 `~/githubs/bin/<명령>` 아래 **POSIX 상대 심볼릭 링크(`120000` Git tree entry)** 로 모으고, 사용자 홈 `~/.local/bin/<명령>`은 오직 `~/githubs/bin/<명령>`만을 가리키도록 단일 허브(`R1`·`R2` 불변식)로 연결합니다. |
| **3. 무엇으로 확인하는가 (`Verify`)** | `dev-toolchain workspace status`, `dev-toolchain workspace tools status`, `dev-toolchain workspace tools audit`, `cli-catalog verify --strict`, `cli-audit --catalog --jobs 4 --timeout 15 --help-contract --broken-pipe --strict` 실행 시 58개 심볼릭 링크 정합성·미분류 CLI 후보·OS 기본 명령 충돌·`bin/README.md`·`bin-cli-catalog.json` 드리프트 `0건` 및 19종 `CLI-01~CLI-09` 전수 통과(`exit 0`)로 확인합니다. |
| **4. 적용 경계 및 한계 (`Limit`)** | **포함 경계**: 저장소 종류와 무관하게 전역에서 쓰는 `@oss` 공용 도구와 횡단 공학·거버넌스 CLI만 둡니다. 특정 도메인·프로젝트 종속 앱(`freeride` 전용 `doctree` · `hc`, `omnivim` 전용 `omnivim`/`omnivim-ai`/`practice`/`check`/`reset`)은 `workspace/tools-ignore.tsv`에 사유를 명시해 제외하고 각 도메인 경로에서 실행합니다. 이 저장소는 상대 심볼릭 링크만 Git으로 추적하므로 단독 클론만으로는 실행되지 않으며 상위 `~/githubs` 배치(`dev-toolchain workspace bootstrap` · `sync`)가 필요합니다. 문서 파일(`README.md`, `LICENSE`)은 `0644` 비실행 모드로 유지합니다. |

---

## 2. `~/githubs` 저장소 자체 제작 CLI 진입점 (`19종`, `origin: github-repo`)

| 명령 (`bin/*`) | 상대 심볼릭 링크 대상 | 소속 저장소 및 역할 |
| :--- | :--- | :--- |
| `agent-orchestrator` | `../coralstay-software-factory/components/agent-orchestrator/build/install/agent-orchestrator/bin/agent-orchestrator` | 격리 `git worktree` 에이전트 프로세스 스폰·회수·독립 `Verdict` 판정기 |
| `agile-hooks-install` | `../coralstay-software-factory/components/claude-code-agile-hooks/install.sh` | 애자일·TDD·Touch ID 계획 승인 런타임 훅 설치기 |
| `build-diagrams` | `../coralstay-software-factory/design/build-diagrams.py` | SDD 설계서용 테마 적응형 Graphviz/Mermaid SVG 다이어그램 빌더 |
| `central-docs` | `../dev-tools/central-docs-collector/central-docs-collector.py` | 전 채널 프롬프트·결정·커밋 다계층 PII 정화 수집기 |
| `ck` | `../session-checkpoints/ckpt.py` | 전 저장소 에이전트 세션 체크포인트 3명령(`ls`·`go`·`save`) 및 프로그래머블 파이프 CLI |
| `cli-audit` | `../dev-tools/engineering-baselines/cli-audit.py` | POSIX·GNU·`NO_COLOR`·JSON Schema 2020-12·표준 도움말·닫힌 파이프 블랙박스 계약 감사기 (`CLI-01`~`CLI-09`) |
| `cli-catalog` | `../dev-tools/engineering-baselines/cli-catalog.py` | `~/githubs/bin` 58종 명령 단일 정본 카탈로그(`bin-cli-catalog.json`)·파이프 조합·JSON 스키마 조회기 |
| `cli-matrix` | `../dev-tools/engineering-baselines/cli-matrix.py` | 에이전트 매 턴 명령어 실행 매트릭스·스냅샷(`NDJSON`) 기록 및 실험 루브릭 자동 채점기 |
| `dev-toolchain` | `../dev-tools/dev-toolchain/install.sh` | 언어 런타임(`asdf`)·`@oss` 46종 번들·워크스페이스 심링크/담당·다중 저장소 런타임(`runtime`)·역방향 CLI 감사(`tools audit`) 매니저 |
| `dev-toolchain-uninstall` | `../dev-tools/dev-toolchain/uninstall.sh` | `dev-toolchain` 관리 심링크 및 런타임 정리 스크립트 |
| `docsync` | `../docsync/docsync.py` | 오프라인 결정론적 다중 저장소 문서일치·사실 원장(`facts.v1.json`)·마커 슬롯·주장 린트·`SVG` 배지·`.legacy` 아카이브 엔진 |
| `eng-standards` | `../dev-tools/engineering-standards/eng-standards.py` | SWEBOK·PMBOK·ISO 29119·ISTQB·IEEE 1012·OWASP ASVS 표준 문서·템플릿 조회·검색·검증기 |
| `git-commit-tool` | `../coralstay-software-factory/components/coding-agent-git-commit-tool/install.sh` | `prepare-commit-msg` 기반 태스크·에이전트 프로비넌스 트레일러 훅 설치기 |
| `krayctl` | `../dev-tools/ebpf-wire-to-code-tracer/krayctl` | `L2 XDP ~ L7 Uprobe` 커널 eBPF 나노초 지연 추적 컨트롤러 |
| `req-lint` | `../dev-tools/requirements-engineering/req-lint.py` | `ISO/IEC/IEEE 29148` · `RFC 2119` · `EARS` 요구사항 명세 및 양방향 추적성(`RTM`) 린터 |
| `source-header` | `../dev-tools/source-header/source-header.py` | 23종 확장자 SPDX·YAML 머리말 및 `[왜·동작·확인·한계]` 4절 주석 린터 |
| `troubleshooting` | `../troubleshooting/troubleshooting.py` | 근본 원인 분석 기록(`troubleshooting-N.md`)·재현 폴더 조회·검색·검증·스캐폴딩 도구 |
| `upkeep` | `../upkeep/upkeep.py` | `~/githubs` 운영 런북·스크립트·에이전트 규칙 동기화 읽기 전용 점검 도구 |
| `work-order` | `../coralstay-software-factory/components/claude-code-agile-hooks/scripts/work_order.py` | `Backlog.md` 태스크 위상 정렬 작업 순서 조회·검증기 |

---

## 3. 외부 오픈소스(`@oss`)·시스템 번들 CLI 진입점 (`39종`, `origin: oss-bundle` / `/usr/bin/jq`)

외부 도구는 `../opensource/in-use/<패키지>/current/...` 상대 링크를 통해 `dev-toolchain/.tool-versions`에 핀 고정된 오프라인 번들 버전을 가리킵니다(`jq`는 macOS 기본 `/usr/bin/jq` 시스템 바이너리).

`actionlint`, `asdf`, `backlog`, `bat`, `bats`, `btop`, `checkov`, `conftest`, `docker-compose`, `fzf`, `fzf-tmux`, `gh`, `gitleaks`, `hyperfine`, `infracost`, `jq`, `k3d`, `k6`, `kubeconform`, `nvim`, `podman`, `rg`, `ruff`, `shellcheck`, `shellspec`, `shfmt`, `sqlfluff`, `terraform`, `terraform-docs`, `tflint`, `tig`, `tldr`, `tmux`, `tmuxinator`, `tokei`, `trivy`, `vim`, `vulture`, `yq`

---

## 4. 운영체제·셸 빌트인 명령어와의 경계 (`origin: os-builtin`)

`cd`, `pwd`, `echo`, `printf`, `export`, `read`, `test`, `cat`, `ls`, `find`, `grep`, `sed`, `awk`, `sort`, `uniq`, `wc`, `head`, `tail`, `git`, `python3` 등 POSIX 셸 내장 명령어와 macOS 기본 핵심 유틸리티는 `~/githubs/bin`에 심볼릭 링크를 만들지 않고 시스템 경로를 그대로 사용합니다. 전체 3계층 분류는 `cli-catalog list --kind all`(또는 `--kind self|oss|builtin`)로 조회합니다.

## 라이선스

`AGPL-3.0-only` ([`LICENSE`](./LICENSE))
