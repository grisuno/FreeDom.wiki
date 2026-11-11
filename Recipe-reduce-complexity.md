# Recipe: Reduce File Complexity

Target hotspot: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/cf98fc087f62c551cdc2b82a7e2437a8095d04af/gui/browser_ui.c)
(complexity 1.0, centrality 1.0)

1. Read dependents: `grep -n 'gui/browser_ui.c' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
