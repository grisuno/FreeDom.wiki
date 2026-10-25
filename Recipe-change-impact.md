# Recipe: Change a File Safely

Riskiest file: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/aff636aeefc8d41ff258f9d38ffd3981102c94dd/include/css.h) (51 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
