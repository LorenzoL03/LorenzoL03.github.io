# Il tuo sito

## Da personalizzare
- `hugo.yaml`: nome, bio, indirizzo, social
- `content/cv.md`: il CV
- `content/posts/`: un file .md per ogni articolo (copia `primo-post.md`)

## Anteprima sul tuo computer (facoltativa)
Installa Hugo (almeno 0.158), poi in questa cartella: `hugo server` e apri http://localhost:1313

## Pubblicazione
1. Su GitHub crea un repository pubblico `TUOUTENTE.github.io`.
2. In Settings → Pages scegli come sorgente "GitHub Actions".
3. In questa cartella:

       git init -b main
       git add .
       git commit -m "primo sito"
       git remote add origin https://github.com/TUOUTENTE/TUOUTENTE.github.io.git
       git push -u origin main

La cartella `.github` è nascosta ma necessaria: per questo conviene usare git e non il caricamento dal browser.
Il tema PaperMod (licenza MIT) è già incluso in `themes/`.
