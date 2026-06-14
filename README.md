# Hancheol Park - GitHub Pages Homepage

Static personal academic homepage for `hancheolp.github.io`.

## Files

```text
.
├── index.html
├── style.css
├── assets/
│   └── CV_Hancheol_Park.pdf
└── papers/
    └── README.md
```

## Deploy

1. Create a GitHub repository named `hancheolp.github.io`.
2. Upload these files to the repository root.
3. Go to **Settings → Pages**.
4. Set the source to the `main` branch and `/root`.
5. Open `https://hancheolp.github.io` after GitHub Pages finishes publishing.

## Update News

Add only 2026 items inside:

```html
<ol class="timeline news-list">
  ...
</ol>
```

The current order is chronological: older to newer.

## Add Publication PDFs

For external PDFs, edit the publication block:

```html
<a href="https://example.com/paper.pdf" target="_blank" rel="noreferrer">PDF</a>
```

For local PDFs, put the file under `papers/` and link like this:

```html
<a href="papers/my-paper.pdf">PDF</a>
```

## Notes

- The design is original and intentionally not copied from the reference site.
- The CV link points to `assets/CV_Hancheol_Park.pdf`.
- No build tools are required.
