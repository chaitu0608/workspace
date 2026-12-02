# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Build and 619 tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 19s | `npm ci --no-audit --no-fund` |
| build | PASS | 1s | `npm run build 2>&1 \| tail -5` |
| test | PASS | 36s | `npm test 2>&1 \| tail -20` |

## What this means

`npm ci`, `npm run build` and `npm test` pass: 619 tests in 29 suites, 0 failures.

## Output

<details><summary>install — PASS</summary>

```text
> npm run build
> gemini-workspace-extension@0.0.8 build
> npm run build --workspaces --if-present
> workspace-server@0.0.8 build
> node esbuild.config.js && node esbuild.headless-login.js
  dist/index.js      13.0mb ⚠️
  dist/index.js.map  51.5mb
⚡ Done in 553ms
Build completed successfully!
  dist/headless-login.js      12.3mb ⚠️
  dist/headless-login.js.map  49.3mb
⚡ Done in 513ms
Headless Login build completed successfully!
added 857 packages in 19s
```

</details>

<details><summary>build — PASS</summary>

```text
dist/headless-login.js      12.3mb ⚠️
  dist/headless-login.js.map  49.3mb
⚡ Done in 559ms
Headless Login build completed successfully!
```

</details>

<details><summary>test — PASS</summary>

```text
         |                 ^
      41 |           'Keychain initialization failed, falling back to file storage:',
      42 |           e,
      43 |         );
      at node_modules/jest-mock/build/index.js:305:39
      at HybridTokenStorage.initializeStorage (workspace-server/src/auth/token-storage/hybrid-token-storage.ts:40:17)
      at HybridTokenStorage.getStorage (workspace-server/src/auth/token-storage/hybrid-token-storage.ts:63:12)
      at HybridTokenStorage.getCredentials (workspace-server/src/auth/token-storage/hybrid-token-storage.ts:67:21)
      at Object.<anonymous> (workspace-server/src/__tests__/auth/token-storage/hybrid-token-storage.test.ts:142:7)
Test Suites: 29 passed, 29 total
Tests:       619 passed, 619 total
Snapshots:   0 total
Time:        34.641 s
Ran all test suites.
```

</details>


## Agent Stack guide check

Ships gemini-extension.json, so `gemini extensions install` is correct.
