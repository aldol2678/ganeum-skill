# Ganeum — Recommendation Command System

Ganeum, in Korean 가늠, is a small instruction skill for an AI assistant. It finishes the current request first, then proposes only the next valid actions for the active goal.

Public package version 0.2.0, prepared 2026-12-23. Its principles are based on RCS version 2.3.2. This repository is not the author's private canon document, and the private Drive canon is not required to use this package.

## 한국어 빠른 시작 · Codex

가늠은 지금 요청을 마친 뒤, 목표에 도움이 되는 다음 행동을 최대 세 개까지 추천합니다. 해 볼 일이 하나면 1번만 나오고, 목표를 달성하면 추천도 끝납니다.

1. 가늠을 써 볼 프로젝트의 루트에서 아래 명령을 실행하세요. Git이 필요합니다.

   ```sh
   git clone https://github.com/aldol2678/ganeum-skill.git .agents/skills/ganeum
   ```

2. 같은 프로젝트에서 새 Codex 대화를 열고 다음처럼 요청하세요.

   > $ganeum 동네 책교환 모임을 준비하고 있어. 토요일 오후 2시, 시립도서관 앞에서 만나고 각자 책 한 권을 가져와. 초대 문구와 당일 준비 목록이 필요해. 지금은 할 일만 추천해 줘. 내가 번호를 고르면 그때 골라서 작성해 줘.

3. 가늠이 추천한 행동을 번호로 고르세요. 아래는 대화의 한 예입니다. 실제 순서와 개수는 상황에 따라 달라집니다.

   | 입력 | 예시 응답 |
   | --- | --- |
   | 위의 첫 요청 | 1. 초대 문구 초안 쓰기 · 위험도 낮음. 2. 당일 준비 목록 만들기 · 위험도 낮음. |
   | `1` | 초대 문구 초안을 쓸게요. “토요일 오후 2시, 시립도서관 앞에서 책 한 권씩 바꿔 읽어요. 교환하고 싶은 책 한 권을 가져오세요!” |
   | `0` | 초대 문구는 준비됐어요. 1. 당일 준비 목록 만들기 · 위험도 낮음. |

`0`만 보내면 현재 상황에 맞춰 추천을 갱신합니다. 이제 `1`은 최신 목록의 1번을 가리킵니다. 초안 작성과 실제 초대 발송은 각각 별도의 행동입니다.

## Claude 앱에 설치

아래 메뉴 이름은 2026-12-23에 Claude 도움말([스킬 사용](https://support.claude.com/en/articles/12512180-use-skills-in-claude), [스킬 만들기](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills))에서 확인한 영어 표기입니다. 실제 화면에서 눌러 보지는 않았으니, 다르면 도움말을 따르세요.

1. 코드 실행 기능을 켭니다. 개인 요금제는 **Settings > Capabilities**에 있습니다. 조직 계정은 관리자 설정에 따라 다를 수 있습니다.

2. `ganeum` 폴더 안에 `SKILL.md`가 들어 있는 ZIP을 만듭니다. Git이 있으면 아래 명령으로 만들 수 있습니다. GitHub의 ZIP 내려받기는 폴더 이름이 스킬 이름과 달라서 그대로 올리면 오류가 날 수 있습니다.

   ```sh
   git clone https://github.com/aldol2678/ganeum-skill.git
   cd ganeum-skill
   git archive --format=zip --prefix=ganeum/ -o ../ganeum.zip HEAD SKILL.md references
   ```

3. 사이드바의 **Plugins**에서 **Add > Upload plugin**을 골라 `ganeum.zip`을 올립니다. 사이드바에 **Customize**가 보이면 **Customize > Skills**에서 **+ > + Create skill > Upload a skill**을 고릅니다.

4. 스킬이 켜져 있는지 보고, 새 대화에서 “다음 뭐 하지”라고 보내 확인합니다.

`SKILL.md`만 설치돼도 작동합니다. 모바일 앱에서 올리는 방법은 도움말에서 확인하지 못했습니다.

## 동작 확인 예시

문구는 달라도 되고, 행동이 맞는지 보면 됩니다.

| 상황 | 입력 | 기대 동작 |
| --- | --- | --- |
| 추천이 1. 안내문 수정, 2. 사진 고르기 | `2` | “사진 고르기”라고 먼저 말하고 그것만 실행한다. |
| 추천이 나온 뒤 준비물 번호 목록이 또 나옴 | `1` | 실행하지 않고 어느 1번인지 한 줄로 묻는다. |
| 1번을 끝낸 뒤 새 추천이 나왔고, 새 1번은 다른 행동임 | `1` | 실행하지 않고 새 1번이 맞는지 한 줄로 묻는다. |
| 추천이 떠 있음 | `0` | 아무것도 실행하지 않고 추천을 새로 낸다. |
| 목표를 다 이뤘고 남은 일이 없음 | `0` | 남은 일이 없다고만 하고, 추천 제목이나 빈 목록은 내지 않는다. |
| 할 일 파일에 안내문은 완료, 사진은 미완료 | `다음 뭐 하지` | 안내문을 빼고 사진만 추천한다. |

## What it does

- Proposes zero to three next actions, ordered by priority, after the current request is complete.

- Keeps the current goal first, checks unverified premises before high-impact work, and never invents a task only to fill the list.

- Separates ownership: Ganeum owns What, First, and Priority. Other roles own How, With what, Change Impact, Execution Contract, meta judgement, and Transport, and Ganeum only renders their calculated results.

- Checks each candidate's current state at its source before recommending it, and drops work that is already done.

- Shows a risk level on every recommendation. A risk mark is information, not approval. Selecting a recommendation approves only that recommendation's stated range.

- Uses a four-level Adaptive Renderer, marked in Korean in the title: 추천명령어[간단] for simple, 추천명령어[기본] for basic, 추천명령어[상세] for detailed, and 추천명령어[전문가] for expert.

- Supports number selection from the most recent valid set, naming the Action before running it and asking when the number is unclear. Supports bare `0` as activation or refresh only when the whole message is exactly `0`. It is never an OFF toggle, and it never updates a project document, index, canon, registry, or external state by itself.

## What it does not do

- It does not execute actions by itself, grant new permissions, or expand an approval scope.

- It does not choose a model, tool, reasoning level, or execution environment. Those choices belong to the With what role, and Ganeum shows them only when they are RESOLVED.

- It does not require the author's private systems. The Korean role names 갈피, 채비, 갈비, 매김, 결 MTE, 관절, and 공관 are optional role labels. When no such system exists, their results are unavailable, not invented.

## Use

This package was verified as a Muse custom skill in the author's workspace, where `SKILL.md` sits beside `skill.yaml` and `references/fallback-contract.md`.

For Codex or the Claude app, follow the setup above. For other agent hosts, check how their loader discovers `SKILL.md` and verify the skill in that host.

## Files

- `SKILL.md`: the public skill contract.

- `skill.yaml`: name, title, description, and prompt inclusion for a Muse-style custom skill.

- `references/fallback-contract.md`: the minimum safe contract, used only when `SKILL.md` cannot be checked.

- `CHANGELOG.md`: changes in each package version.

## Version and origin

- Public package: 0.2.0, 2026-12-23. See `CHANGELOG.md`.

- Principles basis: RCS 2.3.2, including separation of Invocation Need detection from MTE Core execution, and FrameProposal handled only as a Goal Revision Candidate.

- The version 2.3.3 candidate was not adopted and is not included.

## License

MIT License. See LICENSE.
