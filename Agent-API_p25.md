# API (page 25 of 28)
Previous: [API_p24.md](Agent-API_p24)

## src/shims/top_layer.js
- `mark` (function) [`src/shims/top_layer.js:9`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L9)
- `toggled` (function) [`src/shims/top_layer.js:12`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L12)
- `queueToggle` (function) [`src/shims/top_layer.js:13`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L13)
- `check` (function) [`src/shims/top_layer.js:14`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L14)
- `owner` (function) [`src/shims/top_layer.js:22`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L22) -- const MARK = 'data-fzt', state = new WeakMap(), autos = [], modals = [], watchers = []; const mark = (e, v) => { if...
- `show` (function) [`src/shims/top_layer.js:27`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L27)
- `hide` (function) [`src/shims/top_layer.js:37`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L37)
- `popover` (method) [`src/shims/top_layer.js:48`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L48)
- `popover` (method) [`src/shims/top_layer.js:49`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L49)
- `showPopover` (method) [`src/shims/top_layer.js:50`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L50)
- `hidePopover` (method) [`src/shims/top_layer.js:51`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L51)
- `togglePopover` (method) [`src/shims/top_layer.js:52`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L52)
- `closeDialog` (function) [`src/shims/top_layer.js:57`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L57)
- `openDialog` (function) [`src/shims/top_layer.js:66`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L66)
- `requestClose` (function) [`src/shims/top_layer.js:75`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L75)
- `returnValue` (method) [`src/shims/top_layer.js:77`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L77)
- `closedBy` (method) [`src/shims/top_layer.js:78`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L78)
- `closedBy` (method) [`src/shims/top_layer.js:79`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L79)
- `show` (method) [`src/shims/top_layer.js:80`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L80)
- `close` (method) [`src/shims/top_layer.js:81`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L81)
- `byId` (function) [`src/shims/top_layer.js:85`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L85) -- before.set(e, d.activeElement); if (modal) { mark(e, 'm'); modals.push(e); } e.setAttribute('open', '')...
- `target` (function) [`src/shims/top_layer.js:87`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L87)
- `setTarget` (function) [`src/shims/top_layer.js:88`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L88)
- `popoverTargetElement` (method) [`src/shims/top_layer.js:90`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L90)
- `popoverTargetAction` (method) [`src/shims/top_layer.js:91`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L91)
- `popoverTargetAction` (method) [`src/shims/top_layer.js:92`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L92)
- `commandForElement` (method) [`src/shims/top_layer.js:96`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L96)
- `command` (method) [`src/shims/top_layer.js:97`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L97)
- `command` (function) [`src/shims/top_layer.js:99`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L99)
- `CloseWatcher.constructor` (method) [`src/shims/top_layer.js:133`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L133) -- on = true;
- `CloseWatcher.requestClose` (method) [`src/shims/top_layer.js:134`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L134)
- `CloseWatcher.close` (method) [`src/shims/top_layer.js:135`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L135)
- `CloseWatcher.destroy` (method) [`src/shims/top_layer.js:136`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/top_layer.js#L136)

## src/shims/tracks.js
- `time` (function) [`src/shims/tracks.js:9`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L9) -- Timed text (HTML 4.8.11.11, WebVTT), media metadata, and the collections and event interfaces that hold * the pieces...
- `TextTrackCue.constructor` (method) [`src/shims/tracks.js:11`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L11)
- `TextTrackCue.track` (method) [`src/shims/tracks.js:12`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L12)
- `TextTrackCue.startTime` (method) [`src/shims/tracks.js:13`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L13)
- `TextTrackCue.endTime` (method) [`src/shims/tracks.js:14`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L14)
- `TextTrackCue.pauseOnExit` (method) [`src/shims/tracks.js:15`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L15)
- `VTTCue.constructor` (method) [`src/shims/tracks.js:19`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L19)
- `VTTCue.getCueAsHTML` (method) [`src/shims/tracks.js:23`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L23)
- `listClass` (function) [`src/shims/tracks.js:33`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L33) -- constructor(start, end, text) { if (arguments.length < 3) throw new TypeError(`VTTCue constructor: At least 3...
- `list` (function) [`src/shims/tracks.js:37`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L37)
- `TextTrack.constructor` (method) [`src/shims/tracks.js:56`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L56)
- `TextTrack.kind` (method) [`src/shims/tracks.js:57`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L57)
- `TextTrack.language` (method) [`src/shims/tracks.js:58`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L58)
- `TextTrack.mode` (method) [`src/shims/tracks.js:59`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L59)
- `TextTrack.mode` (method) [`src/shims/tracks.js:60`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L60)
- `TextTrack.cues` (method) [`src/shims/tracks.js:61`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L61)
- `TextTrack.activeCues` (method) [`src/shims/tracks.js:62`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L62)
- `TextTrack.addCue` (method) [`src/shims/tracks.js:63`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L63)
- `TextTrack.removeCue` (method) [`src/shims/tracks.js:64`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L64)
- `watch` (function) [`src/shims/tracks.js:69`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L69) -- class TextTrack extends g.EventTarget { constructor(k, s) { K.guard(k); super(); V.set(this, Object.assign({ mode...
- `TextTrack.textTracks` (method) [`src/shims/tracks.js:82`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L82)
- `TextTrack.addTextTrack` (method) [`src/shims/tracks.js:83`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L83)
- `parse` (function) [`src/shims/tracks.js:93`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L93)
- `load` (function) [`src/shims/tracks.js:104`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L104)
- `TextTrack.track` (method) [`src/shims/tracks.js:111`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L111)
- `TextTrack.kind` (method) [`src/shims/tracks.js:112`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L112)
- `TextTrack.src` (method) [`src/shims/tracks.js:113`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L113)
- `TextTrack.default` (method) [`src/shims/tracks.js:114`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L114)
- `MediaMetadata.constructor` (method) [`src/shims/tracks.js:121`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L121)
- `MediaMetadata.artwork` (method) [`src/shims/tracks.js:122`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L122)
- `MediaMetadata.artwork` (method) [`src/shims/tracks.js:123`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L123)
- `AnimationPlaybackEvent.constructor` (method) [`src/shims/tracks.js:130`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L130)
- `AnimationPlaybackEvent.currentTime` (method) [`src/shims/tracks.js:131`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L131)
- `AnimationPlaybackEvent.value` (method) [`src/shims/tracks.js:148`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L148)
- `AnimationPlaybackEvent.value` (method) [`src/shims/tracks.js:149`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L149)
- `named` (function) [`src/shims/tracks.js:153`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/tracks.js#L153)

## src/shims/url_pattern.js
- `compile` (function) [`src/shims/url_pattern.js:6`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L6)
- `mod` (function) [`src/shims/url_pattern.js:31`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L31)
- `split` (function) [`src/shims/url_pattern.js:36`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L36) -- else if (c === '*') { body = '.*'; i++; } if (name === null) name = String(n++); if (names.includes(name)) throw...
- `URLPattern.constructor` (method) [`src/shims/url_pattern.js:46`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L46)
- `URLPattern.#match` (method) [`src/shims/url_pattern.js:53`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L53)
- `URLPattern.test` (method) [`src/shims/url_pattern.js:58`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L58)
- `URLPattern.hasRegExpGroups` (method) [`src/shims/url_pattern.js:59`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/url_pattern.js#L59)

## src/shims/waapi.js
- `now` (function) [`src/shims/waapi.js:8`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L8)
- `bezier` (function) [`src/shims/waapi.js:11`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L11) -- Web Animations 1 (spec/js_web.md 2): a running animation writes the interpolated value over the * inline style once...
- `f` (function) [`src/shims/waapi.js:12`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L12)
- `steps` (function) [`src/shims/waapi.js:21`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L21)
- `linearFn` (function) [`src/shims/waapi.js:26`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L26)
- `easing` (function) [`src/shims/waapi.js:36`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L36)
- `rgba` (function) [`src/shims/waapi.js:54`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L54)
- `split` (function) [`src/shims/waapi.js:73`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L73)
- `blend` (function) [`src/shims/waapi.js:86`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L86)
- `add` (function) [`src/shims/waapi.js:112`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L112)
- `frames` (function) [`src/shims/waapi.js:122`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L122)
- `timing` (function) [`src/shims/waapi.js:152`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L152)
- `computed` (function) [`src/shims/waapi.js:169`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L169)
- `overall` (function) [`src/shims/waapi.js:178`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L178)
- `AnimationEffect.constructor` (method) [`src/shims/waapi.js:188`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L188)
- `AnimationEffect.getTiming` (method) [`src/shims/waapi.js:189`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L189)
- `AnimationEffect.getComputedTiming` (method) [`src/shims/waapi.js:190`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L190)
- `AnimationEffect.updateTiming` (method) [`src/shims/waapi.js:195`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L195)
- `KeyframeEffect.constructor` (method) [`src/shims/waapi.js:198`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L198)
- `KeyframeEffect.target` (method) [`src/shims/waapi.js:204`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L204)
- `KeyframeEffect.target` (method) [`src/shims/waapi.js:205`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L205)
- `KeyframeEffect.pseudoElement` (method) [`src/shims/waapi.js:206`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L206)
- `KeyframeEffect.pseudoElement` (method) [`src/shims/waapi.js:207`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L207)
- `KeyframeEffect.composite` (method) [`src/shims/waapi.js:208`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L208)
- `KeyframeEffect.composite` (method) [`src/shims/waapi.js:209`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L209)
- `KeyframeEffect.iterationComposite` (method) [`src/shims/waapi.js:210`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L210)
- `KeyframeEffect.iterationComposite` (method) [`src/shims/waapi.js:211`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L211)
- `KeyframeEffect.getKeyframes` (method) [`src/shims/waapi.js:212`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L212)
- `KeyframeEffect.setKeyframes` (method) [`src/shims/waapi.js:213`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L213)
- `own` (function) [`src/shims/waapi.js:218`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L218) -- get target() { return P(this).target; } set target(v) { const s = P(this); if (s.animation) release(s.animation)...
- `sample` (function) [`src/shims/waapi.js:219`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L219)
- `base` (function) [`src/shims/waapi.js:225`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L225)
- `paint` (function) [`src/shims/waapi.js:236`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L236)
- `release` (function) [`src/shims/waapi.js:249`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L249)
- `attach` (function) [`src/shims/waapi.js:253`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L253)
- `frame` (function) [`src/shims/waapi.js:262`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L262)
- `tick` (function) [`src/shims/waapi.js:269`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L269)
- `wake` (function) [`src/shims/waapi.js:270`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L270)
- `promise` (function) [`src/shims/waapi.js:275`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L275)
- `fire` (function) [`src/shims/waapi.js:276`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L276)
- `replaced` (function) [`src/shims/waapi.js:277`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L277)
- `settle` (function) [`src/shims/waapi.js:285`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L285)
- `Animation.constructor` (method) [`src/shims/waapi.js:294`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L294)
- `Animation.id` (method) [`src/shims/waapi.js:301`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L301)
- `Animation.effect` (method) [`src/shims/waapi.js:302`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L302)
- `Animation.effect` (method) [`src/shims/waapi.js:303`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L303)
- `Animation.timeline` (method) [`src/shims/waapi.js:304`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L304)
- `Animation.startTime` (method) [`src/shims/waapi.js:305`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L305)
- `Animation.startTime` (method) [`src/shims/waapi.js:306`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L306)
- `t` (function) [`src/shims/waapi.js:307`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L307)
- `Animation.currentTime` (method) [`src/shims/waapi.js:307`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L307)
- `Animation.currentTime` (method) [`src/shims/waapi.js:308`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L308)
- `Animation.playbackRate` (method) [`src/shims/waapi.js:315`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L315)
- `Animation.playbackRate` (method) [`src/shims/waapi.js:316`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L316)
- `Animation.playState` (method) [`src/shims/waapi.js:317`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L317)
- `Animation.replaceState` (method) [`src/shims/waapi.js:318`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L318)
- `Animation.pending` (method) [`src/shims/waapi.js:319`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L319)
- `Animation.ready` (method) [`src/shims/waapi.js:320`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L320)
- `Animation.finished` (method) [`src/shims/waapi.js:321`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L321)
- `Animation.#over` (method) [`src/shims/waapi.js:322`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L322)
- `Animation.play` (method) [`src/shims/waapi.js:323`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L323) -- over() { const s = P(this), t = this.currentTime, end = s.effect ? endOf(P(s.effect).timing) : 0; return t !== null...
- `Animation.pause` (method) [`src/shims/waapi.js:330`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L330)
- `Animation.finish` (method) [`src/shims/waapi.js:331`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L331)
- `Animation.cancel` (method) [`src/shims/waapi.js:336`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L336)
- `Animation.reverse` (method) [`src/shims/waapi.js:340`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L340)
- `Animation.updatePlaybackRate` (method) [`src/shims/waapi.js:341`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L341)
- `Animation.persist` (method) [`src/shims/waapi.js:342`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L342)
- `Animation.commitStyles` (method) [`src/shims/waapi.js:343`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L343)
- `relevant` (function) [`src/shims/waapi.js:353`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L353)
- `Home` (function) [`src/shims/waapi.js:359`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L359)
- `DocumentTimeline.animate` (method) [`src/shims/waapi.js:361`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L361)
- `DocumentTimeline.getAnimations` (method) [`src/shims/waapi.js:362`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/waapi.js#L362)

## src/shims/worker.js
Depends on: [`src/shims/clone.js`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/clone.js)
- `IFACES` (function) [`src/shims/worker.js:11`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L11)
- `def` (function) [`src/shims/worker.js:20`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L20)
- `mk` (function) [`src/shims/worker.js:24`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L24)
- `text` (function) [`src/shims/worker.js:28`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L28)
- `data` (function) [`src/shims/worker.js:29`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L29)
- `load` (function) [`src/shims/worker.js:35`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L35)
- `workerOf` (function) [`src/shims/worker.js:47`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L47) -- const out = []; for (let k = 0; k < raw.length; k++) { const c = raw.charCodeAt(k); if (c < 256) out.push(c); else...
- `Worker.constructor` (method) [`src/shims/worker.js:49`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L49)
- `Worker.postMessage` (method) [`src/shims/worker.js:53`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L53)
- `Worker.terminate` (method) [`src/shims/worker.js:54`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L54)
- `start` (function) [`src/shims/worker.js:58`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L58)
- `alive` (function) [`src/shims/worker.js:63`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L63)
- `toOwner` (function) [`src/shims/worker.js:65`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L65)
- `def` (function) [`src/shims/worker.js:74`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L74) -- priv.set(w, s); const type = o.type === undefined ? 'classic' : String(o.type); if (type !== 'classic' && type !==...
- `Worker.get` (method) [`src/shims/worker.js:79`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L79)
- `emit` (function) [`src/shims/worker.js:83`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L83)
- `failed` (function) [`src/shims/worker.js:91`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L91)
- `Worker.def` (method) [`src/shims/worker.js:98`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L98)
- `Worker.def` (method) [`src/shims/worker.js:99`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L99)
- `Worker.def` (method) [`src/shims/worker.js:100`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L100)
- `timed` (function) [`src/shims/worker.js:101`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L101)
- `Worker.def` (method) [`src/shims/worker.js:102`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L102)
- `Worker.def` (method) [`src/shims/worker.js:104`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L104)
- `open` (function) [`src/shims/worker.js:115`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/worker.js#L115)

## src/shims/xpath.js
- `lex` (function) [`src/shims/xpath.js:8`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L8)
- `compile` (function) [`src/shims/xpath.js:15`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L15)
- `is` (function) [`src/shims/xpath.js:17`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L17)
- `bin` (function) [`src/shims/xpath.js:18`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L18)
- `primary` (function) [`src/shims/xpath.js:19`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L19)
- `preds` (function) [`src/shims/xpath.js:26`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L26)
- `step` (function) [`src/shims/xpath.js:27`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L27)
- `starts` (function) [`src/shims/xpath.js:34`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L34)
- `path` (function) [`src/shims/xpath.js:36`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L36)
- `expr` (function) [`src/shims/xpath.js:46`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L46)
- `attributes` (function) [`src/shims/xpath.js:51`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L51)
- `order` (function) [`src/shims/xpath.js:69`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L69)
- `run` (function) [`src/shims/xpath.js:70`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L70)
- `spend` (function) [`src/shims/xpath.js:71`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L71)
- `test` (function) [`src/shims/xpath.js:84`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L84)
- `filter` (function) [`src/shims/xpath.js:89`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L89)
- `cmp` (function) [`src/shims/xpath.js:90`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L90)
- `ev` (function) [`src/shims/xpath.js:96`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L96)
- `XPathResult.constructor` (method) [`src/shims/xpath.js:109`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L109)
- `XPathResult.#want` (method) [`src/shims/xpath.js:114`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L114)
- `XPathResult.resultType` (method) [`src/shims/xpath.js:115`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L115) -- want(ok) { if (!ok) throw new TypeError('Result type mismatch'); }
- `XPathResult.singleNodeValue` (method) [`src/shims/xpath.js:116`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L116)
- `XPathResult.iterateNext` (method) [`src/shims/xpath.js:117`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/shims/xpath.js#L117)

## src/smooth_scroll.c
Depends on: [`include/smooth_scroll.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/smooth_scroll.h)
- `sms_init` (function) [`src/smooth_scroll.c:7`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/smooth_scroll.c#L7) `void sms_init(sms_state *s, double pos)`
- `sms_jump` (function) [`src/smooth_scroll.c:15`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/smooth_scroll.c#L15) `void sms_jump(sms_state *s, double pos)`
- `sms_retarget` (function) [`src/smooth_scroll.c:21`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/smooth_scroll.c#L21) `void sms_retarget(sms_state *s, double target, double now_ms, double dur_ms)`
- `sms_sample` (function) [`src/smooth_scroll.c:35`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/smooth_scroll.c#L35) `double sms_sample(sms_state *s, double now_ms)`
- `sms_goal` (function) [`src/smooth_scroll.c:59`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/smooth_scroll.c#L59) `double sms_goal(const sms_state *s)`
- `sms_active` (function) [`src/smooth_scroll.c:64`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/smooth_scroll.c#L64) `int sms_active(const sms_state *s)`

## src/style_set.c
Depends on: [`include/style_set.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/style_set.h)
- `fnv1a` (function) [`src/style_set.c:7`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/style_set.c#L7) `static uint64_t fnv1a(const char *s, size_t n)`
- `lower_ascii` (function) [`src/style_set.c:13`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/style_set.c#L13) `static int lower_ascii(int c)`
- `has_layer` (function) [`src/style_set.c:18`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/style_set.c#L18) `static int has_layer(const char *s, size_t n)` -- #include <stdlib.h> #include <string.h> static uint64_t fnv1a(const char *s, size_t n) { uint64_t h =...
- `sts_keep_mask` (function) [`src/style_set.c:30`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/style_set.c#L30) `size_t sts_keep_mask(const char *const *txt, const size_t *len, size_t n, unsigned char *keep)`

## src/subreq_batch.c
Depends on: [`include/subreq_batch.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/subreq_batch.h)
- `dup_n` (function) [`src/subreq_batch.c:38`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L38) `static char *dup_n(const char *s, size_t n)`
- `res_clear` (function) [`src/subreq_batch.c:47`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L47) `static void res_clear(sqb_res *r)`
- `job_free` (function) [`src/subreq_batch.c:52`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L52) `static void job_free(sqb_job *j)`
- `batch_destroy` (function) [`src/subreq_batch.c:59`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L59) `static void batch_destroy(sqb *b)`
- `job_main` (function) [`src/subreq_batch.c:66`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L66) `static void *job_main(void *arg)`
- `sqb_new` (function) [`src/subreq_batch.c:99`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L99) `sqb *sqb_new(int max_threads, sqb_run_fn run, void *ctx)`
- `sqb_new_owned` (function) [`src/subreq_batch.c:103`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L103) `sqb *sqb_new_owned(int max_threads, sqb_run_fn run, void *ctx, void (*free_ctx)(void *))`
- `sqb_submit` (function) [`src/subreq_batch.c:129`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L129) `int sqb_submit(sqb *b, int refused, const sqb_req *req)`
- `sqb_count` (function) [`src/subreq_batch.c:160`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L160) `size_t sqb_count(const sqb *b)`
- `sqb_wait_all` (function) [`src/subreq_batch.c:162`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L162) `void sqb_wait_all(sqb *b)`
- `all_done_locked` (function) [`src/subreq_batch.c:170`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L170) `static int all_done_locked(const sqb *b)`
- `sqb_wait_ready` (function) [`src/subreq_batch.c:175`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L175) `size_t sqb_wait_ready(sqb *b, long wait_ms, size_t *idx, size_t cap)`
- `sqb_remove` (function) [`src/subreq_batch.c:197`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L197) `void sqb_remove(sqb *b, const size_t *idx, size_t k)`
- `sqb_result` (function) [`src/subreq_batch.c:219`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L219) `const sqb_res *sqb_result(const sqb *b, size_t i)`
- `sqb_reset` (function) [`src/subreq_batch.c:223`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L223) `void sqb_reset(sqb *b)`
- `sqb_abandon` (function) [`src/subreq_batch.c:230`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L230) `void sqb_abandon(sqb *b)`
- `sqb_free` (function) [`src/subreq_batch.c:253`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/subreq_batch.c#L253) `void sqb_free(sqb *b)`

## src/svg_paint.c
Depends on: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/css_color.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/freedom_config.h), [`include/svg_paint.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/svg_paint.h)
- `svp_alpha` (function) [`src/svg_paint.c:31`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L31) `static double svp_alpha(int opacity, int paint_opacity)` -- Resolves a shape's packed paint into an RGB triple.
- `svp_rect_path` (function) [`src/svg_paint.c:38`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L38) `static void svp_rect_path(cairo_t *cr, const sv_shape *sh)` -- r = (double)((c >> 16) & 0xFF) / 255.0; g = (double)((c >> 8) & 0xFF) / 255.0; b = (double)(c & 0xFF) / 255.0...
- `svp_shape_path` (function) [`src/svg_paint.c:73`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L73) `static void svp_shape_path(cairo_t *cr, const sv_image *img, const sv_shape *sh)`
- `svp_draw_text` (function) [`src/svg_paint.c:126`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L126) `static void svp_draw_text(cairo_t *cr, const sv_shape *sh, int current_rgb)`
- `svp_draw` (function) [`src/svg_paint.c:139`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L139) `void svp_draw(cairo_t *cr, const sv_image *img,
              double x, double y, double w, doubl...`
- `svp_draw_ex` (function) [`src/svg_paint.c:144`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L144) `void svp_draw_ex(cairo_t *cr, const sv_image *img,
                 double x, double y, double w,...`
- `svp_clip` (function) [`src/svg_paint.c:151`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L151) `static void svp_clip(cairo_t *cr, const sv_image *img, int k)` -- Intersects the clip with clip k and its parents.
- `svp_set_gradient` (function) [`src/svg_paint.c:174`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L174) `static int svp_set_gradient(cairo_t *cr, const sv_grad *g, int current_rgb, double alpha)` -- Sets gradient g as the source for the current path.
- `svp_set_paint` (function) [`src/svg_paint.c:203`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L203) `static int svp_set_paint(cairo_t *cr, const sv_image *img, int grad, int packed, int current_rgb,...` -- double r = 0.0, gr = 0.0, b = 0.0; (void)svp_color(g->stop[i].color, current_rgb, &r, &gr, &b)...
- `svp_draw_image` (function) [`src/svg_paint.c:214`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L214) `static void svp_draw_image(cairo_t *cr, const sv_shape *sh, svp_image_fn image, void *ctx)` -- } /* The paint of a fill or a stroke as the source: its gradient when it has one, else its colour. static int...
- `svp_draw_images` (function) [`src/svg_paint.c:229`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_paint.c#L229) `void svp_draw_images(cairo_t *cr, const sv_image *img, double x, double y, double w, double h,
  ...`

## src/svg_raster.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/data_url.h), [`include/svg_paint.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/svg_paint.h), [`include/svg_raster.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/svg_raster.h), [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/svg_render.h)
- `sr_ws` (function) [`src/svg_raster.c:15`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_raster.c#L15) `static int sr_ws(uint8_t c)`
- `sr_skip_past` (function) [`src/svg_raster.c:19`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_raster.c#L19) `static size_t sr_skip_past(const uint8_t *b, size_t i, size_t n, const char *end)` -- Skips past the first occurrence of the NUL-terminated `end` in b[i, n); returns * the index just after it, or n when...
- `sr_sniff` (function) [`src/svg_raster.c:26`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_raster.c#L26) `int sr_sniff(const uint8_t *bytes, size_t len)`
- `sr_image_drop` (function) [`src/svg_raster.c:61`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_raster.c#L61) `static void sr_image_drop(sr_images *c)`
- `sr_image` (function) [`src/svg_raster.c:67`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_raster.c#L67) `static cairo_surface_t *sr_image(void *vctx, const sv_shape *sh)`
- `sr_rasterize` (function) [`src/svg_raster.c:93`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_raster.c#L93) `img_status sr_rasterize(const uint8_t *bytes, size_t len, img_pixels *out)`

## src/svg_render.c
Depends on: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/css_color.h), [`include/css_length.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/css_length.h), [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/svg_render.h)
- `sv_is_space` (function) [`src/svg_render.c:26`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L26) `static int sv_is_space(char c)`
- `sv_is_digit` (function) [`src/svg_render.c:30`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L30) `static int sv_is_digit(char c)`
- `sv_lower` (function) [`src/svg_render.c:32`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L32) `static char sv_lower(char c)`
- `sv_span_eq` (function) [`src/svg_render.c:37`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L37) `static int sv_span_eq(const char *s, size_t n, const char *lit)` -- /* --- small scanning helpers (no locale, no allocation) --- static int sv_is_space(char c) { return c == ' ' || c...
- `sv_sep` (function) [`src/svg_render.c:87`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L87) `static void sv_sep(const char *s, size_t n, size_t *i)` -- if (ev > 300) ev = 300; double m = pow(10.0, eneg ? -(double)ev : (double)ev); v *= m; p = q; } } if (neg) v = -v...
- `sv_attr_get` (function) [`src/svg_render.c:104`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L104) `static const char *sv_attr_get(const sv_attr *at, size_t nat, const char *name, size_t *len)` -- while (*i < n && sv_is_space(s[*i])) ++*i; } /* --- attribute lookup
- `sv_attr_num` (function) [`src/svg_render.c:113`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L113) `static double sv_attr_num(const sv_attr *at, size_t nat, const char *name, double dflt)` -- Numeric attribute, or `dflt` when absent/malformed.
- `sv_root_len` (function) [`src/svg_render.c:136`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L136) `static double sv_root_len(const sv_attr *at, size_t nat, const char *name)` -- The root's `width`/`height` in px: a bare number or any <length> (SVG 2 8.1), the last one written. * 0 when there...
- `sv_paint` (function) [`src/svg_render.c:155`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L155) `static int sv_paint(const char *v, size_t vlen, int dflt)` -- Parses a paint value ("none" | "currentColor" | any CSS colour) into the packed form the shapes carry: >= 0 RGB, -1...
- `sv_url_ref` (function) [`src/svg_render.c:179`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L179) `static sv_span sv_url_ref(const char *v, size_t n)` -- if (!sv_span_copy(v, vlen, buf, sizeof buf)) return dflt; if (buf[0] == '\0') return dflt; if (sv_span_eq(buf...
- `sv_mat_identity` (function) [`src/svg_render.c:215`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L215) `static void sv_mat_identity(double *m)`
- `sv_mat_mul` (function) [`src/svg_render.c:220`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L220) `static void sv_mat_mul(const double *a, const double *b, double *out)` -- int    fill_even_odd; int    linecap, linejoin; double font_size; double m[6]; sv_span fill_ref, stroke_ref;    /*...
- `sv_parse_transform` (function) [`src/svg_render.c:233`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L233) `static void sv_parse_transform(const char *s, size_t n, double *m)` -- Parses a `transform` list and composes it onto ctx->m.
- `sv_style_next` (function) [`src/svg_render.c:292`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L292) `static int sv_style_next(const char *s, size_t n, size_t *i,
                         const char ...` -- Reads one `name:value` declaration out of a style="" attribute.
- `sv_apply_prop` (function) [`src/svg_render.c:318`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L318) `static void sv_apply_prop(sv_ctx *ctx, const char *nm, size_t nl,
                          const...` -- } ++*i; size_t vs = *i; while (*i < n && s[*i] != ';') ++*i; size_t ve = *i; while (ne > ns && sv_is_space(s[ne...
- `id` (function) [`src/svg_render.c:370`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L370) `* one optional class and one optional id (comma lists split);`
- `sv_ident_ch` (function) [`src/svg_render.c:389`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L389) `static int sv_ident_ch(char c)`
- `sv_rule_selector` (function) [`src/svg_render.c:395`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L395) `static int sv_rule_selector(const char *s, size_t n, sv_rule *r)` -- int         spec;               /* id 100, class 10, type 1 } sv_rule; typedef struct sv_sheet { sv_rule...
- `sv_sheet_parse` (function) [`src/svg_render.c:419`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L419) `static void sv_sheet_parse(sv_sheet *sh, const char *s, size_t n)` -- } while (i < n) { char k = s[i++]; size_t st = i; while (i < n && sv_ident_ch(s[i])) ++i; if (i == st) return 0; if...
- `sv_sheet_collect` (function) [`src/svg_render.c:462`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L462) `static void sv_sheet_collect(sv_sheet *sh, const char *m, size_t n)` -- for (size_t k = ps; k <= pe && sh->n < SV_MAX_RULES; ++k) { if (k == pe || s[k] == ',') { sv_rule r; if...
- `sv_has_token` (function) [`src/svg_render.c:479`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L479) `static int sv_has_token(const char *l, size_t ln, const char *t, size_t tl)` -- if (m[i] != '<' || !sv_span_eq(m + i + 1, 5, "style")) continue; if (sv_ident_ch(m[i + 6])) continue;           /*...
- `sv_rule_matches` (function) [`src/svg_render.c:490`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L490) `static int sv_rule_matches(const sv_rule *r, const char *name, size_t nl,
                       ...`
- `sv_apply_decls` (function) [`src/svg_render.c:510`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L510) `static void sv_apply_decls(sv_ctx *ctx, const char *st, size_t sl)`
- `sv_ctx_from_attrs` (function) [`src/svg_render.c:522`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L522) `static void sv_ctx_from_attrs(sv_ctx *ctx, const sv_attr *at, size_t nat,
                       ...` -- Folds every presentation attribute of the current tag, then the matching rules of the SVG's own <style> (ascending...
- `sv_ctx_from_inline_root` (function) [`src/svg_render.c:551`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L551) `static void sv_ctx_from_inline_root(sv_ctx *ctx, const sv_attr *at, size_t nat, const sv_sheet *sh)` -- The outer <svg> of inline markup: opacity and transform declared in its `style` belong to its CSS * box, which the...
- `sv_new_shape` (function) [`src/svg_render.c:584`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L584) `static sv_shape *sv_new_shape(sv_parser *P, int kind, const sv_ctx *ctx)`
- `sv_parse_points` (function) [`src/svg_render.c:610`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L610) `static void sv_parse_points(sv_image *im, sv_shape *sh, const char *s, size_t n)` -- sh->stroke_opacity = ctx->stroke_opacity; sh->fill_even_odd = ctx->fill_even_odd; sh->linecap = ctx->linecap...
- `sv_new_seg` (function) [`src/svg_render.c:630`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L630) `static sv_seg *sv_new_seg(sv_image *im, sv_shape *sh)`
- `sv_seg_move` (function) [`src/svg_render.c:638`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L638) `static int sv_seg_move(sv_image *im, sv_shape *sh, double x, double y)`
- `sv_seg_line` (function) [`src/svg_render.c:645`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L645) `static int sv_seg_line(sv_image *im, sv_shape *sh, double x, double y)`
- `sv_seg_cubic` (function) [`src/svg_render.c:652`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L652) `static int sv_seg_cubic(sv_image *im, sv_shape *sh,
                        double x1, double y1,...`
- `sv_arc_to_cubics` (function) [`src/svg_render.c:666`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L666) `static int sv_arc_to_cubics(sv_image *im, sv_shape *sh,
                            double x0, do...` -- Endpoint-parameterised elliptical arc -> up to 4 cubic segments (F.6.5 of the SVG spec).
- `sv_flag` (function) [`src/svg_render.c:744`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L744) `static int sv_flag(const char *s, size_t n, size_t *i, double *out)` -- An arc flag (SVG 1.1 path grammar): exactly one '0' or '1' character, with no separator required after it -- `a5 5 0...
- `sv_parse_path` (function) [`src/svg_render.c:755`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L755) `static void sv_parse_path(sv_image *im, sv_shape *sh, const char *s, size_t n)` -- Parses path data.
- `point` (function) [`src/svg_render.c:834`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L834) `* current point (SVG 8.3.6). */ int had = (prev == 'C' || prev == 'c' || prev == 'S' || prev == 's');`
- `sv_scan_attrs` (function) [`src/svg_render.c:923`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L923) `static void sv_scan_attrs(const char *s, size_t n, size_t *i,
                          sv_attr *...` -- Scans the attributes of a tag whose body starts at s[*i] (just past the name). * Stops at '>' and reports whether...
- `sv_skip_subtree` (function) [`src/svg_render.c:969`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L969) `static void sv_skip_subtree(const char *s, size_t n, size_t *i, const char *name, size_t nlen)` -- Skips to just past the matching close tag of `name`, honouring nesting.
- `sv_collect_text` (function) [`src/svg_render.c:1001`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1001) `static void sv_collect_text(const char *s, size_t n, size_t *i, char *dst, size_t cap)` -- Collects the literal text of the element that just opened, up to its close tag, * into a bounded buffer.
- `sv_fit` (function) [`src/svg_render.c:1019`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1019) `void sv_fit(const sv_image *img, double dw, double dh,
            double *scale_x, double *scale...`
- `sv_aspect` (function) [`src/svg_render.c:1044`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1044) `static void sv_aspect(const sv_attr *at, size_t nat, sv_image *out)` -- int by_x = (img->fit == SV_FIT_SLICE) ? sx > sy : sx < sy; sx = sy = by_x ? sx : sy; ox = (dw - uw * sx) *...
- `sv_parse` (function) [`src/svg_render.c:1073`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1073) `sv_status sv_parse(const char *markup, size_t len, sv_image *out)`
- `sv_parse_ex` (function) [`src/svg_render.c:1077`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1077) `sv_status sv_parse_ex(const char *markup, size_t len, sv_image *out, int root_fill)`
- `sv_parse_box` (function) [`src/svg_render.c:1081`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1081) `sv_status sv_parse_box(const char *markup, size_t len, sv_image *out, int root_fill,
            ...`
- `sv_viewbox` (function) [`src/svg_render.c:1086`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1086) `static int sv_viewbox(const sv_attr *at, size_t nat, double v[4])`
- `sv_index_ids` (function) [`src/svg_render.c:1099`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1099) `static void sv_index_ids(sv_parser *P)`
- `sv_read_tag` (function) [`src/svg_render.c:1124`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1124) `static void sv_read_tag(const sv_parser *P, size_t at, sv_tag *t)`
- `sv_find` (function) [`src/svg_render.c:1135`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1135) `static int sv_find(sv_parser *P, sv_span ref, size_t *at, sv_tag *t)` -- sv_attr     at[SV_MAX_ATTRS]; } sv_tag; static void sv_read_tag(const sv_parser *P, size_t at, sv_tag *t) { size_t p...
- `sv_href` (function) [`src/svg_render.c:1147`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1147) `static sv_span sv_href(const sv_tag *t)`
- `sv_attr_len` (function) [`src/svg_render.c:1155`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1155) `static double sv_attr_len(const sv_attr *at, size_t nat, const char *name, double dflt, double ref)` -- sv_read_tag(P, *at, t); return 1; } return 0; } static sv_span sv_href(const sv_tag *t) { size_t n = 0; const char...
- `sv_vw` (function) [`src/svg_render.c:1163`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1163) `static double sv_vw(const sv_image *im)`
- `sv_vh` (function) [`src/svg_render.c:1164`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1164) `static double sv_vh(const sv_image *im)`
- `sv_stop_prop` (function) [`src/svg_render.c:1166`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1166) `static void sv_stop_prop(sv_stop *st, const char *n, size_t nl, const char *v, size_t vl)`
- `sv_stop_decls` (function) [`src/svg_render.c:1179`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1179) `static void sv_stop_decls(sv_stop *st, const char *d, size_t dl)`
- `sv_grad_stops` (function) [`src/svg_render.c:1186`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1186) `static void sv_grad_stops(const sv_parser *P, const sv_tag *t, sv_grad *g)` -- if (sv_span_eq(v, vl, "transparent")) st->opacity = 0.0; } else if (sv_span_eq(n, nl, "stop-opacity") &&...
- `sv_grad_read` (function) [`src/svg_render.c:1215`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1215) `static void sv_grad_read(sv_parser *P, const sv_tag *t, sv_grad *g, int depth)` -- for (size_t k = 0; k < c.nat; ++k) sv_stop_prop(&st, c.at[k].name, c.at[k].nlen, c.at[k].val, c.at[k].vlen); for...
- `sv_grad_of` (function) [`src/svg_render.c:1240`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1240) `static int sv_grad_of(sv_parser *P, sv_span ref)`
- `sv_take_clip` (function) [`src/svg_render.c:1273`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1273) `static void sv_take_clip(sv_parser *P, sv_ctx *ctx, int use_depth)` -- The clip of ctx's own clip-path and mask, on top of the inherited one.
- `sv_use` (function) [`src/svg_render.c:1304`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1304) `static void sv_use(sv_parser *P, const sv_tag *u, const sv_ctx *ctx, int use_depth)` -- if (!t.self_close) sv_walk(P, t.body, SV_WALK_CONTENT, (sv_span){ t.name, t.nlen }, &c, 0, use_depth + 1, &seen)...
- `sv_walk` (function) [`src/svg_render.c:1316`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1316) `sv_walk(P, at, SV_WALK_ONE, (sv_span)`
- `sv_walk` (function) [`src/svg_render.c:1332`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1332) `static void sv_walk(sv_parser *P, size_t i, int mode, sv_span stop, const sv_ctx *base,
         ...`
- `stack` (function) [`src/svg_render.c:1339`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1339) `* be able to drive the C stack (spec 2, SV_MAX_DEPTH);`
- `sv_parse_root` (function) [`src/svg_render.c:1535`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1535) `static sv_status sv_parse_root(const char *markup, size_t len, sv_image *out, int root_fill,
    ...`
- `sv_walk` (function) [`src/svg_render.c:1575`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/svg_render.c#L1575) `sv_walk(&P, 0, SV_WALK_ALL, (sv_span)`

## src/tab.c
Depends on: [`include/file_grant.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/file_grant.h), [`include/gpu_proc.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/gpu_proc.h), [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_internal.h)
- `tab_wflush` (function) [`src/tab.c:19`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L19) `int tab_wflush(void)`
- `tab_write_full` (function) [`src/tab.c:30`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L30) `int tab_write_full(int fd, const void *buf, size_t n)` -- The buffered pipe I/O of the tab protocol.
- `tab_read_full` (function) [`src/tab.c:42`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L42) `int tab_read_full(int fd, void *buf, size_t n)`
- `clip_pm_ok` (function) [`src/tab.c:70`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L70) `static int clip_pm_ok(int32_t v)` -- A clip-edge percentage off the wire: per-mille, bounded like CSS_PCT_MAX (a hostile * worker cannot hand the painter...
- `rad_len_ok` (function) [`src/tab.c:76`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L76) `static int rad_len_ok(int32_t v, int dflt)` -- A radial-gradient length off the wire (cg_radial encoding, css_gradient.h).
- `parse_worker_fd` (function) [`src/tab.c:87`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L87) `static int parse_worker_fd(const char *s, int *out)` -- A radial-gradient length off the wire (cg_radial encoding, css_gradient.h).
- `tab_parse_worker_args` (function) [`src/tab.c:99`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L99) `int tab_parse_worker_args(int argc, const char *const *argv, int *rfd, int *wfd)`
- `tab_worker_dispatch` (function) [`src/tab.c:109`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L109) `void tab_worker_dispatch(int argc, char **argv)`
- `ignore_sigpipe` (function) [`src/tab.c:119`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L119) `void ignore_sigpipe(void)` -- A write to a dead child must not kill the parent with SIGPIPE.
- `tab_refresh_alive` (function) [`src/tab.c:126`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L126) `void tab_refresh_alive(tab *t)`
- `read_motion` (function) [`src/tab.c:145`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L145) `static int read_motion(int fd, cmo_table *t)` -- The motion table (spec/motion.md 3): counts, then the three arrays as they are; nothing in them is a * pointer, and...
- `read_links` (function) [`src/tab.c:162`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L162) `static int read_links(int fd, pv_links *l)` -- if (h[2] == 0) return h[0] == 0 && h[1] == 0 ?
- `read_field` (function) [`src/tab.c:189`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L189) `int read_field(int fd, char **out, size_t *out_len)` -- Read one length-prefixed owned field from the child, capped against * amplification. *out is NUL-terminated.
- `read_field_max` (function) [`src/tab.c:191`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L191) `static int read_field_max(int fd, char **out, size_t *out_len, size_t max)`
- `read_view` (function) [`src/tab.c:204`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L204) `int read_view(int fd, pv_view **out)`
- `read_view_raw` (function) [`src/tab.c:212`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L212) `static int read_view_raw(int fd, pv_view **out)`
- `tests` (function) [`src/tab.c:287`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L287) `* here lost the reserved box in the real browser while the page_view * tests (which never cross the pipe) stayed...`
- `layout` (function) [`src/tab.c:422`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L422) `* only at layout (bx_lp_px): setting one without the other would make * the pair disagree about the same property....`
- `column` (function) [`src/tab.c:433`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L433) `* a narrow column (jkanime's player). Mirrors the emission side, where a * control now carries the same annotation...`
- `read_console` (function) [`src/tab.c:819`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L819) `int read_console(int fd, fb_buffer *out)` -- Reads the console section written by write_console into out (a zero-initialised fb_buffer).
- `write_op` (function) [`src/tab.c:857`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L857) `int write_op(tab *t, uint8_t op)` -- Writes the opcode of an operation answered with a view, after OP_LAZY while the last * view-carrying reply reached...
- `send_request` (function) [`src/tab.c:864`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L864) `tab_status send_request(tab *t, uint8_t op, const char *payload, size_t len)` -- Writes the opcode of an operation answered with a view, after OP_LAZY while the last * view-carrying reply reached...
- `io_failure` (function) [`src/tab.c:874`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L874) `tab_status io_failure(tab *t)`
- `lifeline_forked` (function) [`src/tab.c:884`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L884) `static void lifeline_forked(void)` -- The lifeline (spec/tab.md, tanda 117): a pipe whose only write end is this process's, so the * kernel closes it when...
- `lifeline_open` (function) [`src/tab.c:888`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L888) `static void lifeline_open(void)`
- `lifeline_hold` (function) [`src/tab.c:902`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L902) `static void lifeline_hold(void)` -- Child, before exec: SIGKILL me when the lifeline's writer is gone.
- `exec_worker_child` (function) [`src/tab.c:917`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L917) `static void exec_worker_child(int rfd, int wfd)` -- Child half of the fork: re-exec a fresh worker image so it inherits NONE of the parent's address space (no other...
- `spawn_worker` (function) [`src/tab.c:944`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L944) `static tab_status spawn_worker(tab_spawned *sp)` -- Forks and execs one confined worker WITHOUT waiting for its handshake.
- `reap_spawned` (function) [`src/tab.c:975`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L975) `static void reap_spawned(const tab_spawned *sp, int kill_it)`
- `adopt_worker` (function) [`src/tab.c:984`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L984) `static tab_status adopt_worker(const tab_spawned *sp, tab **out)` -- sp->resp_r = resp[0]; sp->pid = pid; return TAB_OK; } static void reap_spawned(const tab_spawned *sp, int kill_it) {...
- `tab_prewarm` (function) [`src/tab.c:1006`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1006) `void tab_prewarm(void)`
- `tab_prewarmed` (function) [`src/tab.c:1012`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1012) `int tab_prewarmed(void)`
- `tab_prewarmed_pid` (function) [`src/tab.c:1019`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1019) `int tab_prewarmed_pid(void)`
- `tab_shutdown_spare` (function) [`src/tab.c:1026`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1026) `void tab_shutdown_spare(void)`
- `tab_open` (function) [`src/tab.c:1035`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1035) `tab_status tab_open(tab **out)`
- `tab_set_live_frames` (function) [`src/tab.c:1058`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1058) `void tab_set_live_frames(tab *t, int on)`
- `tab_set_webgl` (function) [`src/tab.c:1060`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1060) `int tab_set_webgl(tab *t, int on, const char *exe)`
- `tab_set_text` (function) [`src/tab.c:1079`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1079) `void tab_set_text(tab *t, tab_text_fn fn)`
- `tab_set_media_decoder` (function) [`src/tab.c:1083`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1083) `void tab_set_media_decoder(tab *t, tab_media_fn fn)`
- `tab_set_mse` (function) [`src/tab.c:1087`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1087) `void tab_set_mse(tab *t, tab_mse_fn fn, void *ctx, void (*free_ctx)(void *))`
- `tab_set_fetcher` (function) [`src/tab.c:1095`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1095) `void tab_set_fetcher(tab *t, tab_fetch_fn fn, void *ctx)`
- `tab_retire_batch` (function) [`src/tab.c:1101`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1101) `void tab_retire_batch(tab *t)`
- `tab_set_async_fetcher` (function) [`src/tab.c:1112`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1112) `void tab_set_async_fetcher(tab *t, tab_fetch_fn fn, void *ctx, void (*free_ctx)(void *))`
- `tab_set_css_sink` (function) [`src/tab.c:1120`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1120) `void tab_set_css_sink(tab *t, tab_css_sink_fn fn, void *ctx)`
- `tab_set_op_net_budget_ms` (function) [`src/tab.c:1126`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1126) `void tab_set_op_net_budget_ms(tab *t, int ms)`
- `tab_set_net_allowed` (function) [`src/tab.c:1130`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1130) `void tab_set_net_allowed(tab *t, int allowed)`
- `tab_set_lazy_ticks` (function) [`src/tab.c:1135`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1135) `void tab_set_lazy_ticks(tab *t, int on)`
- `tab_page_keep_view` (function) [`src/tab.c:1140`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1140) `void tab_page_keep_view(tab_page *prev, tab_page *next)`
- `tab_set_css_allowed` (function) [`src/tab.c:1151`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1151) `void tab_set_css_allowed(tab *t, int allowed)`
- `tab_last_subreq_stats` (function) [`src/tab.c:1156`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1156) `void tab_last_subreq_stats(const tab *t, size_t *count, uint64_t *total_us)`
- `tab_set_identity` (function) [`src/tab.c:1161`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1161) `void tab_set_identity(tab *t, const char *serialized)`
- `tab_set_has_opener` (function) [`src/tab.c:1169`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1169) `void tab_set_has_opener(tab *t, int on)`
- `tab_set_frame_id` (function) [`src/tab.c:1173`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1173) `void tab_set_frame_id(tab *t, int id)`
- `tab_set_frame_names` (function) [`src/tab.c:1178`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1178) `void tab_set_frame_names(tab *t, const char *names)`
- `tab_set_viewport_w` (function) [`src/tab.c:1184`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1184) `void tab_set_viewport_w(tab *t, int px)`
- `tab_set_viewport` (function) [`src/tab.c:1189`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1189) `void tab_set_viewport(tab *t, int w, int h)`
- `tab_set_extensions` (function) [`src/tab.c:1193`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1193) `void tab_set_extensions(tab *t, const uint8_t *bundle, size_t len)`
- `tab_set_cookie_jar` (function) [`src/tab.c:1204`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1204) `void tab_set_cookie_jar(tab *t, tab_cookie_fn fn)`
- `tab_subreq_permitted` (function) [`src/tab.c:1206`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1206) `int tab_subreq_permitted(int net_allowed, int css_allowed, const char *method)`
- `tab_report_response_headers` (function) [`src/tab.c:1220`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1220) `void tab_report_response_headers(const char *lines)`
- `tab_report_final_url` (function) [`src/tab.c:1234`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1234) `void tab_report_final_url(const char *url)`
- `tab_take_final_url` (function) [`src/tab.c:1239`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1239) `char *tab_take_final_url(void)`
- `tab_inflight_request_headers` (function) [`src/tab.c:1245`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1245) `const char *tab_inflight_request_headers(void)`
- `tab_write_reply` (function) [`src/tab.c:1251`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1251) `int tab_write_reply(tab *t, int ok, int status, const char *rbody, size_t rlen,
                 ...` -- Writes one reply [status:int32][body_len][body][ctype_len][ctype][hdr_len][hdrs][ms:int32] on req_fd * (the worker...
- `fn` (function) [`src/tab.c:1288`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1288) `&& fn(fctx, method, url, body, blen, status, rbody, rlen, rctype) == 0);`
- `tab_fetch_one` (function) [`src/tab.c:1297`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1297) `int tab_fetch_one(tab *t, rqm_ask ask, const char *method, const char *url, const char *body, siz...`
- `tab_read_subreq_fields` (function) [`src/tab.c:1305`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1305) `int tab_read_subreq_fields(tab *t, char **method, char **url, char **body, size_t *blen,
        ...` -- g_inflight_active = 0; *out_hdrs = g_inflight_resp;      /* ownership moves to the caller g_inflight_resp = NULL...
- `tab_op_budget_us` (function) [`src/tab.c:1316`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1316) `int64_t tab_op_budget_us(const tab *t)`
- `tab_note_css_served` (function) [`src/tab.c:1320`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1320) `static void tab_note_css_served(tab *t, int ok, int status, const char *url, const char *rbody,
 ...`
- `tab_serve_subreq` (function) [`src/tab.c:1336`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1336) `int tab_serve_subreq(tab *t, int net_granted, int css_granted)` -- Handles one TAG_SUBREQ frame on the response pipe: reads the worker's subresource request, gates it on the grants...
- `tab_net_fn_free` (function) [`src/tab.c:1367`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1367) `void tab_net_fn_free(void *p)`
- `tab_batch_fill` (function) [`src/tab.c:1374`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab.c#L1374) `int tab_batch_fill(int ok, int status, char *rbody, size_t rlen, char *rctype, char *rhdrs,
     ...`

## src/tab_child.c
Depends on: [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/gl_wire.h), [`include/js_webauthn.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/js_webauthn.h), [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_internal.h)
- `child_cq_width` (function) [`src/tab_child.c:17`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L17) `static int child_cq_width(void *ctx, dom_node_id node)` -- pv_cq_src.width: the element's laid-out border-box width from the last geometry * table the parent sent, or -1 (no...
- `child_cq` (function) [`src/tab_child.c:31`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L31) `pv_cq_src *child_cq(child_state *cs)`
- `child_sheets` (function) [`src/tab_child.c:57`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L57) `shc_cache *child_sheets(child_state *cs)`
- `child_state_now` (function) [`src/tab_child.c:63`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L63) `static cch_state *child_state_now(child_state *cs)` -- if (w != cs->cq.used[i]) { cs->view_gen_ok = 0; ++cs->cq_rederives; return; } } } shc_cache...
- `child_state_serial` (function) [`src/tab_child.c:67`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L67) `static unsigned child_state_serial(child_state *cs)`
- `child_state_drawn` (function) [`src/tab_child.c:72`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L72) `void child_state_drawn(child_state *cs, double ms)`
- `child_state_stale` (function) [`src/tab_child.c:78`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L78) `int child_state_stale(child_state *cs)`
- `child_pointer_state` (function) [`src/tab_child.c:86`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L86) `void child_pointer_state(child_state *cs, const char *events, dom_node_id node, int last)`
- `child_reset_page` (function) [`src/tab_child.c:103`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L103) `void child_reset_page(child_state *cs)`
- `sig_mix` (function) [`src/tab_child.c:142`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L142) `static uint64_t sig_mix(uint64_t h, const char *s, size_t n)`
- `computed_signature` (function) [`src/tab_child.c:150`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L150) `static uint64_t computed_signature(dom_index *idx)` -- What the retained cascade depends on: every <style> text plus the attributes of <html>/<body> (class/data-* theme...
- `child_computed_style` (function) [`src/tab_child.c:193`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L193) `int child_computed_style(child_state *cs, dom_node_id h, css_style *st,
                         ...` -- Element h's style from the page's CURRENT cascade (spec/js_computed_style.md).
- `net_reply_free` (function) [`src/tab_child.c:297`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L297) `static void net_reply_free(net_reply *r)`
- `child_write_subreq` (function) [`src/tab_child.c:300`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L300) `static int child_write_subreq(child_state *cs, uint8_t tag, const char *method, const char *url,
...` -- for (char *c = tagbuf; *c != '\0'; ++c) if (*c >= 'A' && *c <= 'Z') *c = (char)(*c + 32); ccm_input in = { &st...
- `child_cookie_forget` (function) [`src/tab_child.c:324`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L324) `void child_cookie_forget(child_state *cs)`
- `child_cookie` (function) [`src/tab_child.c:328`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L328) `const char *child_cookie(void *vctx, const char *set)` -- jck_fn: one answer serves until something may change the jar (a write, a response, the next * operation); outside...
- `child_read_reply` (function) [`src/tab_child.c:346`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L346) `static int child_read_reply(child_state *cs, net_reply *out)` -- size_t n = set != NULL ? strlen(set) : 0, rl = 0; if (n > CK_MAX_LINE) return cs->cookie; child_cookie_forget(cs)...
- `child_fetch` (function) [`src/tab_child.c:375`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L375) `int child_fetch(void *vctx, const char *method, const char *url,
                       const cha...`
- `fd_read_io` (function) [`src/tab_child.c:390`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L390) `static int fd_read_io(void *c, void *buf, size_t n)`
- `fd_write_io` (function) [`src/tab_child.c:391`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L391) `int fd_write_io(void *c, void *buf, size_t n)`
- `child_text` (function) [`src/tab_child.c:394`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L394) `int child_text(void *vctx, const cvt_req *q, const char *family, const char *text, cvt_metrics *m...` -- out_status = 0; *out_body = NULL; *out_body_len = 0; *out_ctype = NULL; if (out_headers != NULL) *out_headers =...
- `child_media_frames` (function) [`src/tab_child.c:415`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L415) `int child_media_frames(void *vctx, const uint8_t *bytes, size_t len, mf_set *out)` -- jm_frames_fn: the media bytes go to the trusted parent, which decodes them in the isolated decoder process; the...
- `child_mse` (function) [`src/tab_child.c:429`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L429) `int child_mse(void *vctx, const mw_req *q, mw_rep *rep)` -- int child_media_frames(void *vctx, const uint8_t *bytes, size_t len, mf_set *out) { child_state *cs = (child_state...
- `child_fetch_async` (function) [`src/tab_child.c:463`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L463) `static int child_fetch_async(void *vctx, const char *method, const char *url,
                   ...` -- uint32_t st = 0; size_t rl = 0; if (tab_read_full(cs->rfd, &st, sizeof st) != 0 || tab_read_full(cs->rfd, &rl...
- `child_net_drain` (function) [`src/tab_child.c:479`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L479) `void child_net_drain(child_state *cs, int settle_ms)` -- Delivers the deferred replies that arrive within settle_ms (all rounds share it; 0 = only * what is already finished).
- `child_start_parser_async` (function) [`src/tab_child.c:525`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L525) `int child_start_parser_async(child_state *cs, const char *src)` -- Hands a parser-inserted <script async src> to the page's dynamic-script loader (js_dom_ext __startParserAsync).
- `prof_now_ms` (function) [`src/tab_child.c:560`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L560) `double prof_now_ms(void)` -- } } memcpy(code + w, post, sizeof post - 1); w += sizeof post - 1; js_result r; memset(&r, 0, sizeof r); int ok =...
- `prof_on` (function) [`src/tab_child.c:565`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L565) `int prof_on(void)`
- `prof_lap` (function) [`src/tab_child.c:570`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L570) `void prof_lap(const char *what, double *t0)`
- `run_js` (function) [`src/tab_child.c:581`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L581) `* regardless of run_js (a no-JS load simply never records a request). */
/* Installs the page-ind...`
- `child_load` (function) [`src/tab_child.c:608`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L608) `int child_load(child_state *cs, const char *html, size_t len, int run_js,
                      i...`
- `buffer` (function) [`src/tab_child.c:679`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L679) `* the buffer (stable child_state member) is wired into the new context's runtime * opaque. Installed regardless of...`
- `write_field` (function) [`src/tab_child.c:718`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L718) `static int write_field(int fd, const char *s)` -- Writes one length-prefixed string field (the write mirror of read_field): a size_t * length then the bytes, with...
- `write_links` (function) [`src/tab_child.c:725`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L725) `static int write_links(int wfd, const pv_links *l)`
- `write_motion` (function) [`src/tab_child.c:739`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L739) `static int write_motion(int wfd, const cmo_table *t)`
- `write_view` (function) [`src/tab_child.c:748`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L748) `int write_view(int wfd, const pv_view *v)`
- `write_view_raw` (function) [`src/tab_child.c:760`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L760) `static int write_view_raw(int wfd, const pv_view *v)`
- `FB_MAX_FILE_BYTES` (function) [`src/tab_child.c:1190`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L1190) `* FB_MAX_FILE_BYTES (the buffer enforces all), so a hostile worker cannot amplify
 * the stream. ...`
- `budget_remaining_ms` (function) [`src/tab_child.c:1220`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L1220) `uint64_t budget_remaining_ms(const struct timespec *start, uint64_t budget_ms)` -- Milliseconds of `budget_ms` still left since `start` (CLOCK_MONOTONIC), 0 if spent. * Used to share one page-wide JS...
- `ctype_is_javascript` (function) [`src/tab_child.c:1234`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L1234) `int ctype_is_javascript(const char *ctype)` -- Content-Type gate for an external script's response (anti type-confusion, fail closed for real content types)...
- `ctype_is_css` (function) [`src/tab_child.c:1243`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L1243) `int ctype_is_css(const char *ctype)` -- Content-Type gate for an external stylesheet (Hito 27), same shape as the script gate: a missing/empty type is...
- `log_external_skip` (function) [`src/tab_child.c:1251`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L1251) `void log_external_skip(fb_buffer *log, const char *kind, const char *why,
                       ...` -- Freebug note about an external subresource (script/stylesheet) that was not used (skipped or refused).
- `run` (function) [`src/tab_child.c:1264`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child.c#L1264) `* already contains a PV_VIDEO run (avoids duplicates on repeated injection).
 * Call after every ...`

## src/tab_child_box.c
Depends on: [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_internal.h)
- `px_of` (function) [`src/tab_child_box.c:18`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L18) `static int px_of(int v, int pm, int base)`
- `tag_is` (function) [`src/tab_child_box.c:23`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L23) `static int tag_is(child_state *cs, dom_node_id h, const char *const *names, size_t n)`
- `edges_of` (function) [`src/tab_child_box.c:32`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L32) `static cb_edges edges_of(child_state *cs, dom_node_id h, const css_style *st, int base)` -- static int px_of(int v, int pm, int base) { if (v == CSS_LEN_UNSET || v == CSS_LEN_AUTO) v = 0; return v +...
- `style_of` (function) [`src/tab_child_box.c:53`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L53) `static int style_of(child_state *cs, dom_node_id h, css_style *st, char disp[32])`
- `block_level` (function) [`src/tab_child_box.c:60`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L60) `static int block_level(const char *d)`
- `content_of` (function) [`src/tab_child_box.c:65`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L65) `static void content_of(child_state *cs, dom_node_id h, const css_style *st, const jg_rect *r, int...` -- } static int style_of(child_state *cs, dom_node_id h, css_style *st, char disp[32]) { double fp; int inh, item; if...
- `below_siblings` (function) [`src/tab_child_box.c:74`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L74) `static int below_siblings(child_state *cs, dom_node_id parent, dom_node_id h, int top)` -- static int block_level(const char *d) { return strcmp(d, "block") == 0 || strcmp(d, "list-item") == 0 || strcmp(d...
- `resolve` (function) [`src/tab_child_box.c:84`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L84) `static int resolve(child_state *cs, dom_node_id h, jg_rect *out, int depth)`
- `child_rect` (function) [`src/tab_child_box.c:137`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/tab_child_box.c#L137) `int child_rect(void *ctx, dom_node_id h, jg_rect *out, int client[2])` -- out->node = h; out->y = below_siblings(cs, p, h, y); } /* text that overflows its block stays its extent, never its...


Next: [API_p26.md](Agent-API_p26)
