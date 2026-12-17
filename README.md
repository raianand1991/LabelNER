# LabelNER: NER Annotation Studio

A single-page, browser-only tool for span labelling (NER-style). Nothing is uploaded anywhere. Files are read in your browser, and your work is autosaved to the browser's local storage.

## Quick start

1. Open the page, press **Labels**, type your labels comma-separated (e.g. `OBJ, PLACE, TIME`), then press **Set**.
   You can also share a preset link: `…/LabelNER/?labels=OBJ,PLACE,TIME`
2. Load a file (CSV, TSV, JSON, JSONL or TXT).
3. Click a word, extend the selection by clicking neighbouring words (or Shift+click), then press the label's number key or click the label.
4. Export JSON or CSV.

## Keyboard

| Key | Action |
| --- | --- |
| `1`–`9` | Apply that label to the selection. With nothing selected, it makes the label ready to apply |
| `Enter` | Apply the ready label to the selection |
| `Esc` | Clear the selection |
| `←` / `→` | Previous / next record |
| `Ctrl`/`⌘` + `Z` | Undo |

Click a tagged span to remove it.

## Input formats

- **CSV / TSV**: needs a header row. The text column is detected from common names (`text`, `sentence`, `utterance`, `transcript`, …), and you can change it from the dropdown after loading. A one-column file without a header is treated as one sentence per row, commas included. If the first line has no recognised column name and could be a sentence, the page offers **Read line by line**. Cells beyond the header are kept in `extra_fields`.
- **JSON / JSONL**: a list of objects (or strings). The same column detection applies.
- **TXT**: one sentence per line.

Existing annotations (optional) are read from a column/field named `spans`, `entities`, `labels`, `annotations` or `ner`, in any of these shapes:

```json
[["new york", "PLACE"], ["8 pm", "TIME"]]
[[17, 25, "PLACE"]]
[{"text": "new york", "label": "PLACE"}]
[{"start": 17, "end": 25, "label": "PLACE"}]
```

Labels found in the file but missing from your list are added automatically. Matching ignores case, so `time` and `TIME` count as the same label. Entities that can't be found in the text are flagged in yellow and kept in the export as `unmatched_entities`, so nothing is dropped silently.

Values that are not readable entity lists (for example a `labels` column holding intents, or Python-style lists such as `[('john', 'PER')]`) are never discarded. A column with another name is left untouched; `entities`, `spans` and `unmatched_entities` are copied to `<name>_original` before being rewritten.

## Output

Every original field or column is kept. Each record gets:

```json
{
  "entities": [["red cup", "OBJ"], ["tomorrow at 5 pm", "TIME"]],
  "spans": [
    {"start": 8,  "end": 15, "text": "red cup",          "label": "OBJ"},
    {"start": 37, "end": 53, "text": "tomorrow at 5 pm", "label": "TIME"}
  ]
}
```

`start`/`end` are character offsets into the text (end-exclusive). In CSV exports these fields are JSON strings.

## Notes

- Spans are whole words (whitespace-separated tokens). Loaded offsets that cut through a word are widened to the whole word, with a warning. Trailing punctuation (including `।` and `॥`) is trimmed from exported spans, except the final dot of abbreviations such as `a.m.`.
- Autosave uses `localStorage`. Very large files may not fit, and the page warns you if so. Export regularly either way.
