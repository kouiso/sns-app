# Third-party licenses

This repository vendors third-party Claude Code skills. This file records where each one comes from and under which license.
The skills are copied unmodified with `npx skills add --copy`. The upstream commit and the content hash of each one are pinned in `skills-lock.json`.
They are development tools for maintainers. Nothing here is part of the teaching material.

Two earlier vendored packs under `.claude/skills/material-writing/` (hana652/tech-writing-pack, CC BY 4.0, and Xamfonos/technical-writing-best-practices, MIT) are recorded in `.claude/skills/material-writing/references/ATTRIBUTION.md`.

| Skill | Copied path | Upstream (commit) | License | Notice |
|-------|-------------|-------------------|---------|--------|
| meiseki | `.claude/skills/meiseki/` | https://github.com/bamboo-nova/meiseki (`6ecbea4`) | MIT | Upstream does not ship a LICENSE inside the skill folder; full text below |
| no-ai-slop-ja | `.claude/skills/no-ai-slop-ja/` | https://github.com/53able/no-ai-slop-ja (`1773df9`) | MIT | Upstream does not ship a LICENSE inside the skill folder; full text below |
| yomiyasu | `.claude/skills/yomiyasu/` | https://github.com/nanaism/yomiyasu (`3979c75`) | MIT, plus Unicode License v3 for bundled Unicode data | `.claude/skills/yomiyasu/LICENSE`, `.claude/skills/yomiyasu/UNICODE-LICENSE.txt` |
| frontend-design | `.claude/skills/frontend-design/` | https://github.com/anthropics/skills (`e4bb5d9`) | Apache-2.0 | `.claude/skills/frontend-design/LICENSE.txt` |
| pdf | `.claude/skills/pdf/` | https://github.com/anthropics/skills (`e4bb5d9`) | Apache-2.0 | `.claude/skills/pdf/LICENSE.txt` |

When you add or update a skill with `npx skills`, update this table (commit and license). Keep the upstream license text here for any skill whose folder does not ship one.

## meiseki license

```text
MIT License

Copyright (c) 2026 bamboo-nova

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## no-ai-slop-ja license

```text
MIT License

Copyright (c) 2026 Peter Yang
Copyright (c) 2026 53able contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
