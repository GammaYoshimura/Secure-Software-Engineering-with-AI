# Translation status

| Edition | Numbered chapters available | Human-reviewed translation | English source revision translated |
| --- | --- | --- | --- |
| [English](en/README.md) | 3 of 29 (10%) | Original | Current `main` |
| [Español](es/README.md) | 0 of 29 (0%) | Pending | No chapters translated yet |

Coverage counts numbered chapters against the planned 29. The preface, reader guides, glossary, and bibliography are tracked separately. Each edition maintains its own reader guide.

The Spanish [glossary](es/GLOSSARY.md) and [bibliography](es/BIBLIOGRAPHY.md) are available as drafts. Each file records the English revision used.

## Starting or updating an edition

1. Choose a language code, such as `es`. Add a reader guide at `<language>/README.md` and link it from the root language table and the registry above.
2. Select a reviewed English part. Record its full commit hash with `git rev-parse HEAD` while viewing that revision. Keep chapter numbers, filenames, and subdirectories identical to the English edition.
3. Add the language to the [termbase](translation/termbase.csv). Preserve commands, code identifiers, URLs, and official project names. All editions share the same runnable examples.
4. Begin each translated source file with the metadata below. Replace the sample values with the actual English path, revision, and translator credit.
5. Have a human reviewer compare the translation with the recorded revision. Change `draft` to `reviewed` after that review. Update the chapter count and revision in the table when publishing the part. If a part spans several revisions, the header of each file is authoritative.
6. When the original changes, compare it with the recorded revision. Mark affected translations `outdated` until updated, then record the new source commit and request review again.

```yaml
---
source_file: en/chapters/00-preface.md
source_commit: "<full English commit hash>"
translation_status: draft
translator: "<translator credit>"
---
```
