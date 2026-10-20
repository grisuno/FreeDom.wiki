# Recipe: Change a File Safely

Riskiest file: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h) (55 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
