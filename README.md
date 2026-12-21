# Balatro - unofficial web port files

Data files for the unofficial web port. The tiny loader `index.html`
in this repo downloads them from jsDelivr and starts the game.

jsDelivr base: https://cdn.jsdelivr.net/gh/Firemon303r/balatro@main/

Files:
- `balatro.love.count` + `balatro.love00..01`: game archive, split into parts.
- `love.wasm`, `love.js`: LÖVE 11.5 web runtime (love.js by 2dengine, MIT).
- `normalize1.lua`, `normalize2.lua`: runtime Lua helpers.
- `index.html`: tiny loader (also works on GitHub Pages).

Unofficial port by ProxyKit. BALATRO is a trademark of LocalThunk.
love.js runtime: https://2dengine.com/doc/lovejs.html
