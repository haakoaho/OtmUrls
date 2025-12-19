# Forms links site

Simple static page that loads `urls.json` and shows clickable links to forms.

Files added:

- [index.html](index.html)
- [urls.json](urls.json)
- [styles.css](styles.css)

Open locally:

Direct (double-click): open `index.html` in your browser. Some browsers restrict `fetch` from file://; use an HTTP server if links don't load.

Quick local HTTP server (recommended):

Windows PowerShell:

```powershell
cd "c:\Users\hakon\Documents\GitHub\OtmUrls"
py -m http.server 8000
# then open http://localhost:8000 in your browser
```

Or with Node (if installed):

```bash
npx http-server -c-1 . -p 8000
```
