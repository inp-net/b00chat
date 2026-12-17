# b00chat

## Contribuer

Pré-requis : nodejs et pnpm (<https://pnpm.io/installation>)

1. Installer les dépendances avec `pnpm install`.
2. Créer le fichier `.env` avec `cp .env.example .env` et remplir les variables
(`CLIENT_ID`, `CLIENT_SECRET`, `BETTER_AUTH_SECRET`
ce dernier peut être n'importe quoi).
3. Lancer le projet avec `pnpm dev`.

## Overlay OBS

1. Aller sur `https://b00.inpt.fr/?overlay`
2. Mettre ça en CSS personnalisé:

```css
html, body {
    background: transparent !important;
    margin: 30px !important;
    overflow: hidden;
    font-size: 24px !important;
    color-scheme: dark !important;
}
```
