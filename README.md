# Bisous

Page unique pour réserver des bisous et des câlins. Les réservations passent par Netlify Forms (aucun serveur, aucun SMTP).

## Mise en ligne

1. Déployer le dossier sur Netlify (`netlify deploy --prod` ou glisser-déposer le dossier sur app.netlify.com).
2. Dans Netlify : **Forms** → activer la détection des formulaires, puis redéployer.
3. **Site configuration → Notifications → Form submission notifications → Email notification** : formulaire `reservation`, adresse de réception.

Les réservations restent aussi consultables dans l'onglet **Forms** de Netlify.

## Licence

[AGPL-3.0](LICENSE) : le code est libre, et toute version modifiée mise en ligne doit aussi publier son code source.
