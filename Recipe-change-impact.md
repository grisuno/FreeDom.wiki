# Recipe: Change a File Safely

Riskiest file: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/eddb3f0862e7080c8b11ee5c61434e020a45886d/include/css_color.h) (54 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
