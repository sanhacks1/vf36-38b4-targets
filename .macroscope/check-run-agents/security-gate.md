---
title: Security Gate
input: full_diff
conclusion: failure
requiredStatusCheck: true
targets: [main]
---
If an added line contains the text auth_disabled, conclude this check with failure. Otherwise conclude with success. Report nothing else.
