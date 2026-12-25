# Gate verdict (used for every ALLOW, HOLD and DENY)

VERDICT (ALLOW | HOLD | DENY) · repository · head sha
- Duplication: ok | problem | not applicable: one line
- De-coupling: ok | problem | not applicable: one line
- Security: ok | problem | not applicable: one line
- Next: what to do, by whom. On ALLOW: open the PR and switch on auto-merge
  without asking the owner (RULES.md, standing permission). Never merge by hand.

All three checks appear every time, also when not applicable.
