# Recipe: Change a File Safely

Riskiest file: [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/5b510aa9275c45665d9d23a00f8b212dad4454b8/include/page_view.h) (76 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
