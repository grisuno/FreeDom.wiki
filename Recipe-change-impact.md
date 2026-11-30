# Recipe: Change a File Safely

Riskiest file: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/css_color.h) (51 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
