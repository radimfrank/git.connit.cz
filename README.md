# git.connit.cz – testovací verze nového webu Connit

Statický vícestránkový web (HTML + CSS) pro GitHub Pages, bez sestavování a bez cookies.

## Nasazení
1. Na GitHubu vytvořte veřejný repozitář a nahrajte do jeho kořene obsah této složky.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. V DNS domény connit.cz přidejte záznam `CNAME git → radimfrank.github.io.`
4. V Settings → Pages ověřte doménu git.connit.cz a zapněte Enforce HTTPS.

## Před ostrým spuštěním
Odstraňte `noindex` v `index.html`, upravte `robots.txt` a `CNAME`
a vyřešte stránky o přístupnosti a ochraně údajů (zatím odkazují na starý web).

Fotka a písmo patří do `assets/` (hero.jpg, jost-400/600/700.woff2). Bez nich se použije náhradní vzhled.
