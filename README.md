# test.connit.cz – testovací verze nového webu Connit

Statický vícestránkový web (HTML + CSS) pro GitHub Pages, bez sestavování a bez cookies.

## Nasazení
1. Na GitHubu vytvořte veřejný repozitář a nahrajte do jeho kořene obsah této složky.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. V DNS domény connit.cz přidejte záznam `CNAME test → radimfrank.github.io.`
4. V Settings → Pages ověřte doménu test.connit.cz a zapněte Enforce HTTPS.

## Před ostrým spuštěním
Odstraňte `noindex` ve všech `.html` souborech, upravte `robots.txt` a `CNAME`
a nechte zkontrolovat text o ochraně osobních údajů.

Fotka a písmo jsou v `assets/` (portret.jpg, jost-400/600/700.woff2).
