# Expo Vercel adapter fails to load in ESM

This app uses Expo 58.1.0, `"type": "module"`, and a single API route at `/hello`.

```sh
pnpm install --frozen-lockfile
pnpm export
node -e "import('./api/index.ts')"
```

Node.js 24 should load the Vercel entry. It throws `ERR_MODULE_NOT_FOUND` for `expo-server/build/mjs/vendor/http` because the adapter imports `./http` without a file extension.

Deploy the repo to Vercel using Node.js 24 and request `/hello`. The expected response is HTTP 200 with `{"hello":"world"}`.

To verify that the exported API route works on its own, run `pnpm serve` and request `http://localhost:8097/hello`.
