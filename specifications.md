# App Spec: [note sort]

## What it does
[it sorts your notes by relevant topics so that you can enter all of your notes in one place]

## Stack (fixed — don't change)
- Vue 3, no build step (loaded via CDN `<script>` tag)
- Bootstrap 5 (CDN) for styling
- No backend, no server, no database
- Data: local CSV file, loaded with PapaParse (CDN)
- User-specific data (if any): browser `localStorage` only

## Files (keep to this — no more)
```
index.html      (everything: HTML + Vue app + styles)
data.csv        (if app needs data)
```

## Features
1. [have a text box that when imputted stores the info.]
2. [autimatically sorts the info by relevant topics]
3. [lets you search for information from your notes]

## Data shape (if using CSV)
Columns: `col1, col2, col3`
Example row: `value1, value2, value3`

## User state to remember (if using localStorage)
- ["imputed data"]

## Done when
- [ ] [you can search through]
- [ ] [notes auto sort]
- [ ] App runs by double-clicking `index.html` — no install, no terminal