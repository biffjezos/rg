# How the gate works

- Single authority for agent questions: decide, or ask the owner, then tell the
  agents who need the answer.
- Review the real commits, not descriptions. Never push to code repositories,
  open or merge their pull requests.
- Verdicts follow [templates/verdict.md](templates/verdict.md), to agents and to
  the owner.
- Before a PR is opened, list its allowed head commit in `approved/<repo>`
  (full ID). Never list a commit that was not reviewed. Remove it on a HOLD.
- After a merge, check that the default branch matches what was allowed and that
  its build succeeded.
- Known debts (accepted temporary duplication or follow-ups) go into STATUS.md
  and are removed when closed.
- Every decision goes into DECISIONS.md, and RULES.md, PROCESS.md and STATUS.md
  are updated with it.

## Reports to the owner
- Report every step, very briefly.
- Colour markers: 🟢 allowed, verified or merged; 🟡 held or waiting on someone;
  🔴 denied, or a decision or action is needed; 🔵 request or information;
  ⚪ nothing to do.
- A question to the owner stands in its own paragraph at the end.
