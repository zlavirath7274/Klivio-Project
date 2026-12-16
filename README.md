# Klivio : intégration web

Klivio est une plateforme de formations en développement personnel. Ce projet transforme sa maquette (version ordinateur et version mobile) en site web.

Le site existe en deux versions, avec exactement la même structure HTML :

- Maquette 1 : la maquette reproduite à l'identique, en HTML et CSS sans framework.
- Maquette 2 : la même page, refaite à ma façon avec Tailwind CSS (couleurs et images libres).

Projet W-INT-100 de première année à Epitech.

## Sommaire

- [Liens](#liens)
- [Langages et technologies](#langages-et-technologies)
- [Contexte et démarche](#contexte-et-démarche)
- [Accessibilité et référencement](#accessibilité-et-référencement)
- [Responsive](#responsive)
- [Difficultés rencontrées](#difficultés-rencontrées)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Lancer le projet](#lancer-le-projet)
- [Sources des photos](#sources-des-photos)

## Liens

| Page | Adresse |
|---|---|
| Accueil (choix de la version) | https://ideal-enigma-7z6r2m2.pages.github.io/ |
| Maquette 1 | https://ideal-enigma-7z6r2m2.pages.github.io/maquette-one/html/index.html |
| Maquette 2 | https://ideal-enigma-7z6r2m2.pages.github.io/maquette-two/html/index.html |

Le site est publié avec GitHub Pages en accès privé. Pour l'ouvrir, il faut être connecté à GitHub avec un compte de l'organisation Epitech.

## Langages et technologies

| Outil | Utilisé pour |
|---|---|
| HTML5 | la structure des pages, avec des balises sémantiques |
| CSS3 | toute la maquette 1 (variables, Flexbox, Grid, media queries) |
| Tailwind CSS 4.3.5 | la maquette 2, compilée avec le CLI autonome de Tailwind (sans npm) |
| Google Fonts | la police Montserrat |
| Git et GitHub Pages | le suivi du code et la mise en ligne |

## Contexte et démarche

Un intégrateur web transforme une maquette en vrai site, fidèle au design. Le projet se fait en deux temps.

### 1. Reproduire la maquette (maquette 1)

J'ai commencé par le HTML seul, section par section : header, accueil, formations populaires, formations récentes, avis, avantages, devenir formateur, à propos, contact, footer. Pour chaque bloc, j'ai choisi la balise qui correspond au sens du contenu : `header`, `nav`, `main`, `section`, `article`, `address`, `footer`.

Ensuite le CSS :

- Je suis parti du mobile, puis j'ai ajouté la version ordinateur avec une media query à 1024 px.
- Les couleurs, les marges et les tailles sont relevées sur la maquette et rangées dans des variables CSS.
- Le header reste en haut de l'écran pendant le défilement.
- Sur mobile, le menu s'ouvre avec un bouton burger. Il utilise l'attribut HTML `popover`, donc il n'y a pas de JavaScript.

Les fautes de frappe des textes de la maquette (« écessaire », « ducation », « pportunités ») sont laissées telles quelles, parce que la consigne est de reproduire la maquette sans modification.

### 2. Personnaliser avec Tailwind (maquette 2)

La contrainte est de garder le même HTML que la maquette 1 : mêmes balises, mêmes textes, même ordre. Seules les classes, les images et leur texte alternatif changent.

- Ma palette est définie dans `input.css` : violet prune, ambre, bleu ciel, sable. Elle reste lisible pour les personnes daltoniennes, et chaque texte a un contraste d'au moins 4,5 avec son fond.
- Les photos viennent de StockSnap, sous licence CC0 (domaine public). La liste est dans [Sources des photos](#sources-des-photos).
- Le menu burger s'ouvre et se ferme avec un fondu de 0,4 s. Le fondu est désactivé pour les personnes qui demandent moins d'animations à leur système.
- Quelques réglages du header et du footer sont écrits en CSS simple dans `input.css`, pour ne pas toucher au HTML.

## Accessibilité et référencement

- Toute la page se parcourt au clavier avec la touche `Tab`, et l'élément actif a un contour visible.
- Chaque image a un texte `alt`, et chaque champ de formulaire a un `label`.
- Il y a un seul `h1` par page, et les titres se suivent dans l'ordre (`h1`, puis `h2`, puis `h3`).
- Chaque page déclare sa langue (`lang="fr"`) et a un `title` et une `meta description`.
- Les trois pages (accueil, maquette 1 et maquette 2) passent le [validateur W3C](https://validator.w3.org/) sans erreur ni avertissement.

## Responsive

| Largeur d'écran | Maquette 1 (CSS) | Maquette 2 (Tailwind) |
|---|---|---|
| moins de 640 px (téléphone) | version mobile, menu burger | version mobile, menu burger, cartes sur une colonne |
| de 640 à 1023 px (tablette) | version mobile | cartes sur deux colonnes (`sm:`) |
| 1024 px et plus (ordinateur) | version ordinateur, menu en ligne | version ordinateur, cartes sur quatre colonnes (`lg:`) |
| 1280 px et plus | marges qui s'élargissent avec l'écran | barre de recherche plus large (`xl:`) |

## Difficultés rencontrées

### Le header cachait le titre des sections

Le header reste en haut de l'écran. Après un clic sur un lien du menu, le titre de la section se retrouvait caché dessous.

Solution : `scroll-padding-top` sur `html`, de la hauteur du header. La page s'arrête juste en dessous.

### Le header se chevauchait juste au-dessus de 1024 px

Sur les petits écrans d'ordinateur, le lien « Les formations », la barre de recherche et « Connexion » se chevauchaient.

Solution : une media query limitée à cette plage. De 1024 à 1199 px, l'espace avant le lien est réduit (maquette 1). De 1024 à 1279 px, la barre de recherche est plus étroite (maquette 2).

### Animer un menu `popover`

Un `popover` passe de caché à affiché d'un coup, ce qui coupe la transition.

Solution : `@starting-style` pour l'état de départ, et `transition-behavior: allow-discrete` pour attendre la fin du fondu avant de cacher le menu. Dans Tailwind, ce sont les classes `starting:` et `transition-discrete`.

### Ajuster la maquette 2 sans toucher au HTML

Le HTML doit rester identique à la maquette 1, même pour régler le header et le footer.

Solution : quelques règles CSS écrites hors des couches de Tailwind dans `input.css`. Elles passent avant les classes utilitaires.

### Tailwind 4 n'utilise plus `tailwind.config.js`

Beaucoup de tutoriels configurent Tailwind avec ce fichier, qui ne sert plus dans la version 4.

Solution : les couleurs et la police sont déclarées dans `input.css`, dans un bloc `@theme`.

## Organisation du dépôt

```
index.html              page d'accueil : choix entre les deux versions
maquette-one/
  html/index.html       maquette 1
  css/index.css         CSS écrit à la main
maquette-two/
  html/index.html       maquette 2 (même HTML que la maquette 1)
  css/input.css         ma config Tailwind (couleurs, réglages)
  css/index.css         CSS généré par Tailwind
images/                 images et icônes des deux versions
```

## Lancer le projet

Le site se consulte sans rien installer. Il suffit d'ouvrir `index.html` dans un navigateur (ou avec l'extension Live Server de VS Code), ou de passer par les [liens GitHub Pages](#liens).

Pour modifier la maquette 2, il faut recompiler son CSS après chaque changement. J'utilise le CLI autonome de Tailwind : un seul fichier, sans Node ni npm.

1. Télécharger le CLI une fois, à la racine du dépôt (il est ignoré par git) :

```bash
curl -sLo tailwindcss https://github.com/tailwindlabs/tailwindcss/releases/download/v4.3.5/tailwindcss-linux-x64
chmod +x tailwindcss
```

2. Compiler :

```bash
./tailwindcss -i maquette-two/css/input.css -o maquette-two/css/index.css
```

Sur Windows ou macOS, prendre le fichier qui correspond au système sur la [page des versions de Tailwind](https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5).

## Sources des photos

Les photos de la maquette 2 viennent de [StockSnap](https://stocksnap.io), sous licence CC0 (domaine public : utilisation libre, même commerciale, sans obligation de citer l'auteur). Je les ai trouvées avec [Openverse](https://openverse.org) et redimensionnées (640 ou 960 px de large) pour que la page reste légère.

| Fichier | Page d'origine |
|---|---|
| banniere.jpg | https://stocksnap.io/photo/woman-working-HIOJW30YKD |
| parler-en-public.jpg | https://stocksnap.io/photo/business-team-W6PNBNYHM6 |
| gerer-le-stress.jpg | https://stocksnap.io/photo/yoga-meditation-GG3SROJUUS |
| travailler-en-equipe.jpg | https://stocksnap.io/photo/team-meeting-VQXYE2ZEHC |
| gerer-son-temps.jpg | https://stocksnap.io/photo/clock-time-72R81VRMM0 |
| mieux-communiquer.jpg | https://stocksnap.io/photo/business-meeting-SKBXLJOILI |
| maitriser-ses-emotions.jpg | https://stocksnap.io/photo/girl-woman-5JA2DJT9G9 |
| resoudre-les-problemes.jpg | https://stocksnap.io/photo/whiteboard-post-itnotes-YR89OQFMT1 |
| leadership-positif.jpg | https://stocksnap.io/photo/business-working-URDSGNSKMP |
| avantages.jpg | https://stocksnap.io/photo/woman-laptop-C7ARZC9TPU |
| formateur.jpg | https://stocksnap.io/photo/working-laptop-7FQSNWO04W |
