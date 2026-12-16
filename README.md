# BWA : page d'accueil de création de compte (aperçu Convtek)

Aperçu de travail de la nouvelle page d'accueil de bw-auto.fr, partagé avec le client pendant la construction.
Page en `noindex`, robots.txt bloquant, tracker coupé. Les visuels de l'outil sont de vraies captures de l'appli BWA (compte de démonstration), numéros, villes, noms et photos des vendeurs remplacés ou floutés avant capture. Seule la page de suivi côté vendeur reste une maquette avec des données fictives.
Les boutons mènent aux vraies pages de l'appli : https://bw-auto.fr/inscription et https://bw-auto.fr/connexion.
Le calendrier de la section contact (et la fenêtre des liens « Arthur ») est le vrai Calendly d'Arthur : une réservation faite sur l'aperçu crée un vrai rendez-vous.

URL : https://convtek.github.io/lp-bw-auto/
Version B de la section « Prêt en 3 étapes » (Arthur appelle après l'inscription) : https://convtek.github.io/lp-bw-auto/?etapes=b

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
