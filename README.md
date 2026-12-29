# Okashic Public Site Catalog

This repository is the canonical public source of non-sensitive website definitions
used by Okashic's signed Site Catalog service.

## Layout

Site definitions live under `sites/<first-char>/<id>.json`, where `<id>` is the site's
canonical identifier (for example `sites/a/ae.com.json`).

## Contribution Rules

Every pull request is checked automatically by the shared Rust validator
(`okashic-catalog-validate` from `okashicio/okashic`) and requires maintainer approval:

- **Git placeholder version**: keep `"version": 0` in repository files. Published
  monotonic versions (`>= 1`) and `reviewed` tiers are stamped only when the catalog
  service publishes an approved commit from `main`.
- **Tier caps**: pull requests must not set `reviewed` or `publisher` in `tiers`.
- **URL hygiene**: every URL must use `https://` on port 443 on a public registrable
  domain, with no single-use OIDC, OAuth, or SAML execution URLs.
- **No executable metadata**: `stdio`, command, package, or script fields are forbidden.
- **ARIA-only Site Guides**: guide steps use accessible role + name locators only (no CSS,
  XPath, or JavaScript selectors) and never embed personal data or credentials.
- **Public, factual copy only**: no credentials, personal data, or third-party vendor
  callouts.

## Validating Locally

From a checkout of `okashicio/okashic`:

```sh
cargo run -p okashic-cli --bin okashic-catalog-validate -- /path/to/okashic-catalog/sites
```

## Licensing

- Site data under `sites/**`: **CC BY 4.0** (see [LICENSE-DATA](./LICENSE-DATA)).
- Workflows, schema, and tooling: **Apache-2.0 OR MIT** (see [LICENSE-CODE](./LICENSE-CODE)).
