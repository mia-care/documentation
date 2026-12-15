---
id: manual_test_management
title: Manual Test Management
sidebar_label: Manual Test Management
---

# Manual Test Management

Not every check can be automated. **Manual Test Management** lets you write a manual test, get it approved, assign it to testers and keep the evidence of every run, all inside the **Verification** area and traceable to your requirements and risks. It works at every test level: unit, integration and system.

## Writing a manual test

1. Open **Verification**, choose the test level and click **Create Test**.
2. In the **Identity** step, name the test and choose **Manual** as the execution mode.
3. In the **Details** step, fill in the **Manual test setup** section: the preconditions, the environment, the test data, the test tools, the hardware and software configuration, and the pass criteria. All of these are optional.
4. Choose the **Interface** or interfaces the test runs on, for example a web application or a command line. The list is fed by the interfaces already used in the project. Type a new label to add it to the list. A test can use up to 50 interfaces by default, and each interface name can have up to 64 characters. Your administrator can change the limit for your installation. If a save goes over it, the Interface field says "You can select at most N interfaces". When a test has many interfaces, the picker and the **Test procedure** card show the first ones and collapse the rest into a **+N** chip, which opens the full list.
5. In the **Config** step, add the ordered **steps**. Each step has one **action** and one **expected result**. A test can have up to 100 steps.
6. Add test data as links (up to 20) or attachments (up to 10 files of 10 MB each), then save.

Creating a test requires the QA role or higher.

The test case page of a manual test shows a **Test procedure** card with the preconditions, the environment, the conditions and the steps. Edit them in place and save them in one go. A **Traceability** card lists the linked requirements, risks and software items, and lets you link more.

:::note Editing an approved test
Saving a change to an approved manual test creates a new revision and revokes its approval. P4SaMD warns you first and asks for a short summary of the change. The test must be approved again before new executions can be created.
:::

## Test lifecycle

A manual test moves through its own lifecycle. The status badge in the test list, and the status button on the test case page, open the available actions.

| Status | Meaning | Next actions |
|---|---|---|
| **Draft** | Being written. | Submit for approval, delete |
| **In Review** | Waiting for the named approver. | Approve, reject |
| **Approved** | Ready to be executed. | Create an execution, record a past execution, deprecate |
| **Deprecated** | Retired. Read-only. | None |

- **Submit for approval**: the test needs at least one step. Name the approver, who must be an Admin or QA member. Self-approval is allowed.
- **Approve or Reject**: the named approver decides. A rejection needs a reason and returns the test to **Draft**. The approval record is shown on the test case page.
- **Deprecate**: needs a rationale and an impact analysis, and shows how many manual executions the test has. A deprecated test shows a banner with both and cannot be edited.
- **Delete**: only a **Draft** test can be deleted. Retire any other test by deprecating it.

In the test list, tick the checkboxes of manual tests to run a lifecycle action, or **Create an execution**, on several of them at once. Automated tests cannot be selected, because only manual tests have this lifecycle.

## Creating executions

1. Select an **Approved** manual test from its page, its row in the list or the bulk bar, and click **Create an execution**. On the test case page this action is in the **Start execution** menu. The menu is hidden when the test has no approved revision.
2. Choose the **executor** for each interface. Executors must have write access to Verification.
3. Optionally set a **due date**. The due date is a planning aid: no reminder is sent.
4. Confirm. P4SaMD creates one execution for each interface.

Each execution is bound to the test revision that was approved when it was created, so a later edit never changes what the tester was asked to run. The **Manual executions** view in Verification lists the executions of the selected version and test level, and the **Executors** column and filter show who is responsible.

## Recording a past execution

Sometimes a manual test was carried out earlier, outside P4SaMD. A project Admin can record it so that the result is kept with the rest of your evidence.

1. Open the test case page and choose **Record past execution** in the **Start execution** menu, or click **Record past execution** in the **Manual executions** toolbar. The test must have an approved revision.
2. Choose who performed the test: a current project member, someone who has since left the project, or someone else. For someone else, enter the name, role and organisation. This does not create an account.
3. Choose the overall result, **Pass** or **Fail**. These two are the only required fields.
4. Optionally enter the date of performance (any day up to today, never a future day), the reason for the late entry, the evidence files, the result of each step, and the declaration.
5. Click **Complete**. A record you leave open can be continued later with **Continue recording**.

A record entered afterwards:

- carries a **Recorded afterwards** badge in the executions list, in the execution header and in the **Executions** card;
- shows **Performed by**, **Performed on**, **Entered by** and **Completed by** separately, and reads **Date of performance not recorded** when no date was given, rather than showing the entry date;
- has no due date and no executor, and cannot be rerun.

In the **Manual executions** view, the **Origin** filter shows executions **Performed in the system**, **Recorded afterwards**, or both. Admin and QA members also see a line such as "N of M completed results were recorded afterwards" above the table. It is for information only: it has no threshold and raises no warning.

You can also ask the in-product assistant to record a past execution. The same rules and checks apply.

## Executing a test

Open an execution to see its key, test, interface, executor, status and the revision it is bound to.

1. Fill in the **Conditions used** card: the environment, test data, test tools and hardware and software configuration actually used.
2. Set the result of each step to **Pass**, **Fail**, **Blocked** or **Not executed**. Do it one step at a time, in bulk, with **Pass all remaining steps**, or with the keys **P**, **F**, **B** and **N**. Only the executor can record results.
3. Attach **evidence** files and describe any **anomalies** you observed.
4. Click **Complete execution**. The result is derived from the steps: any **Fail** makes the execution **Fail**, otherwise any step that is not executed makes it **Not executed**, otherwise it is **Pass**. Completion notes are required whenever the result is not **Pass**.
5. Use **Complete and start next** to go straight to your next execution.

A completed execution is read-only for everyone.

## Reruns and history

- **Rerun**: from a completed execution, or from the execution history, click **Rerun**. P4SaMD creates a new execution of the same test, interface and executor, bound to the revision that is approved now.
- **Execution history**: the **Executions** card on the test case page lists every execution, either for the test's own version or for all versions. Open a row to see its details.
- **Download history**: the download icon button exports one row per manual execution, with result, executor, dates, step counts, notes, anomalies and conditions.
- The test list shows the number of manual runs and the latest result of each test. Completed manual executions, performed in the system or recorded afterwards, count as results in the test list, its filters and statistics, the exports, requirement coverage and the generated documents (test report, Traceability Matrix, release note and detailed design). A result recorded afterwards is printed with a **Retrospective record** marking, the performer and the date of performance. A manual test with no completed result is listed as **Not Run** and is never used as evidence.

## Known limitations

- Only the executor can record step results and complete an execution.
- A completed execution cannot be edited. Rerun it instead.
- Only a project Admin can record a past execution, and only for a test with an approved revision.
