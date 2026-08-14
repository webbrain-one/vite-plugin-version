
</think>

# vite-plugin-version

[![NPM version](https://img.shields.io/npm/v/vite-plugin-version?color=a1b858&label=)](https://www.npmjs.com/package/vite-plugin-version)

Get the `version` information from `package.json`, then automatically put the version file `version.json` in your project dist folder when packaging.

```json
// package.json
{
  // ...
  "version": "0.0.1"
}
```
```json
// dist/version.json
{
  "version": "0.0.1"
}
```

## Install

```bash
npm i vite-plugin-version
```

Add plugin to your `vite.config.ts`:

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import versionPlugin from 'vite-plugin-version'

export default defineConfig({
  plugins: [
    versionPlugin(),
  ],
})

```

You can also pass options to customize the behavior:

```ts
versionPlugin({
  packageJsonPath: './custom/package.json',
  field: 'version',
  fileName: 'my-version.json',
})
```

## License

[MIT](./LICENSE) License © 2022 [YRM](https://github.com/yrming)
