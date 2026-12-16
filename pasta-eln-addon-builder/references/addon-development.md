# Pasta-ELN Add-on Development

## Source Links

- Central PASTA skills repository: https://github.com/PASTA-ELN/skills
- Addon-builder skill folder: https://github.com/PASTA-ELN/skills/tree/main/pasta-eln-addon-builder
- Add-on examples: https://github.com/PASTA-ELN/pasta-eln/tree/main/pasta_eln/AddOns
- Basic CSV extractor: https://github.com/PASTA-ELN/pasta-eln/blob/main/pasta_eln/AddOns/extractor_csv.py
- Advanced PNG extractor: https://github.com/PASTA-ELN/pasta-eln/blob/main/pasta_eln/AddOns/extractor_png.py
- Project HTML report add-on: https://github.com/PASTA-ELN/pasta-eln/blob/main/pasta_eln/AddOns/project_html_report.py
- Pasta-ELN docs: https://pasta-eln.github.io/pasta-eln/

## Add-on Types

Extractor add-ons read files from disk and produce display content plus metadata. Built-in examples use names like `extractor_csv.py`, `extractor_png.py`, `extractor_json.py`, and `extractor_md.py`.

Table add-ons operate on dataframe-like tabular data. Built-in examples such as `table_plot.py` define `description`, `reqParameter`, and a `main(comm, df, widget, parameter={})` function.

Project add-ons operate from the project tree or hierarchy. Built-in examples such as `project_html_report.py` define `description`, `reqParameter`, and a `main(comm, hierStack, widget, parameter={})` function.

Form and definition add-ons modify forms or metadata definitions. Use the nearest built-in example and preserve its call signature.

## Output Format

When creating or troubleshooting an add-on, output the complete final Python file. Do not output only changed lines, a patch, a replacement function, or a fragment unless the user explicitly asks for that narrower format.

## Extractor Contract

Use this shape for new file extractors unless a newer built-in example shows otherwise:

```python
def use(filePath, style={'main': ''}, saveFileName=None):
    return {
        'image': image,          # and/or 'content': content
        'style': style,
        'metaVendor': metaVendor,
        'metaUser': metaUser,
    }
```

`style`, `metaVendor`, and `metaUser` are required. In addition, the result must contain at least one of `image` or `content`; returning both is allowed (see `extractor_py.py`):

- `image`: preview as SVG string (plots) or base64 data URL (raster images), see Image Output.
- `content`: Markdown string for text-like files, see Content Output.

`filePath` is the full path to the input file. `style` is a dict that usually contains `main`; built-in examples use slash-separated style names such as `measurement/csv/lines`. `saveFileName` should save a high-quality output image or artifact when provided.

`metaVendor` should contain metadata read from the file or instrument. Keep it serializable: strings, numbers, lists, and simple dicts are safer than custom objects.

`metaUser` can be a dict using scientific labels like `Sample frequency [Hz]`, or a list of richer metadata dicts with fields such as `key`, `value`, `unit`, `label`, and `PURL`, matching built-in examples.

Write `metaVendor` and `metaUser` as Python objects, not JSON text. Do not use `json.dumps(...)`, markdown JSON fences, JSON strings, JavaScript booleans/nulls (`true`, `false`, `null`), or pasted fragments that are not valid Python. Use Python values (`True`, `False`, `None`) only when they are intentionally part of serializable metadata.

Good:

```python
metaVendor = {'instrument': 'ExampleScope', 'version': '1.2'}
metaUser = {
    'Sample frequency [Hz]': sample_frequency,
    'Maximum y-data [m]': max_y,
}
```

Also good:

```python
metaUser = [
    {'key': 'imageWidth', 'value': image.size[0], 'unit': 'px', 'label': 'Image width'},
    {'key': 'imageHeight', 'value': image.size[1], 'unit': 'px', 'label': 'Image height'},
]
```

Bad:

```python
metaUser = json.dumps({'Sample frequency [Hz]': sample_frequency})
metaVendor = '{"instrument": "ExampleScope"}'
```

Some extractors also define:

```python
def data(filePath, style):
    return dataframe_or_data_structure
```

Add `data(...)` when downstream table workflows should reuse parsed data.

## Style Recipes

Built-in extractors expose style choices by pairing conditionals with comments that begin with `#:`. Keep that pattern when adding choices because Pasta-ELN can inspect those comments for human-readable style labels.

Typical pattern:

```python
if style['main'] == 'measurement/example/a':  #: first display mode
    ...
elif style['main'] == 'measurement/example/b':  #: second display mode
    ...
elif True or style['main'] == 'measurement/example/default':  #: Default | default display mode
    style['main'] = 'measurement/example/default'
    ...
```

