# Add-on E2E tests

`.github/workflows/addon-e2e-tests.yml` runs Give's Playwright suite from an add-on's repository,
with the add-on built from the branch that called it. It is the browser-test sibling of
`addon-tests.yml`, and takes the same `addon_slug` and `givewp_branch` inputs. `givewp_branch`
defaults to `develop` here rather than `master`: the run against Give's latest release already
covers what `master` holds.

Add it to an add-on as `.github/workflows/e2e-tests.yml`:

```yaml
name: E2E Tests

on:
    push:
        branches: [master, develop]
    pull_request:
    workflow_dispatch:

jobs:
    e2e:
        uses: impress-org/givewp-github-actions/.github/workflows/addon-e2e-tests.yml@master
        permissions:
            contents: read
        with:
            addon_slug: give-donation-upsells-woocommerce
            givewp_branch: develop
            # Optional: wordpress.org plugins the add-on needs, space or comma separated.
            wordpress_plugins: woocommerce
```

No secrets: the add-on's own `GITHUB_TOKEN` checks it out, and Give's repository is public.

What a run does:

- Builds the add-on as `givewp-release.yml` builds its release zip: Composer without dev
  dependencies, `npm ci` and `npm run build` on Node 18, then everything `.distignore` keeps out
  left out. Composer and npm only run when the add-on has a `composer.json` or `package-lock.json`.
  `addon_slug` is the directory that zip unpacks to.
- Runs the suite twice: against Give's latest release (its `give.zip`) and against
  `givewp_branch` built from source. Each run takes its specs from the same Give version.
- Installs each `wordpress_plugins` slug from its latest stable release on wordpress.org, active
  before the add-on activates. A mu-plugin turns off WooCommerce's setup-wizard redirect, which
  would otherwise leave the plugin wp-env activates after WooCommerce inactive.
- Installs Give in a folder named `give` in both runs, so an add-on that declares
  `Requires Plugins: give` can activate.
- Sets `E2E_ADDONS` to `addon_slug`, so Give's `tests/e2e/addon-<slug>.spec.ts` runs when there
  is one.
- Serves the site over HTTPS at `https://localhost:8443` (see below).
- On failure, uploads Playwright's screenshots, videos and traces as `e2e-artifacts-<slug>-<run>`.

## HTTPS by default

Some gateways will not load on a plain HTTP page: Square's v2 card fields stay hidden unless
WordPress's `is_ssl()` is true, and Authorize.net's Accept.js refuses to run. So by default a Caddy
container sits in front of wp-env, terminates TLS with its own local certificate authority, and
tells WordPress the request arrived over HTTPS. Caddy's root certificate is handed to Node through
`NODE_EXTRA_CA_CERTS`, so the suite's REST calls keep checking certificates instead of turning the
check off.

An add-on that has no use for it can opt out with the `https` input, and the run then uses wp-env's
own port over plain HTTP:

```yaml
        with:
            addon_slug: give-funds
            https: false
```

## The add-on's own specs

The add-on's `tests/e2e/` directory is copied into Give's suite as `tests/e2e/<slug>/`, and its
`*.spec.ts` files run with Give's, on the same site. Only that directory is copied, so keep a spec's
own helpers and fixtures inside it; a relative import that reaches outside `tests/e2e/` will not
resolve. Import Give's helpers as
`@givewp/e2e-utils/<file>` and the fixtures from `@wordpress/e2e-test-utils-playwright`; Give's
own `node_modules` and config are used, so the add-on needs no Playwright setup of its own.

This needs a Give version with `tests/e2e-utils/`, which arrives with impress-org/givewp PR #8663 and is
not on `develop` or in any release yet. Until a run's Give version has it, the add-on's specs are skipped
with a warning on the run, and Give's specs still run.
