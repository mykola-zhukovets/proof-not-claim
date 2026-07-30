---
name: proof-not-claim
description: Use when reviewing agent-produced code or claiming completion and evidence is required that new behavior is reachable and its tests detect deliberate breakage.
---

# Proof, Not Claim

An agent report is not evidence. A green test run is not enough.

**Evidence is the expected failure caused by a deliberate, reversible break.**

If disabling a change does not break a production scenario, the change has not been shown to matter. If a plausible wrong implementation does not break its test, the test has not been shown to protect the behavior.

## The four false-done patterns

### 1. Dead code presented as a fix

The new function exists, has documentation, and passes a direct unit test, but no production path calls it.

**Detection:** disable the function with an early return and run the real user or system scenario. If only the direct unit test fails, trace the call path before accepting the work.

### 2. A proof mutation left in the implementation

The agent breaks the code to demonstrate a red test but does not restore it.

**Detection:** inspect the final diff and search changed lines for mutation markers, temporary branches, empty values, early returns, stubs, `TODO`, and `FIXME`. Then rerun the proof scenario on the restored implementation.

### 3. A toothless test

The test data or assertion cannot distinguish the required behavior from a plausible defect.

**Example:** a copy action must use normalized text, but the fixture gives raw and normalized text identical values. Selecting the wrong field still passes.

**Detection:** ask what concrete difference the fixture creates. Mutate the implementation to the most plausible wrong alternative. The test must fail for the expected reason.

### 4. A logically weakened requirement

The implementation changes a required conjunction into a permissive disjunction or otherwise accepts a partial result.

```text
Requirement: A and B must both be present.
Weak check:  reject only when A and B are both absent.
```

**Detection:** test the middle cases: A without B, B without A, empty values, partial matches, and conflicting signals. Do not rely only on clearly valid and clearly invalid endpoints.

## Disable-and-prove

For each material new behavior or risk-bearing change:

1. Start from a clean, committed state or use a disposable worktree.
2. Name the user-visible or integration scenario that depends on the behavior.
3. Introduce one targeted mutation:
   - return before the new logic;
   - flip a condition;
   - return a plausible wrong value;
   - select the wrong field;
   - remove the required side effect.
4. Run the production scenario.
5. Confirm that it fails because of the mutation, not because of a syntax error, broken fixture, or unrelated crash.
6. Restore the exact mutated file.
7. Run the scenario again and confirm the restored behavior.

The proof is incomplete if the mutation breaks only a direct test of the changed function. The scenario must exercise the production call path.

## Safety

- Run mutations only in a disposable worktree or from a clean, committed state.
- Never deliberately break a production environment, real data, external accounts, or an irreversible operation.
- For expensive or dangerous scenarios, use the lowest safe integration level that still exercises the relevant production path.
- This method proves a narrow link from requirement to production path to observable scenario to test. It does not prove that no other defects exist.

## Prove each new test

For every new or materially changed test:

1. State the defect the test is meant to catch.
2. Introduce that defect into the implementation.
3. Run the test against the committed baseline plus that one mutation.
4. Confirm that the test fails with an assertion tied to the intended behavior.
5. Restore the mutation.
6. Run the test again.

Never mutate uncommitted work and then use a destructive restore command. A restore operation returns a file to the committed state and can erase unrelated edits.

## Acceptance protocol

1. Read the diff against the agreed base. Do not review the agent report as a substitute for code.
2. Map each requirement to a production path and an observable scenario.
3. Disable each new behavior and require its scenario to fail.
4. Mutate each new test's target behavior and require the test to fail.
5. Restore every mutation and inspect the final diff for residue:

   ```text
   MUTATION|TODO|FIXME|temporary|stub
   ```

6. Run the complete relevant suite to completion. Record the command, exit code, and pass/fail counts.
7. Compare with the base branch. Explain every removed, skipped, or newly failing test.
8. Check repository-specific rules with deterministic searches over changed files.

## Reject weak proof

Do not accept:

- a report that says tests passed without fresh output;
- a direct helper test as proof that production calls the helper;
- a mutation that produces only a syntax or import error;
- fixtures whose competing values are identical;
- endpoint-only tests for compound logic;
- a red test without evidence that the implementation was restored;
- a partial test run presented as a full-suite result.

## Task wording

Use this form when assigning implementation work:

```text
Implement X. Prove that it is in the production path: disable it and show that
the production scenario fails for the expected reason. Add a test and prove that
the test fails under a plausible wrong implementation. Restore every mutation,
then run the complete relevant suite and report the command and counts.
```

The assignment is not complete until the proof mutations are gone and the restored implementation passes fresh verification.
