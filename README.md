# Bandine POS Website

Static landing page for Bandine POS.

## Local preview

Open `index.html` directly in a browser, or run:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Download setup

Place `BandinePOS.exe` in the repository root before publishing. For production,
prefer hosting the installer in a GitHub Release and replacing the download link
in `index.html` with the release asset URL.
