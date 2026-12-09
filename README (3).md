# Chez Brïm - site vitrine (fichier unique)

`index.html` est le site complet : textes, menu, styles, scripts et photos sont tous dans ce seul fichier. Il n'y a aucun dossier d'images à envoyer avec.

Pour l'essayer tout de suite : double-cliquez sur `index.html`, il s'ouvre dans le navigateur.

## Obtenir un lien pour vos visiteurs

### Option 1 : Netlify (le plus rapide, gratuit)

1. Créez un dossier sur votre appareil et mettez-y `index.html`.
2. Allez sur https://app.netlify.com/drop et glissez le dossier dans la page.
3. Netlify vous donne tout de suite un lien (de la forme `https://nom-aleatoire.netlify.app`).
4. Créez un compte gratuit Netlify pour garder le site en ligne et choisir un nom plus joli.

### Option 2 : GitHub Pages (gratuit)

1. Sur github.com, créez un dépôt **public** (New repository).
2. Cliquez sur **uploading an existing file**, glissez `index.html`, puis **Commit changes**.
3. Allez dans **Settings**, puis **Pages**. Choisissez la branche `main` et le dossier `/ (root)`, puis **Save**.
4. Après une à deux minutes, le site est en ligne à l'adresse `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/`.

## Modifier le contenu

Ouvrez `index.html` avec un éditeur de texte (Bloc-notes, VS Code) et cherchez avec Ctrl + F :

- `WA_NUMBER` : numéro WhatsApp, au format international sans `+` ni espaces (actuellement `22892030229`)
- `var MENU` : le menu et les prix, une ligne par article
- `var DISHES` : les plats mis en avant
- `var SOCIALS` : les liens Facebook, Instagram et TikTok
- `+228 92 03 02 29` : le numéro affiché dans la section « Une faim de loup ? »

Les photos sont enregistrées dans la ligne `var IMGS`. Pour les changer plus facilement, utilisez la version en dossier (`chez-brim-site.zip`).
