# huburl/hub, page d'accueil (`huburl.github.io/hub`)

**huburl/hub** est la porte d'entrée de la famille **huburl** : une page statique qui propose
simplement les liens vers les trois outils —
[`manage`](https://github.com/huburl/manage) (liens courts, QR codes, pages de liens),
[`one`](https://github.com/huburl/one) (mots de passe à usage unique) et
[`paste`](https://github.com/huburl/paste) (pastebin).

Rien de plus : pas de compte, pas d'accès à Firebase. Cette page ne fait que rediriger — elle
peut donc aussi être servie en dehors de GitHub Pages sans aucune configuration.

## Structure

```
hub/
├── index.html         # page unique : trois cartes-liens vers manage, one, paste
├── manifest.webmanifest
├── sw.js              # service worker : met cette page en cache (installation PWA, hors ligne)
├── css/
│   └── style.css      # reprend la palette et les composants de base de la famille huburl
└── icons/
```

## Mise en place

Créez le dépôt **`hub`** dans l'organisation `huburl`, poussez ce dossier, puis *Settings →
Pages → Deploy from a branch → `main` / `(root)`*. Vérifiez que
`https://huburl.github.io/hub/` affiche la page et que les trois liens pointent bien vers
`manage`, `one` et `paste`.

## Lancer en local

```
npx serve .        # puis http://localhost:3000/
```
