# Recipe: Change a File Safely

Riskiest file: [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/json_lite.h) (94 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
