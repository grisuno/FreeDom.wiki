# Recipe: Reduce File Complexity

Target hotspot: [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_window.h)
(complexity 0.1, centrality 1.0)

1. Read dependents: `grep -n 'gui/bui_window.h' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
