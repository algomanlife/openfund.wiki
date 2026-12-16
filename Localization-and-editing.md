[Openfund](https://github.com/algomanlife/openfund/wiki/Home)  /  **Operate and publish**

The web source supports English, Persian, Arabic, German, Spanish, French, Russian and Simplified Chinese. Language changes how information is presented. It does not change account ownership or grant an entitlement.

## Trace a string

First identify whether the text is a fixed interface message, a structured CMS field or content bundled with the application. For a fixed bilingual React message, inspect the component and the content registry. For longer editorial material, inspect the collection, locale and publication state.

The [developer page](https://openfi.cloud/en/developers) uses `docs/developer-portal/sections.json` for English and `apps/web-react/src/features/developers/sections.fa.json` for Persian. Directus can serve published records. Keep the source and fallback versions aligned.

## Change a fixed message

1. Update the English and Persian source pair using the established component conventions. Preserve interpolation parameters and plural forms.
2. Update the matching entries in `apps/web-react/src/i18n/content/` for the other six languages. An English source change can change the lookup key.
3. Regenerate the registry when new fixed messages are introduced. Inspect the generated diff for unintentionally displaced records.
4. Run the checks below and verify both a left-to-right and a right-to-left page at narrow and wide widths.

```bash
node apps/web-react/scripts/content-registry.mjs
npm run generate
npm run generate -- --check
npm run test:i18n --prefix apps/web-react
npm run test:content-registry --prefix apps/web-react
npm run test:content --prefix apps/web-react
```

Run the first two commands in a working branch because they write files. Review locale dictionaries as well as generated output. Automated extraction cannot translate a sentence for you.

For RTL screens, keep identifiers, decimal values and transaction references legible. Test the exact placement of minus signs, percent signs, numbers and arrows.

## Source references

[Content Registry](https://github.com/algomanlife/openfund/blob/main/docs/backstage/CONTENT_REGISTRY.md) · [Translations](https://github.com/algomanlife/openfund/blob/main/docs/backstage/TRANSLATIONS.md) · [Universal Visual Editing](https://github.com/algomanlife/openfund/blob/main/docs/backstage/UNIVERSAL_VISUAL_EDITING.md) · [Developer-Portal guide](https://github.com/algomanlife/openfund/blob/main/docs/developer-portal/README.md) · [i18n-sources.mjs](https://github.com/algomanlife/openfund/blob/main/apps/web-react/scripts/i18n-sources.mjs)

---

[← Backstage and Directus](https://github.com/algomanlife/openfund/wiki/Backstage-and-Directus)　 · 　[Testing and CI →](https://github.com/algomanlife/openfund/wiki/Testing-and-CI)
