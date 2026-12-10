# Second audit list, checked against v1.24.4

Fixed
- Side menu covered the bottom of the header (the language bar row). The menu now follows the real header height.
- Two Loan readiness screens: the Smart Tools shortcut now opens the main Loan readiness tab.

Checked, no change needed
- Duplicate const / strict mode: the file loads with no script errors in Chrome; the checks run with zero page errors.
- health and health2: different screens (business score vs a books check), kept.
- Debtor ageing "newest first": the loop starts from the newest bill because receipts are taken against the oldest bills first, so what is left unpaid is the newest. That matches the note in Reports. Bills settled in Bill-wise settlement are reduced first.
- Cash flow duties line: shown as one net line, labelled "(net)"; the total is correct.
- Loan plan rounding: the balance is carried forward month by month and the last month is capped to the balance, so rounding does not accumulate.
- Negative stock: already reported in the checks and the dashboard.
- Truncated apCard: not present in this build.

Not tested: real phones.
