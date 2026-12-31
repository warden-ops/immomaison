# Structure des articles

- Convention : un article = `/questions/<slug>/index.html`. Slug sans année. Pages indexables seulement.
- Gabarit à copier : `premiere-maison-sherbrooke/index.html` (chrome interne : head, polices, header, nav, footer, CTA). Les pages actuelles sous `/questions/` suivent déjà ce chrome.
- Index à mettre à jour : `questions/index.html`, plus le lien d'accueil vers `/questions/`.
- Sitemap : `sitemap.xml`. Ne pas ajouter les pages municipales en noindex.
- `llms.txt` : absent.
- Langue : `html lang="fr-CA"`. L'accueil a `hreflang="fr-CA"` vers lui-même. Pas de chemin `/en/`. Pas de sélecteur de langue.
- Pas de blogue. Pas d'analytics ni de GTM sur les pages internes.
