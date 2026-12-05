# Plan — session du 2026-12-05

## Objectif
Déclarer les accès réseau de l'appli sur la boutique en ligne (`[network_access]`), exigés par Shopify
au 2026-12-08, et retirer du code les domaines qui n'appartiennent pas au projet (`carboniq.app`,
`carboniq.dev` — aucun domaine n'a été acheté pour Carboniq).

## Étapes
1. [x] `shopify.app.toml` : `[network_access]` avec `allowed_sources` = fonts.googleapis.com + fonts.gstatic.com
       (inventaire fait : seuls les blocs carbon_badge et offset_checkout chargent une ressource externe,
       Google Fonts ; les appels `/apps/carboniq/...` passent par l'App Proxy, sur le domaine de la boutique ;
       les pages HTML du proxy ne chargent rien d'externe)
2. [x] `thank_you.liquid` : lien « Propulsé par » → fiche App Store `https://apps.shopify.com/carboniq`
3. [x] `security-policy.ts` : `security@carboniq.app` → `carboncommerce@outlook.com` (adresse de la page privacy)
4. [x] `generator.server.ts` + `pdf.server.ts` : retirer le repli `app.carboniq.dev` des URL de vérification
       (code mort : `CarbonOffset.shop` et `Shop.shopDomain` sont obligatoires en base)
5. [x] `npx prisma generate && npm run typecheck && npm run lint && npm run build` + `npm test` (13/13)
6. [x] `shopify app config validate` puis `shopify app deploy --allow-updates` → version **carboniq-6** publiée
       (paquet envoyé vérifié : lien App Store + appel via l'App Proxy)
7. [x] Commit + push sur `main` → redéploiement Vercel de production, vérifier `/security-policy`

## Découvert en cours de route
- La version active avant ce déploiement était **carboniq-5 du 2026-05-03** : la config et la vitrine de
  9fd96e8 / 316bf09 (mai) n'avaient jamais été publiées. carboniq-6 les publie aussi : webhooks RGPD vers
  leurs routes dédiées (au lieu du catch-all `/webhooks`), abonnement `orders/create` retiré, style de
  badge imposé par le serveur (plan Free = Pill), bloc de remerciement passé par l'App Proxy.
- `[access.protected_customer_data]` (ajouté en mai, jamais déployé) transformé en commentaire : cette
  section n'existe pas dans le schéma de config (`[access]` = `[access.admin]` seulement) et son contenu
  contredisait les niveaux Shopify (email + nom = niveau 2). Les données protégées se déclarent dans le
  Dev Dashboard.
- La CLI Shopify n'était pas installée pour ce projet : utiliser `npx @shopify/cli@latest`.

## Risques / dépendances
- La branche `fix/supabase-rls-public-schema` (1429df0, 2026-08-08) n'est PAS fusionnée dans `main`.
  Ce travail part de `main` (54d207a = production Vercel) et ne touche aucun de ses fichiers, sauf
  `tasks/lessons.md` (ajout en fin de fichier, sans chevauchement avec son insertion).
- Commit signé `Zerse <sezer.dogan.pro@gmail.com>` : la config locale du dépôt porte une autre adresse,
  et Vercel bloque les déploiements d'un auteur inconnu.
- `shopify app deploy` publie aussi la config actuelle du toml : la diff affichée par la CLI doit se
  limiter à `network_access` et à l'extension.

## Critères de succès
- Nouvelle version Shopify publiée avec `[network_access]`
- Déploiement Vercel de production READY sur le nouveau commit
- `/security-policy` affiche `carboncommerce@outlook.com`
