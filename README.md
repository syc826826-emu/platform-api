# platform-api

Shared platform packages for the `syc826826-emu` organization.

## `@syc826826-emu/shared-tax-table`

The tax rate table and minor-unit tax helpers consumed by `web-app` (and other
services in the organization).

```js
import { TAX_RATES_BPS, taxRateBps, taxCents } from '@syc826826-emu/shared-tax-table';

taxRateBps('US-CA'); // 725 basis points
taxCents(10_000, 'US-CA'); // 725
```

- `TAX_RATES_BPS` — region code to basis points (`US-CA` 725, `US-NY` 400,
  `US-TX` 625, `GB` 2000, `DE` 1900)
- `taxRateBps(region)` — rate in basis points; region codes are
  case-insensitive
- `taxCents(subtotalCents, region)` — tax in cents, rounded half up

Run the tests with `node --test`.

Publish with `NODE_AUTH_TOKEN=<token with write:packages> npm publish`; the
package registry is `https://npm.pkg.github.com` (see `publishConfig` and
`.npmrc`).

To propose a change, open an issue in this repository first and link the
consumer's issue — then send a cross-repository pull request from a branch of
this repository.
