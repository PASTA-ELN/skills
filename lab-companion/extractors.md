# Extractors and unidentified items

## How a file gets its extractor

When a file is scanned, PASTA-ELN looks in the add-on folder of the project group for `extractor_<extension>.py`,
e.g. `extractor_tif.py`. If there is none, it tries the other extensions of the file's MIME type, e.g. `.tiff` for
`.tif`. If nothing fits, the fallback extractor stores only file name, size, and dates, and the item stays
**unidentified** (docType `-`, Common lists > Unidentified, Ctrl+U).

The tool list_extractors shows which extensions have an extractor. The user sees the same in
Project group > Add-ons > Update add-on list.

## Why items are unidentified or empty

- **No extractor for the extension:** the most common cause. Install or write an extractor for it.
- **The extractor failed:** the item keeps its type, but its metaUser holds only filename, extension, filesize, and
  dates, and metaVendor is missing. `extractorStatus: stopped` means the extractor ran into the time limit.
- **Legacy add-on (API version 1):** it still extracts content; only saving a figure needs
  `PASTA_ELN_EXTRACTOR_API = 2`. A legacy add-on alone does not make items unidentified. Update add-on list
  marks it as "LEGACY EXTRACTOR".

## Investigate one add-on at a time

1. Project group > Add-ons > Update add-on list: errors and legacy warnings per add-on.
2. Select one affected item, Details > Actions > Extraction > Test extraction; or Project group > Add-ons >
   Test extraction from a file. The report names the extractor that was used and shows the Python error.
3. Fix the add-on; the [add-on builder skill](../pasta-eln-addon-builder/SKILL.md) helps, also to update a legacy
   add-on to API version 2.
4. Test the same file again until the report is clean.
5. Select the affected items in the table, action menu > Rerun extractors.

To find affected files, search for the extension, e.g. `.tif`, instead of walking through folders.
