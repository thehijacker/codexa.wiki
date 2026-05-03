# Dictionary Lookup

Codexa supports local dictionary lookups using StarDict format dictionaries, available directly while reading.

## Supported Formats

- `.ifo`
- `.idx`
- `.dict`
- `.dict.dz`

## Installing Dictionaries

Place your StarDict dictionary files in the `dictionaries/` folder inside your data directory:

```bash
data/
└── dictionaries/
├── my-dictionary.ifo
├── my-dictionary.idx
└── my-dictionary.dict
```
If you use more than one dictionary you can organize them is subfolder:

```bash
data/
└── dictionaries/en-en
├── en-en.ifo
├── en-en.idx
└── en-en.dict
└── dictionaries/en-sl
├── en-sl.ifo
├── en-sl.idx
└── en-sl.dict
```


## Enabling Dictionaries in the Reader

1. Open any book in the reader
2. Go to **Reader → Settings → Dictionaries**
3. Enable and reorder your installed dictionaries as preferred

Once enabled, tap or select any word while reading to look it up.