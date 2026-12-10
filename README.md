# dstack

Claude Code의 플러그인 마켓플레이스다. 플러그인 **dstack**이 있다. dstack은 문서를 먼저 쓰는 개발 워크플로다.

## English

This repository is a Claude Code plugin marketplace. It has 1 plugin.

| Plugin | What it does | Language |
|---|---|---|
| `dstack` | A development workflow: write the documents first (spec, domain, ADR, plan), write the tests first, and write a journal entry for each step. | Korean |

Install. Run these commands in a Claude Code session, one at a time:

```text
/plugin marketplace add ohdowon064/dstack
```

```text
/plugin install dstack@dstack
```

The rest of this page is in Korean.

License: MIT.

## 플러그인

| 플러그인 | 하는 일 | 부르는 방법 | 문서 |
|---|---|---|---|
| `dstack` | 문서를 먼저 쓰고(브레인스토밍 → spec → domain → ADR → plan), 테스트를 먼저 쓰고, 스텝마다 일지를 쓴다. 한 번에 한 스텝만 한다. | `/dstack:d-mode <목표>` | [README](plugins/dstack/README.md), [가이드](plugins/dstack/GUIDE.md) |
| `explain-diff` | diff, 커밋, 가지, PR을 HTML 학습 문서 하나로 바꾼다: 배경, 핵심의 생각, 논리의 순서의 diff, 확인의 퀴즈. dstack에 들어 있다. | `/dstack:explain-diff` | [SKILL](plugins/dstack/skills/explain-diff/SKILL.md) |

dstack에는 `explain-diff` 스킬이 들어 있다. 이 스킬은 diff를 HTML 학습 문서 하나로 바꾼다. 리뷰의 단계가 이 스킬로 설명 문서를 만든다. 따로 부를 때는 `/dstack:explain-diff`를 쓴다.

## 설치

Claude Code의 세션에서 아래의 명령을 하나씩 돌린다. 한 번에 한 줄을 붙인다. 첫 명령은 마켓플레이스를 등록한다. 둘째 명령은 플러그인을 설치한다.

```text
/plugin marketplace add ohdowon064/dstack
```

```text
/plugin install dstack@dstack
```

셸에서는 같은 명령을 `claude plugin`으로 돌린다 (`claude plugin marketplace add ohdowon064/dstack`).

설치의 이름의 `@`의 뒤는 마켓플레이스의 이름이다. 저장소의 이름과 글자는 같지만 다른 것이다.

## 업데이트

플러그인에는 버전이 있다 (`plugins/dstack/.claude-plugin/plugin.json`의 `version`). 버전이 오르면 업데이트가 온다. 버전이 같으면 설치한 사본이 그대로다.

셸에서 마켓플레이스를 새로 받고 플러그인을 업데이트한다. 업데이트의 뒤에 Claude Code를 다시 시작한다.

```text
claude plugin marketplace update dstack
claude plugin update dstack@dstack
```

## 로컬의 변경을 바로 적용하기

플러그인의 파일을 고치면서 쓰려면 저장소를 받고, 설치하지 않고 플러그인의 폴더를 바로 올린다. Claude Code가 그 폴더를 그 자리에서 읽는다. 고친 것이 다음 세션에 적용된다.

```text
git clone https://github.com/ohdowon064/dstack.git
cd dstack
claude --plugin-dir ./plugins/dstack
```

설치한 사본(Claude Code의 설정 폴더의 `plugins/cache/`의 아래)을 고치지 않는다. 다음 업데이트가 그 수정을 지운다.

## 저장소의 구조

```text
.claude-plugin/marketplace.json   마켓플레이스의 이름과 플러그인의 목록
plugins/
  dstack/                         플러그인. 설치는 이 폴더만 복사한다
```

## 출처

dstack은 Toby Lee의 [tstack](https://github.com/tobyilee/tstack)을 내 작업 방식에 맞춰 고친 포크다. tstack의 구조는 Lauren Tan의 pstack의 원리를 따른다. 두 프로젝트에 감사한다.

## 라이선스

MIT. [LICENSE](LICENSE)를 본다.