For style sub-choices, use additional keys in the `style` dict, as shown in the advanced image extractor pattern.

## Image Output

For plots, SVG output is compact and works well:

```python
from io import StringIO

figfile = StringIO()
plt.savefig(figfile, format='svg')
image = figfile.getvalue()
```

For raster images, downscale large previews and return a data URL:

```python
import base64
from io import BytesIO

figfile = BytesIO()
image.save(figfile, format='PNG')
image_b64 = base64.b64encode(figfile.getvalue()).decode()
image = f"data:image/png;base64,{image_b64}"
```

When `saveFileName` is provided, save the high-quality output before downscaling the preview.

## Content Output

For text-like files (procedures, source code, structured text), return `content` as a Markdown string instead of or in addition to `image`:

```python
MAX_CONTENT = 500        # maximum number of characters of the content: Pasta-ELN crops further

with open(filePath, encoding='utf-8') as fIn:
    content = fIn.read(MAX_CONTENT)                         # markdown as-is, see extractor_md.py
# or wrap code/structured data in a fenced block:
content = f'```json\n{json.dumps(data, indent=2)[:MAX_CONTENT]}\n```'     # see extractor_json.py
```

Crop `content` to `MAX_CONTENT = 500` characters: it is a preview, and Pasta-ELN stores only the beginning of it.

## Good Enough, Not Perfect

- Roughly 5 `metaVendor` entries are sufficient, e.g. file type, size, author, title, dates.
- Prefer a short extractor: an established library over hand-written parsing, and a simple approach over a complete parser of the format.
- Some files may fail. Catch the exception and return a short `content` such as `'Could not read ...'`, with `style`, `metaVendor`, and `metaUser` still present. Do not add special cases for rare files; stop once most files of a test corpus work.

## Previewing an Extractor Result

Before an extractor is considered done, run it on a sample file and show the user everything it returns, so they can approve the preview and every metadata entry. Run it once per style recipe.

```python
import base64, json, pprint, sys
from pathlib import Path
import extractor_xyz as extractor                      # replace with the add-on module

filePath = Path(sys.argv[1])
result = extractor.use(filePath, style={'main': ''})  # or a specific recipe, e.g. 'measurement/xyz/lines'

image = result.get('image', '')
if isinstance(image, str) and image.startswith('data:image/'):
    header, data = image.split(',', 1)
    ext = header.split('/')[1].split(';')[0]
    Path(f'/tmp/preview_{filePath.suffix[1:]}.{ext}').write_bytes(base64.b64decode(data))
    print(f'image  -> /tmp/preview_{filePath.suffix[1:]}.{ext}')
elif isinstance(image, str) and image.strip():
    Path(f'/tmp/preview_{filePath.suffix[1:]}.svg').write_text(image)
    print(f'image  -> /tmp/preview_{filePath.suffix[1:]}.svg')
if result.get('content'):
    print('content:\n' + str(result['content']))
for key in ('style', 'metaVendor', 'metaUser'):
    print(f'\n{key}:')
    pprint.pprint(result.get(key), width=120)
json.dumps({k: result.get(k) for k in ('metaVendor', 'metaUser')})  # fails if metadata is not serializable
```

Show the image file, the content, and the complete `style`, `metaVendor`, and `metaUser` to the user without summarizing or truncating, then ask them to approve or request changes.

## Menu Add-on Contract

Menu-style add-ons normally include:

```python
description = 'Short menu label'
reqParameter = {}
```

Then implement the `main(...)` signature used by the closest example:

```python
def main(comm, df, widget, parameter={}):
    ...
```

or:

```python
def main(comm, hierStack, widget, parameter={}):
    ...
```

Avoid changing these signatures unless the current Pasta-ELN source proves a different contract.

## Troubleshooting Checklist

- Partial output: if the answer contains only changed lines or one function, ask for the complete final add-on file.
- Import error: confirm the dependency exists in the Pasta-ELN runtime, not only in the development shell.
- Add-on not shown: check filename pattern, module importability, `description`, and `reqParameter`.
- Extractor crashes: call `use(...)` directly on a sample file and inspect the exception.
- Result rejected: verify the dict contains at least one of `image` or `content`, including in early-return and error branches.
- Empty preview: verify `image` is SVG text, an HTML/data URL string, or another format accepted by the nearest built-in example.
- Metadata missing: verify `metaVendor` and `metaUser` are Python dict/list structures, are serializable, and match the accepted shapes.
- Style choice missing: check the `#:` comments and default `style['main']` assignment.
- Saved output wrong: test the `saveFileName` branch separately from preview generation.
- GUI freezes: keep expensive parsing out of Qt dialog initialization when possible; use the communication pattern from built-in project examples when backend data is needed.
