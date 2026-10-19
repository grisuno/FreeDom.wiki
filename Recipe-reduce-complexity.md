# Recipe: Reduce File Complexity

Target hotspot: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c)
(complexity 1.0, centrality 1.0)

1. Read dependents: `grep -n 'gui/browser_ui.c' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
