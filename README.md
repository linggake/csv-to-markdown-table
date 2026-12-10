# csv-to-markdown-table

A tiny, dependency-free web tool that turns CSV data into a copy-ready
Markdown table, with a live preview.

## Features

- Paste CSV or drag & drop a `.csv` file
- Handles quoted fields, embedded commas, and newlines inside quotes
- Column alignment: left, center, or right
- Optional header row (first row as header, or all rows as data)
- Live table preview
- Copy Markdown to clipboard, or download it as `table.md`

## Usage

Open `index.html` in any browser — no build step, no server, no
dependencies. Paste your CSV, click **Convert**, then copy or download
the result.

Example input:

```csv
name,age,city
Ada,36,London
Grace,28,"New York, NY"
```

Example output:

```markdown
| name  | age | city         |
| :---- | :-- | :----------- |
| Ada   | 36  | London       |
| Grace | 28  | New York, NY |
```

## License

MIT
