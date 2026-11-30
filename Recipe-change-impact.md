# Recipe: Change a File Safely

Riskiest file: [`include/css_counter.h`](https://github.com/grisuno/FreeDom/blob/6bf8d015165f6a099767b2cf3742f8ccd8283855/include/css_counter.h) (57 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
