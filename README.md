# mrlouix.github.io

Page d'accueil de `https://mrlouix.github.io/` (Louis Punchline) : la liste de mes applications
et de mes projets publics.

Chaque application garde son propre site dans son dépôt (par exemple
`https://mrlouix.github.io/FamilyPlanner/`). Cette page sert de point d'entrée
commun et porte les balises de vérification Google Search Console du domaine.

## Fichiers

- `index.html` : la page en français (`https://mrlouix.github.io/`)
- `en/index.html` : la page en anglais (`https://mrlouix.github.io/en/`)
- `style.css` : le style commun aux deux pages
- `404.html` : la page « introuvable » de tout le domaine, en français et en anglais

## Ajouter une application

Faire la modification dans les deux pages, `index.html` et `en/index.html`.

Une application avec un site : dans `index.html`, copier le bloc modèle en commentaire dans la liste
`<ul class="apps">`, puis remplacer le nom, la phrase et les liens.
Un autre dépôt public : copier une carte de la liste `<ul class="repos">`.

## Ajouter une vérification Google

Ajouter une ligne dans le `<head>` de `index.html`, à côté de celle qui existe :

```html
<meta name="google-site-verification" content="...">
```

Plusieurs balises peuvent coexister. Ne pas supprimer une balise déjà validée :
Google revérifie régulièrement et retirerait la propriété.

## Publication

GitHub Pages : Settings → Pages → Deploy from a branch → `main`, dossier `/ (root)`.
