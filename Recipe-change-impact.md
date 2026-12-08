# Recipe: Change a File Safely

Riskiest file: [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/html_parse.h) (55 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
