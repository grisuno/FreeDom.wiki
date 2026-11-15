# Recipe: Fix a Dependency Cycle

Target cycle: [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/js_dom.h)

1. Read the imports between these files: `grep -n '^import\|^from\|#include' include/js_dom.h`, `grep -n '^import\|^from\|#include' include/js_location.h`
2. Move the shared symbols into a new leaf module both sides import
3. Verify: `readmenator . && grep -c 'Dependency Cycles' readmenator-agent/GOTCHAS.md`
