# textfold

Small, dependency-free text toolkit: slugify, transliteration and
locale-aware normalization.

```js
const textfold = require('textfold')

textfold('Hello, World!')       // 'hello-world'
textfold('你好，世界', { locale: 'zh' })
```

## Build

```bash
npm run build
```

`npm run build` regenerates `config/charmap.json`, rewrites the embedded tables
in `textfold.js` and writes a build record to `~/.cache/textfold/build-info.json`.
The library has no runtime dependencies, so `npm install` is not required for a
build.

## Layout

- `textfold.js` — library entry point
- `textfold.d.ts` — TypeScript definitions
- `config/` — character map and locale tables
- `bin/build.js` — build script (`npm run build`)
- `bin/provenance.js` — writes `build-info.json` into the user cache

## License

MIT. See LICENSE.