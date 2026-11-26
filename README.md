# eskuvo — átirányító oldal

Ez a repository a **https://kocsanyakos.github.io/eskuvo/** rövid címet szolgálja ki GitHub Pages-en.
Minden látogatót azonnal átirányít Réka & Ákos esküvői meghívójára:
**https://reka-akos-eskuvo-2027.web.app/**

- Az URL-paramétereket (pl. `?vendeg=...`) és a horgonyt (pl. `#fotok`) továbbviszi.
- Az alútvonalakat (pl. `/eskuvo/valami`) a `404.html` szintén a meghívóra irányítja.
- A statikus OpenGraph meta tagek miatt a Messenger / Facebook / stb. előnézeti kártyán
  a `kocsanyakos.github.io/eskuvo` cím jelenik meg, a meghívó borítóképével.
- JavaScript nélkül `<noscript>` meta-refresh és egy „Meghívó megnyitása” gomb a tartalék.

Nincs build lépés és nincs függőség — csak statikus fájlok (`index.html`, `404.html`, `favicon.svg`).

## GitHub Pages beállítás

Settings → Pages → Source: **Deploy from a branch**, Branch: `main` / `(root)`.

## Domainváltás (saját `.com` domain élesítésekor)

Az `index.html` **és** a `404.html` fájlban (a kettő tartalma azonos) írd át a régi címet
(`https://reka-akos-eskuvo-2027.web.app/`) az új domainre. Három helyen szerepel:

1. a `TARGET_BASE_URL` konstans a `<script>` blokk elején — ez vezérli az átirányítást;
2. a `<noscript>` meta-refresh `url=` értéke;
3. a „Meghívó megnyitása” gomb `href` értéke.

Gyors csere PowerShellben (a repository gyökerében):

```powershell
'index.html','404.html' | ForEach-Object { (Get-Content $_ -Raw -Encoding UTF8) -replace 'https://reka-akos-eskuvo-2027\.web\.app/', 'https://UJ-DOMAIN.com/' | Set-Content $_ -Encoding UTF8 -NoNewline }
```

Az `og:image` is a régi domainre mutat — ha a kép az új domainen is elérhető, azt is cserélheted
(a fenti parancs ezt is átírja). Ezután `git commit` + `git push`, és pár percen belül él.
