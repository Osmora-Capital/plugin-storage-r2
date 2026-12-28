# plugin-storage-r2

Cloudflare R2: a [osmoramails](https://github.com/0xProfTrade/osmoramails) plugin.

List it in osmoramails's `osmoramails.config.json`; the build downloads it:

```json
{ "plugins": { "storage-r2": "1.0.0" } }
```

To work on it, clone this repository into `packages/plugin-storage-r2` of a osmoramails checkout (a folder with `.git` is never replaced). Tests run from osmoramails's folder with `npm test`.
