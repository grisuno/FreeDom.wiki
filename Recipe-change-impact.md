# Recipe: Change a File Safely

Riskiest file: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/5d498d9a3176801e2dc038903f8aed6ecfdd99d4/include/css.h) (53 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
