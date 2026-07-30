# Agents say done while the work is not done. Make them prove it by breaking it.

`proof-not-claim` is a review method for accepting work from coding agents. A report, a green test run, and a plausible diff are not enough. The reviewer introduces a small, reversible break and requires the relevant production scenario to fail for the expected reason.

`verification-before-completion` requires fresh evidence that the restored implementation passes. `proof-not-claim` adds counterfactual evidence: introduce a plausible defect and require the production scenario or test to detect it.

> Normal verification: run the test and see green.  
> Proof-not-claim: introduce the expected defect and require the test to turn red.

## Why

Agent-produced work can look complete while adding no reliable behavior.

### 1. Dead code presented as a fix

A helper is implemented, documented, and unit-tested directly, but the application never calls it.

**Example:** a compatibility check has a passing unit test, while the production startup path bypasses the check.

### 2. A mutation left in production code

The agent deliberately breaks the implementation to prove a test, then forgets to restore the original code.

**Example:** an early `return` or an empty UI label remains in the final diff.

### 3. A toothless test

The test runs and passes, but its fixture cannot distinguish correct behavior from a plausible bug.

**Example:** a copy action should use normalized text, but the fixture gives raw and normalized text the same value.

### 4. A logically weakened requirement

The implementation quietly accepts less than the requirement demands.

**Example:** both signals are required, but `if (!hasA && !hasB) reject()` accepts either one. Tests cover only the all-good and all-bad cases, so the weakened middle cases survive.

## The review method

Use disable-and-prove:

1. Start from a clean, committed state or a disposable worktree.
2. Identify the user-visible or integration scenario that depends on the new behavior.
3. Disable one new behavior with a targeted mutation, such as an early return, a flipped condition, or a wrong value.
4. Run the production scenario, not only a direct unit test of the changed function.
5. Require a failure that points to the disabled behavior. A syntax error or unrelated crash proves nothing.
6. Restore the mutation.
7. Run the scenario again, then run the complete relevant test suite.

If disabling the feature breaks only its direct test, the code may sit beside the production path rather than inside it. If a plausible wrong implementation keeps the new test green, the test has no teeth.

## Safety

- Run mutations only in a disposable worktree or from a clean, committed state.
- Never deliberately break a production environment, real data, external accounts, or an irreversible operation.
- For expensive or dangerous scenarios, use the lowest safe integration level that still exercises the relevant production path.
- This method proves a narrow link from requirement to production path to observable scenario to test. It does not prove that no other defects exist.

## Quickstart

Copy `SKILL.md` into your client's skills directory according to the [agentskills.io](https://agentskills.io/) standard.

For example, Claude Code can load it from `~/.claude/skills/`:

```sh
mkdir -p ~/.claude/skills/proof-not-claim
cp SKILL.md ~/.claude/skills/proof-not-claim/SKILL.md
```

Restart the agent session if the client discovers skills only at startup. If your client supports a skill marketplace, install the published package from there when it becomes available.

Use it when reviewing agent-produced changes or before accepting a completion claim:

```text
Review this change with proof-not-claim. For every material new behavior or
risk-bearing change, disable it and show that a production scenario fails. For
every new test, introduce a plausible wrong implementation and show that the
test fails. Restore all mutations.
```

## Related work

[verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) from Obra Superpowers establishes the broader rule: run fresh verification and read its output before making a completion claim. `proof-not-claim` shares that philosophy but adds a narrower acceptance mechanic: deliberately disable or corrupt the new behavior, then require the working scenario and its tests to detect the change.

Trail of Bits described [mutation testing for the agentic era](https://blog.trailofbits.com/2026/04/01/mutation-testing-for-the-agentic-era/) in 2026 and released tools optimized for agentic mutation-testing campaigns. That work addresses systematic mutation generation, campaign performance, and result triage. This skill is a small review protocol for targeted, human-readable proof at the boundary where agent work is accepted.

## Коротко українською

Звіт агента і зелений прогін самі по собі не доводять, що нова поведінка працює. Треба навмисно вимкнути або спотворити зміну й показати, що реальний робочий сценарій падає з очікуваної причини. Так само тест має почервоніти на правдоподібно неправильній реалізації. Після перевірки мутацію обов'язково повертають, а повний набір тестів запускають ще раз.
