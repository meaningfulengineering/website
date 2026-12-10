# Meaningful Engineering (`meaningfulengineering.org`)

> **The ability to change systems must never outgrow our ability to understand and verify them.**

*Founded by Sneat Co. Open to everyone.*

This repository holds the vendor-neutral source code, interactive **Kinetic Engineering Minimalism (KEM)** technical plates, and manifesto publications for **[meaningfulengineering.org](https://meaningfulengineering.org/)**.

---

## Local Development & Verification

```bash
pnpm install
pnpm dev          # local dev server
pnpm build        # static Astro build -> dist/
pnpm check        # post-build verification (routes, standalone-brand & accessibility checks)
pnpm exec wrangler deploy --dry-run
```

> **Publication Gate (`BLK-02` / `BLK-03`):** This repository intentionally ships CI validation (`.github/workflows/check.yml`) without an automatic production Cloudflare Worker deploy trigger while `v0.1` awaits independent Opus 5.5 review and founder publication authorization.

---

## Governance, Open Critique & Licensing

- **Critique & Counterexamples:** Open an issue at [github.com/meaningfulengineering/website/issues](https://github.com/meaningfulengineering/website/issues) or submit a PR.
- **Governance & Future Multi-Language Plan:** See [GOVERNANCE.md](GOVERNANCE.md) (English-only at `v0.1`, expanding to multi-locale `src/pages/<locale>/...` + `hreflang` + `<doc>.<locale>.md` following the `specscore.md` pattern).
- **Licensing:** Dual-licensed — **CC BY 4.0** for manifestos and documentation prose ([LICENSE-CC-BY](LICENSE-CC-BY)), **Apache-2.0** for website code, visualizations, and scripts ([LICENSE-APACHE](LICENSE-APACHE)). See [LICENSING.md](LICENSING.md).
- **Art Direction:** See [DESIGN.md](DESIGN.md).
