# Recipe: Reduce File Complexity

Target hotspot: [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/gui/bui_window.h)
(complexity 0.2, centrality 1.0)

1. Read dependents: `grep -n 'gui/bui_window.h' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
