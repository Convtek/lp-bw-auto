# BWA : page d'accueil de création de compte (aperçu Convtek)

Aperçu de travail de la nouvelle page d'accueil de bw-auto.fr, partagé avec le client pendant la construction.
Page en `noindex`, robots.txt bloquant, tracker coupé. Les visuels de l'outil sont de vraies captures de l'appli BWA (compte de démonstration), numéros, villes, noms et photos des vendeurs remplacés ou floutés avant capture. La section de suivi après mandat n'a plus de visuel (pas de page de suivi réelle à capturer sur le compte de démonstration).
L'inscription se fait en rendez-vous avec Arthur : tous les boutons « Je demande une démo » ouvrent son vrai Calendly, comme le calendrier de la section d'inscription. Une réservation faite sur l'aperçu crée un vrai rendez-vous.
« Se connecter » mène à la vraie page de l'appli : https://bw-auto.fr/connexion.

URL : https://convtek.github.io/lp-bw-auto/

## Republier après une modification

Depuis `05-Exports/bw-auto-lead-mandataire` :

```
VITE_PREVIEW=true npx vite build --base ./ --outDir dist-preview --emptyOutDir
```

puis copier le contenu de `dist-preview/` ici (sans écraser `README.md`, `.nojekyll`, `robots.txt` ni `images/og-image.png`),
et dans `index.html` remplacer `https://bw-auto.fr/` par `https://convtek.github.io/lp-bw-auto/` pour
`canonical` et `og:url`, et pointer `og:image` sur `https://convtek.github.io/lp-bw-auto/images/og-image.png`.

Ensuite commit et push sur `main` avec le compte GitHub Convtek.

Ne jamais publier ici un build sans `VITE_PREVIEW=true` : le tracker enverrait des événements.
