# Recipe: Reduce File Complexity

Target hotspot: [`src/shims/svg_dom.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/svg_dom.js)
(complexity 0.1, centrality 1.0)

1. Read dependents: `grep -n 'src/shims/svg_dom.js' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
