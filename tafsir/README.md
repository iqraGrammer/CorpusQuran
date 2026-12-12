# Tafsir hosting

Per-surah tafsir books served to the CorpusQuran apps (iOS + Android). `tafsir/index.json` is the catalog of **extra** books the apps
discover on their own: a new entry shows up as one more tab under its language on the next app launch — no app update.

Books the apps already ship (`razi`, `tabari`, `qurtubi`, `saadi-id`, the Al-Mukhtasar packs) are not listed in the catalog.

## Add a tafsir for any language
1. Put the packs in `tafsir/<slug>/<surah>.json.z` — 4-byte little-endian length + raw DEFLATE of `{"s:v": html}` (`"@s:v"` = the
   commentary for this verse is in that verse's entry). Surahs may be missing; the app says "not available for this surah yet".
2. Write `tafsir/<slug>/manifest.json`: per-surah `bytes` + `sha256`, and a `meta` block:
   ```json
   "meta": {"id": 920001, "name": "Tafsir X", "author": "Author · Work", "language": "indonesian",
            "aliasNote": "Ayat ini dibahas bersama ayat {verse}; uraiannya sebagai berikut."}
   ```
   `id` unique in 920000–999999 · `language` lower-case English name (the language tab) · `aliasNote` optional, must contain `{verse}`.
3. `python3 ~/Documents/GitHub/CorpusDataStorage/Tafsir/tools/build_tafsir_index.py` — validates every book (slug, id, hashes, packs) and
   rewrites `index.json`; a book with a problem is left out and reported.
4. Commit + push. Surahs download on first open and refresh automatically when their sha256 changes.
