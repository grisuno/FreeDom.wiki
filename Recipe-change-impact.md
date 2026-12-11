# Recipe: Change a File Safely

Riskiest file: [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/freebug.h) (70 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
