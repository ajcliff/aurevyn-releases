# AUREVYN Desktop releases

Public download point for the AUREVYN Windows desktop app.

- **Download the latest installer:** https://github.com/ajcliff/aurevyn-releases/releases/latest/download/AUREVYN-Setup.exe
- All versions: see the **Releases** tab.

## How updates work
The installed app checks this repository for a newer version shortly after it starts and every four hours. When one is found it downloads it and offers a restart. Updating the website itself needs no new release, because the app loads the live site.

## For maintainers
Releases are produced from the `desktop/` folder of the private application repository with `npm run release`. Each release must have a higher version number than the previous one, and must include `AUREVYN-Setup.exe`, its `.blockmap` and `latest.yml`. This repository holds no source code.

Support: contact the AUREVYN team through the website.
