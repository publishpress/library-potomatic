# Changelog

PublishPress forked [GravityKit Potomatic](https://github.com/GravityKit/Potomatic) at version 1.3.0. PublishPress released **1.4.0** as the first version of this fork. Versions 1.3.0 and earlier are GravityKit releases. The npm package name is `@publishpress/potomatic`.

GravityKit [1.4.0](https://github.com/GravityKit/Potomatic/releases/tag/v1.4.0) is a different release from PublishPress 1.4.0. PublishPress absorbed that release in 1.5.0. No other GravityKit release exists after 1.3.0.

| GravityKit release | PublishPress release |
| --- | --- |
| 1.3.0 | Fork point. PublishPress 1.4.0 starts from this release. |
| 1.4.0 | Absorbed in PublishPress 1.5.0 on 2026-12-03. |

## 1.5.0 — 2026-12-03

This release absorbs [GravityKit Potomatic 1.4.0](https://github.com/GravityKit/Potomatic/releases/tag/v1.4.0).

### Upgrade notes

* These models fail at start: `gpt-4.1-nano`, `o3-mini`, `o4-mini`, `o3`, `gpt-5`, `gpt-5-mini`, and `gpt-5-nano`. `--allow-unknown-model` keeps one. The cost then uses the highest listed rate.
* These models warn at start: `gpt-4.1` and `gpt-4.1-mini` (shutdown 2027-01-14), `gpt-5.1` and `gpt-5.4-nano` (shutdown 2027-04-01).
* The default timeout is 180 seconds.
* `--dry-run` writes no `.po` file.
* One empty plural form blanks the whole entry. The next run translates that entry again. A saved partial translation in that entry is replaced.
* A model missing from the price list uses the `gpt-6-astra` rate. `--max-cost` stops earlier.
* `--reasoning-effort none` sends `temperature`. Any other value omits `temperature`. The JSON report uses the same rule.

### Fixed

* A reply that keeps batch markup, such as `<t i="15">`, stays blank. The run counts it as failed. The next run translates it again.
* An outer wrapper such as `<translations>` no longer copies the `<t>` tag into the translation.
* A dry run no longer writes `[DRY RUN]` placeholders into `.po` files.
* The next run drops saved dry-run placeholders and leaked batch markup, then translates those strings again.
* A plural entry with one failed form stays blank. A saved entry with an empty form is translated again in full.
* A dictionary batch sends the dictionary first. The last message holds the strings.
* A response with no `<t>` blocks is retried. The log states the finish reason and any refusal.
* A language with one plural form, such as Japanese, checks that form against the plural source.
* The JSON report records each language duration. `temperature` is `null` when the request omits it.
* Dry-run cost lines no longer print `$$`.

### Changed

* A dated model name such as `gpt-5.4-mini-2026-03-17` is accepted. The run prices it as the listed model.
* The JSON validation counts add `strings_with_leaked_markup`.
* The JSON report adds `reasoning_effort`.

## 1.4.6 — 2026-11-27

### Changed

* The package requires Node.js 22.12 or newer. CI and npm publish use Node.js 22.
* `openai` 6.49.0 replaces 4.103.0. The chat completions call stays the same. `form-data` is no longer a dependency.

### Fixed

* `zod` 4.6.7 stops memory exhaustion on a large array (GHSA-mrhx-c7xc-m3w5).
* `vitest` 5.1.2 and `@vitest/coverage-v8` 5.1.2 replace 3.1.4. This stops the Vitest UI file read (GHSA-5xrq-8626-4rwp). `@vitest/mocker` is 5.1.2. `vite` is 8.4.0.
* `minimatch` 3.1.5 stops a regular-expression denial of service (GHSA-3ppc-4f35-3m26).
* `flatted` 3.4.4 stops unbounded recursion in `parse()` (GHSA-25h7-pfq9-p65f).
* `js-yaml` 4.3.2 stops prototype pollution in the merge key (GHSA-mh29-5h37-fv8m).
* `postcss` 8.5.34 escapes `</style>` in CSS stringify output (GHSA-qx2v-qp2m-jg93).
* `brace-expansion` 1.1.22 stops a regular-expression denial of service (GHSA-v6h2-p8h4-qcjw).
* `nanoid` 3.3.20 stops an infinite loop when the size is negative (GHSA-28wg-ghj8-5hjv).
* `source-map-js` 1.2.4 replaces 1.2.1.
* `tmp` 0.2.7 rejects a prefix, postfix, or template that is not a string, and it checks relative paths.

## 1.4.5 — 2026-11-27

### Fixed

* Prettier on `src/config/index.js` so the npm publish workflow passes `prepublishOnly`.

## 1.4.4 — 2026-11-27

### Changed

* npm publish workflow and `docs/npm.md` for the `publishpress` org and `developers` team.

## 1.4.3 — 2026-11-27

### Changed

* Published on [npmjs.com](https://www.npmjs.com/package/@publishpress/potomatic) under the `publishpress` org. Grant the `developers` team with `npm access grant` (see `docs/npm.md`).

* The README and the changelog state the fork point. PublishPress forked GravityKit Potomatic at 1.3.0. The first PublishPress release is 1.4.0.

## 1.4.2 — 2026-11-27

### Changed

* npm package name is `@publishpress/potomatic`. That name is this fork. It is not the `potomatic` package on npmjs.com.

## 1.4.1 — 2026-11-19

### Fixed

* GPT-5.6 rates now match the current standard short-context prices. `gpt-5.6-sol` is $4 / $20, `gpt-5.6-terra` is $2 / $12, and `gpt-5.6-luna` is $0.20 / $1.20 per 1M tokens. The other catalogue rates already matched that list.

## 1.4.0 — 2026-11-19

First PublishPress release. The fork starts from [GravityKit Potomatic 1.3.0](https://github.com/GravityKit/Potomatic/releases/tag/v1.3.0).

### Added

* GPT-6 chat models in the price catalogue: `gpt-6-luna`, `gpt-6-sol`, `gpt-6-astra`, `gpt-6.1-terra`, `gpt-6.1-sol`, `gpt-6.2-sol`, and `gpt-6.2-astra`. Rates are the standard short-context prices.
* `--reasoning-effort` (or `REASONING_EFFORT`) sends `reasoning_effort` on the Chat Completions request. Leave it unset to keep the previous request. `none` also sends `temperature` and skips the reasoning token headroom. Any other value omits `temperature`.

## 1.3.0 — 2026-07-28

Upstream [GravityKit Potomatic](https://github.com/GravityKit/Potomatic/releases/tag/v1.3.0) release. PublishPress forked this version. Entries from 1.3.0 through 1.0.0 are GravityKit releases.

### Upgrade notes

No flags, environment variables or model names were removed, but three behaviours change:

* **A partly translated run now exits `1` instead of `0`.** Previously only a run with no successful translations at all failed, so a `.po` with untranslated strings still reported success. Check any pipeline that treats a non-zero exit as fatal.
* **The default model is now `gpt-5.4-mini`.** Output and per-token rates both change: against this pricing table, input is 87.5% higher and output 181.25% higher. Pin the previous behaviour with `--model gpt-4.1-mini` or `MODEL=gpt-4.1-mini`.
* **GPT-5 models now work.** A configuration naming one previously failed every request; it will now do real, billable work.

### Added

* `--allow-unknown-model` (or `ALLOW_UNKNOWN_MODEL=true`) accepts a model that is not in the pricing catalogue, costed at the fallback rate. Without it, a model missing from `config/openai-pricing.json` is rejected, which would otherwise mean waiting for a release to use a newly published model.

### Fixed

* GPT-5 models could not be used at all. Every request sent `max_tokens`, which the GPT-5 and o-series families reject. Requests now send `max_completion_tokens` for those models and keep `max_tokens` for the supported GPT-4.1 models.
* `temperature` is now omitted for models that accept only the default value (the GPT-5.6 and GPT-5.5 families, the GPT-5 base family, and the o-series), which previously failed the request outright.
* Reasoning models were starved of completion budget. The token limit was sized from estimated visible output, but on the `max_completion_tokens` path that same limit also pays for hidden reasoning, which is largely fixed rather than proportional to the batch. Small batches therefore truncated: in our tested configurations `gpt-5-nano` and `gpt-5-mini` failed every run at batch sizes 1 to 5 while batches of 10 or more succeeded. Those models now get a flat headroom allowance. Raising the limit is not prepaid, though any extra tokens a model does generate are billable.
* A truncated response was parsed as zero translations and written out as blank strings while the run reported success. Truncation is now detected via `finish_reason` and fails the batch without retrying, since an unchanged retry is unlikely to help and incurs another charge.
* Potomatic's parser required an exact `<f0>` tag, so a malformed opening tag such as `<f0">` sent the entry down the singular path and blanked every plural form, shipping it untranslated. Form tags are now matched tolerantly while still requiring the tag name to end, so `<f10>` is not read as form 1 and `<f0evil>` is not read as form 0.
* Token counting fell back to a rough `length / 4` estimate for GPT-5 names that tiktoken does not recognise. It now falls back to the `o200k_base` encoding those models use, which matches the API's own token accounting exactly in our tests.
* Token encoders were rebuilt after every successfully returned response, costing roughly 60 ms each. They are now created once per model and shared.
* `--temperature 0` and `TEMPERATURE=0` were silently replaced by the default, because zero was treated as unset.
* The A/B prompt tool crashed with `translations.map is not a function` on every run, because it treated the `{ translations, validationStats }` object returned by `parseXmlResponse()` as an array.

### Changed

* Documentation no longer describes providers other than OpenAI. The README and `.env.example` advertised Gemini and Anthropic keys with automatic provider detection, but `--provider gemini` fails outright and a `GEMINI_API_KEY` was only ever used as an OpenAI key. The `--provider` flag still works for `openai` and is now hidden from `--help` until there is a second provider to choose.
* OpenAI models and pricing updated to July 2026, adding the GPT-5.6 (Sol, Terra, Luna) and GPT-5.5 tiers.
* The model catalogue lists only models the chat completions endpoint serves, which excludes the `-pro` tiers. None of them were listed in 1.2.0, so no existing configuration is affected.
* `tiktoken` updated to 1.0.22, which recognises more model names directly. Counts are unchanged, since every name it knows resolves to the same `o200k_base` encoding used for the rest.
* The `ab-prompt-test` npm script has been removed. `tools/` is not published, so the script pointed at a file that was never in the package; run `node tools/ab-prompt-test` from a checkout instead.
* A batch that failed after being billed now reports what it cost instead of zero, so `--max-cost` accounts for it, and the failure message states the number of attempts actually made.
* The A/B prompt tool no longer hardcodes its two models, which were outside the supported catalogue. Models, temperatures and target language are set with `AB_MODEL_A`, `AB_MODEL_B`, `AB_TEMP_A`, `AB_TEMP_B` and `AB_LANG`.

## 1.2.0 — 2026-04-06

### Fixed

* Output directory was not being created when saving .po files if it didn't exist.

### Added

* Post-translation validation that catches placeholder mismatches, non-breaking space issues, and plural form errors - blanking bad translations for automatic retry.
* New `--extra-prompt-path` CLI flag to append domain-specific prompt content without replacing the base prompt.
* Language-specific plural form guidance in the default prompt (Arabic 6-form, Russian 3-form, French 2-form, Japanese 1-form).
* XML source elements now include a `placeholders` attribute listing expected placeholders for LLM verification.

### Changed

* Update OpenAI models and pricing to April 2026.
* Default model changed from `gpt-4o-mini` to `gpt-4.1-mini`.
* Hardened default prompt with explicit negative examples for placeholder preservation.
* Blanked translation details now logged at warn level instead of debug.

## 1.1.0 — 2025-11-12

### Fixed

* Fix plural-form translations in languages with complex rules (e.g., Arabic, Russian,).
* Treat environment variables such as `FORCE_TRANSLATE=false` correctly instead of interpreting them as `true`.
* Ensure configuration files are detected when running Potomatic from paths containing spaces (such as `~/Local Sites/`) and on Windows systems.

### Added

* Support multiple API key formats (`OPENAI_API_KEY`, `POTOMATIC_OPENAI_API_KEY`, etc.) with automatic provider detection based on the key name.
* Add CLI options `--prompt-file-path` and `--po-header-template-path` to customize the locations of translation prompt and header template files.

### Changed

* Update OpenAI pricing data to reflect current model costs (November 2025).

## 1.0.1 — 2025-06-27

* Version bump for [npm release](https://www.npmjs.com/package/potomatic).

## 1.0.0 — 2025-06-27

* Initial release.
