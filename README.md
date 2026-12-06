# mrlouix.github.io

Page d'accueil de `https://mrlouix.github.io/` : la liste de mes applications.

Chaque application garde son propre site dans son dépôt (par exemple
`https://mrlouix.github.io/FamilyPlanner/`). Cette page sert de point d'entrée
commun et porte les balises de vérification Google Search Console du domaine.

## Ajouter une application

Dans `index.html`, copier le bloc modèle en commentaire dans la liste
`<ul class="apps">`, puis remplacer le nom, la phrase et les liens.

## Ajouter une vérification Google

Ajouter une ligne dans le `<head>` de `index.html`, à côté de celle qui existe :

```html
<meta name="google-site-verification" content="...">
```

Plusieurs balises peuvent coexister. Ne pas supprimer une balise déjà validée :
Google revérifie régulièrement et retirerait la propriété.

## Publication

GitHub Pages : Settings → Pages → Deploy from a branch → `main`, dossier `/ (root)`.
