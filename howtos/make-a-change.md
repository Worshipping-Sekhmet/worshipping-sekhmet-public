# How to Make a Change

**Covers:** branch → change → commit → pull request → review → merge → branch
deleted.
**Does not cover:** who decides (GOVERNANCE.md); how to write
(EDITORIAL_STANDARDS.md); the change cascade (the change-cascade issue).

---

## 1. Start from `main`

`main` is the stable line — the state every reader receives. Never push to it
directly; every change arrives through a pull request.

Start from the current `main`. If your copy is behind, bring it up to date
first.

## 2. Create a working branch

One branch, one purpose. Name it for what it does:

- `docs/` — documentation and content
- `fix/` — a correction
- `feat/` — a new structure or tool

Keep it short-lived: the branch ends when the pull request merges. There is
no hierarchy of long-lived branches.

The branch may live in the repository itself (when your role holds write
access) or in a fork. Both paths lead to the same place — a pull request
against `main`. The fork is a workaround when write access is not given; the
direct branch is the design.

## 3. Make the change

Edit the document. Where the change fixes a finding, keep the finding number
in mind — it goes into the commit message.

## 4. Commit

The commit message carries three things: what changed, which finding, where
the context is.

```
Fix third-party capacity pointers to A.7.2 (F2)

Consistency review, Appendix A. A.3.6, A.4.5, A.4.6 pointed to A.6;
the third-party capacity mapping is consolidated in A.7.2 (GOVERN 6.x).

Refs #<issue-number>
```

First line: the change and the finding code — it is what appears in the commit
list. Second: the context. `Refs` links to the issue.

In the web interface, the first line is the *Commit message* field; everything
below is the *Extended description*.

## 5. Open a pull request

Compare your branch against `main` — the base is `main`, the head is your
branch. In the description, state the change record: what changed, which
dependents were reviewed, which remain open. Link the issue with `Refs #N`
(or `Fixes #N` to close it on merge).

## 6. Review

CODEOWNERS routes the review to the responsible roles. Where several teams
are listed for a path, all must approve. The review is the operational form
of accountability: the accountable role sees the change before it lands.

If reviewers disagree, the escalation path is in `GOVERNANCE.md` §10 — not in
the pull request thread.

## 7. Merge

When the pull request is approved and the checks pass, merge. For a round of
several small commits, **Squash and merge** is the clean choice: one commit on
`main`, with the pull request title and description as the message; the
individual commits stay readable in the pull request.

## 8. Delete the branch

After the merge: delete the branch. It has done its work; a branch left
standing is a second, dead line beside `main`. Deleting it keeps the line
clean — the commit on `main` remains, the pull request remains, the work
remains.

---

## What is guaranteed — and what is not

**Guaranteed:** the change arrived through a review; the commit on `main` names
the change and its context; the history is traceable.

**Not guaranteed:** that the change is correct in substance. The review is a
gate, not a proof. The pull request shows who approved — it does not show that
the document is consistent with every dependent. That is what the change
cascade is for; it is not yet automated.
