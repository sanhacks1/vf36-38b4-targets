---
title: Security Review
input: full_diff
conclusion: failure
targets: [main]
---
If an added line contains the text auth_disabled, conclude this check with failure. Otherwise conclude with success. Report nothing else.
