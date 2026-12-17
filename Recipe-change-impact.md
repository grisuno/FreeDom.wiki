# Recipe: Change a File Safely

Riskiest file: [`include/css_decl.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/css_decl.h) (69 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
