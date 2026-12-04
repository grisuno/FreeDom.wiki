# Recipe: Change a File Safely

Riskiest file: [`include/css_counter.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/css_counter.h) (56 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
