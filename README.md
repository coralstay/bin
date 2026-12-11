---
title: bin
description: ~/githubs 워크스페이스 통합 CLI 진입점 허브 (자체 제작 도구 18종 + @oss 핀 고정 오픈소스 도구 39종 POSIX 상대 심볼릭 링크 저장소)
authors: [coralstay]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-10'
updated_date: '2026-12-10'
---

# bin (`~/githubs/bin`)

`~/githubs` 워크스페이스 전역에서 실행되는 **총 57종의 CLI 명령(자체 제작 도구 `18종` + 버전 고정 `@oss` 오픈소스 번들 도구 `39종`)** 을 단일 디렉터리 상대 심볼릭 링크로 묶어 관리하는 통합 실행 허브 저장소입니다.

---

## 1. 설계 결정 (`Why · How · Verify · Limit`)

| 항목 | 내용 |
| :--- | :--- |
| **1. 왜 필요한가 (`Why`)** | 20여 개 하위 저장소(`dev-tools/*`, `freeride/*`, `coralstay-software-factory/*`, `opensource/in-use/*`)마다 실행 스크립트 경로가 흩어져 있으면 `PATH`가 오염되고 시스템 전역 Homebrew 바이너리와 버전이 섞이는 드리프트가 발생합니다. |
| **2. 어떻게 동작하는가 (`How`)** | 모든 실행 진입점을 `~/githubs/bin/<명령>` 아래 **POSIX 상대 심볼릭 링크(`120000` Git tree entry)** 하나로 모으고, 사용자 홈 `~/.local/bin/<명령>`은 오직 `~/githubs/bin/<명령>`만을 가리키도록 단일 허브(`R1`·`R2` 불변식)로 연결합니다. |
| **3. 무엇으로 확인하는가 (`Verify`)** | `dev-toolchain workspace status`, `dev-toolchain workspace tools status`, `dev-toolchain workspace tools audit` 실행 시 57개 심볼릭 링크 정합성·미분류 CLI 후보·`bin/README.md` 드리프트 `0건`(`exit 0`)으로 확인합니다. |
| **4. 적용 경계 및 한계 (`Limit`)** | 이 저장소는 바이너리 본체를 복제해 담지 않고 **상대 심볼릭 링크만 Git으로 추적**합니다. 따라서 단독 클론만으로는 실행되지 않으며, 상위 `~/githubs` 배치(`dev-toolchain workspace bootstrap` 및 `dev-toolchain sync`)가 함께 구성되어야 대상 실행 파일이 연결됩니다. 문서 파일(`README.md`, `LICENSE`)은 `PATH` 명령 탐색에 걸리지 않도록 비실행(`0644`) 모드로 유지합니다. |

---

## 2. 자체 제작 CLI 진입점 (`18종`)

| 명령 (`bin/*`) | 상대 심볼릭 링크 대상 | 소속 저장소 및 역할 |
| :--- | :--- | :--- |
| `agent-orchestrator` | `../coralstay-software-factory/components/agent-orchestrator/build/install/agent-orchestrator/bin/agent-orchestrator` | 격리 `git worktree` 에이전트 프로세스 스폰·회수·독립 `Verdict` 판정기 |
| `agile-hooks-install` | `../coralstay-software-factory/components/claude-code-agile-hooks/install.sh` | 애자일·TDD·Touch ID 계획 승인 런타임 훅 설치기 |
| `build-diagrams` | `../coralstay-software-factory/design/build-diagrams.py` | SDD 설계서용 테마 적응형 Graphviz/Mermaid SVG 다이어그램 빌더 |
| `central-docs` | `../dev-tools/central-docs-collector/central-docs-collector.py` | 전 채널 프롬프트·결정·커밋 다계층 PII 정화 수집기 |
| `check` | `../dev-tools/omnivim/bin/check` | 헤드리스 Neovim `0.1초` 바이트 `diff` 결정론적 채점기 |
| `cli-audit` | `../dev-tools/engineering-baselines/cli-audit.py` | POSIX·GNU·`NO_COLOR`·`sysexits`·Agent-Ergonomic CLI 블랙박스 계약 감사기 |
| `dev-toolchain` | `../dev-tools/dev-toolchain/install.sh` | 언어 런타임(`asdf`)·`@oss` 48종 번들·워크스페이스 심링크/담당·다중 저장소 런타임(`runtime`)·역방향 CLI 감사(`tools audit`) 매니저 |
| `dev-toolchain-uninstall` | `../dev-tools/dev-toolchain/uninstall.sh` | `dev-toolchain` 관리 심링크 및 런타임 정리 스크립트 |
| `doctree` | `../freeride/doctree/.venv/bin/doctree` | 도서 대장 3-Way 동기화·PDF 위협 감사·OCR/VLM·카타 스캐폴딩 컨트롤러 |
| `git-commit-tool` | `../coralstay-software-factory/components/coding-agent-git-commit-tool/install.sh` | `prepare-commit-msg` 기반 태스크·에이전트 프로비넌스 트레일러 훅 설치기 |
| `krayctl` | `../dev-tools/ebpf-wire-to-code-tracer/krayctl` | `L2 XDP ~ L7 Uprobe` 커널 eBPF 나노초 지연 추적 컨트롤러 |
| `omnivim` | `../dev-tools/omnivim/bin/omnivim` | 4대 에디터 키맵 단일 원천 동기화 CLI |
| `omnivim-ai` | `../dev-tools/omnivim/bin/omnivim-ai` | 키스트로크 시퀀스 실행·검증 보조 러너 |
| `practice` | `../dev-tools/omnivim/bin/practice` | 144개 Vim 편집 연산 실습 드릴 실행기 |
| `req-lint` | `../dev-tools/requirements-engineering/req-lint.py` | `ISO/IEC/IEEE 29148` · `RFC 2119` · `EARS` 요구사항 명세 및 양방향 추적성(`RTM`) 린터 |
| `reset` | `../dev-tools/omnivim/bin/reset` | 편집 실습 버퍼 초기 상태 복원기 |
| `source-header` | `../dev-tools/source-header/source-header.py` | 23종 확장자 SPDX·YAML 머리말 및 `[왜·동작·확인·한계]` 4절 주석 린터 |
| `work-order` | `../coralstay-software-factory/components/claude-code-agile-hooks/scripts/work_order.py` | `Backlog.md` 태스크 위상 정렬 작업 순서 조회·검증기 |

---

## 3. 버전 고정 오픈소스(`@oss`) 번들 CLI 진입점 (`39종`)

모든 외부 도구는 `../opensource/in-use/<패키지>/current/...` 상대 링크를 통해 `dev-toolchain/.tool-versions`에 핀 고정된 오프라인 번들 버전을 가리킵니다.

`actionlint`, `asdf`, `backlog`, `bat`, `bats`, `btop`, `checkov`, `conftest`, `docker-compose`, `fzf`, `fzf-tmux`, `gh`, `gitleaks`, `hyperfine`, `infracost`, `jq`, `k3d`, `k6`, `kubeconform`, `nvim`, `podman`, `rg`, `ruff`, `shellcheck`, `shellspec`, `shfmt`, `sqlfluff`, `terraform`, `terraform-docs`, `tflint`, `tig`, `tldr`, `tmux`, `tmuxinator`, `tokei`, `trivy`, `vim`, `vulture`, `yq`

## 라이선스

`AGPL-3.0-only` ([`LICENSE`](./LICENSE))
