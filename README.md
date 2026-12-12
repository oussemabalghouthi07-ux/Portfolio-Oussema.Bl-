# Portfolio — Oussema Balghouthi

Site statique (HTML + CSS + JavaScript, sans framework). Double-cliquez sur `index.html` pour l'ouvrir.

## Structure
```
index.html                 contenu de la page (SEO, sections)
404.html                   page affichée si une adresse n'existe pas (GitHub Pages l'utilise automatiquement)
css/style.css              styles (variables de couleur en haut)
js/main.js                 animations + SITE_CONFIG (liens à remplir)
assets/cv/                 CV en PDF
assets/images/             portrait, certificat, projets, favicon, og-cover
```

## Où placer vos fichiers
| Élément | Emplacement |
|---|---|
| CV PDF final | `assets/cv/Oussema-Balghouthi-CV.pdf` (remplacez le fichier existant, généré à partir de l'image de votre CV : le téléphone y apparaît encore en « XX XXX XXX ») |
| Captures des projets (~1280×800) | `assets/images/projects/gym-powerfit.webp`, `smart-prix.webp`, `cybersecurite.webp` (jpg/png possible : changez l'extension dans `index.html`) |
| Image du certificat | `assets/images/certificates/linux-unhatched.webp` |
| Photo | `assets/images/oussema-cutout.webp` |

## Liens GitHub / Live Demo (aucune URL inventée)
Ouvrez `js/main.js` et remplissez `SITE_CONFIG` en haut du fichier :
```js
projects: { 'gym-powerfit': { demo: 'https://…', code: 'https://github.com/…' }, … }
certificate: { badge: 'https://…' }   // lien du badge
formEndpoint: ''                       // voir ci-dessous
```
Tant qu'un lien est vide, le bouton reste grisé « bientôt ». Le bouton LinkedIn pointe vers `VOTRE-PROFIL` : remplacez-le dans `index.html` par votre vrai lien (2 endroits). GitHub est déjà réglé sur https://github.com/OussemaBl-.

## Autres modifications
- Technologies d'un projet : balises `<li>` dans `<ul class="tech">` de la carte projet.
- Niveau d'une compétence : attribut `data-level="60"` (les % fournis sont des estimations : corrigez-les).
- Formulaire : envoi via FormSubmit (`formEndpoint`). **Activation obligatoire** : après le 1er message envoyé depuis le site en ligne, FormSubmit envoie un e-mail de confirmation à votre boîte (vérifiez aussi les spams) : cliquez sur « Activate ». Ensuite chaque message arrive dans votre boîte. Ne fonctionne pas depuis un fichier ouvert en local ni dans l'aperçu : seulement sur le site publié. Si `formEndpoint` est vide, il valide les champs puis ouvre votre messagerie (mailto) et l'indique clairement. Avec un service (Formspree, etc.), mettez son URL dans `formEndpoint` (non testé ici).
- SEO : dans `<head>` de `index.html`, décommentez `og:url`, `og:image`, `canonical` et remplacez `VOTRE-DOMAINE` par votre vrai domaine.
- Couleur : variables `--accent` / `--accent-soft` (clair et sombre) en haut de `css/style.css` (violet actuellement).

## Mise en ligne
GitHub Pages, Netlify ou Vercel : envoyez tout le dossier tel quel.

## Chiffres clés (section À propos)
Les 4 cartes sont dans `index.html` (`<ul class="stats">`) : année d'études, nombre de certifications, de langues et de langages. Modifiez-les quand ils changent.

## Bouton thème clair / sombre
Le bouton lune/soleil de la barre bascule le thème (il ne mémorise pas le choix). Pour le retirer, supprimez le bloc `theme-toggle` dans `index.html`.
