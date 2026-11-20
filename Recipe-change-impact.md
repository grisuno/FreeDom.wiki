# Recipe: Change a File Safely

Riskiest file: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css.h) (54 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
