# Governance & Contribution Model

**Status:** `v0.1 Draft` — Open for adversarial critique and independent review prior to `v1.0`.  
**Stewardship:** Founded by Sneat Co. Open to everyone. *(No separate independent legal foundation or nonprofit entity exists at this stage.)*

---

## 1. Separation of Philosophical Authority from Commercial Products

Meaningful Engineering is vendor-neutral and technology-independent. Commercial ecosystems (including **Sneat Semantics**, `sneat.co/semantics/`) may build tooling that supports these principles, but never hold exclusive authority over the philosophy, manifestos, or open specifications.

---

## 2. Manifesto Versioning & Concrete Ratification (`v0.1` → `v1.0`)

Canonical manifesto documents are published in [`github.com/meaningfulengineering/manifestos`](https://github.com/meaningfulengineering/manifestos) (`v0.1` immutable baselines).

1. **`v0.1` Draft:** Initial published baseline open for public scrutiny, counterexamples, and review (`>= 14`-day comment window for `v0.x` substantive amendments).
2. **Independent Technical Review:** Adversarial review across intellectual coherence, prior art, and falsifiability prior to promotion.
3. **`v0.2` – `v0.9` Public Candidates:** Incorporates community issues, pull requests, and counterexamples with recorded dispositions (`accepted`, `deferred-with-rationale`, or `declined-with-technical-reply`) in `CHANGELOG.md`.
4. **Ratification Quorum (`v1.0`):** Requires a `>= 30`-day public comment period, editorial sign-off plus `>= 2/3` supermajority of seated voting stewards (when 3+ independent stewards sit), zero unresolved blocking technical contradictions, and preserved dissent logs.
5. **Conflict-of-Interest Recusal & Stewardship Transition:** Stewards commercially affiliated with Sneat Co. or any sponsoring vendor **must recuse** from tie-breaking on vendor-neutrality or exclusivity questions. Once **`>= 3` independent organizations** maintain conformant open implementations in production, Sneat Co. commits to initiating transition toward a multi-party steward council.

No published version is ever altered silently.

---

## 3. Open Critique & Participation Route

All substantive feedback, counterexamples, terminology challenges, and competing implementation links are welcomed in the open:

- **Canonical Manifestos & Amendments:** [github.com/meaningfulengineering/manifestos](https://github.com/meaningfulengineering/manifestos)
- **Website Issues & Counterexamples:** [github.com/meaningfulengineering/website/issues](https://github.com/meaningfulengineering/website/issues)
- **Pull Requests & Amendments:** [github.com/meaningfulengineering/website/pulls](https://github.com/meaningfulengineering/website/pulls)
- **Direct Maintainer Contact:** `hello@meaningfulengineering.org` (fallback `hello@sneat.co`)

---

## 4. Language & Future Multi-Language Roadmap

- **v0.1 Scope:** English-only (`en`) during pre-ratification review to ensure single canonical phrasing across critiques.
- **Planned Multi-Language Architecture (`v0.2+`):** Localized editions will follow the pattern established on `https://specscore.md/`:
  - Unprefixed canonical English routes (`/manifesto/`, `/desire-driven-development/`, etc.);
  - Per-locale Astro route trees under `src/pages/<locale>/...` (e.g. `/es/`, `/de/`, `/fr/`, `/ru/`, `/uk/`, `/ja/`, `/zh-cn/`);
  - `SITEMAP_LOCALES` + `withHreflang` reciprocal annotations in `@astrojs/sitemap`;
  - Companion localized Markdown documents (`<doc>.<locale>.md`), where localized editions may include original non-English quotations in their source script alongside translations.

---

## 5. Licensing

- Prose, manifestos, and essays: **CC BY 4.0** ([LICENSE-CC-BY](LICENSE-CC-BY))
- Source code, visualizations, scripts, and schemas: **Apache-2.0** ([LICENSE-APACHE](LICENSE-APACHE))

See [LICENSING.md](LICENSING.md) for the full directory breakdown.
