# Leçons cumulées — Carboniq

---

### [2026-03-31] Leçon : Supabase free tier se met en pause
Contexte : L'app affichait "Application Error" — la DB Supabase ne répondait plus
Erreur : On a cherché un problème de code alors que c'était l'infra (DB en pause)
Règle : Toujours vérifier la connectivité Supabase en premier si l'app crash en prod. Envisager UptimeRobot pour garder la DB éveillée.

### [2026-03-31] Leçon : connection_limit=1 obligatoire pour Vercel + Supabase
Contexte : Prisma timeout "Timed out fetching a new connection from the connection pool"
Erreur : DATABASE_URL sans `&connection_limit=1` saturait le pool de connexions
Règle : Toujours ajouter `?pgbouncer=true&connection_limit=1` à la DATABASE_URL en serverless (Vercel).

### [2026-03-31] Leçon : Scripts Prisma locaux ne touchent pas la DB prod
Contexte : On a modifié le plan Shop via un script Node local, mais ça n'a pas changé en prod
Erreur : Le .env local pointe vers une DB différente de Supabase prod
Règle : Pour modifier la DB prod, utiliser le SQL Editor de Supabase directement. Ne jamais supposer que le script local touche la prod.

### [2026-03-31] Leçon : Shopify teste /webhooks pour la vérification HMAC
Contexte : La vérification "Signatures HMAC" échouait avec un 404
Erreur : Les webhooks étaient sur /webhooks/products/create etc., mais Shopify teste /webhooks directement
Règle : Toujours créer une route catch-all /webhooks qui utilise authenticate.webhook() pour satisfaire le test HMAC de Shopify.

### [2026-03-31] Leçon : Vercel doit être connecté au bon repo GitHub
Contexte : Les commits étaient pushés sur carboniq-carbon/carboniq mais Vercel surveillait SezerPro/carboniq
Erreur : Les redéploiements Vercel restaient sur un ancien commit
Règle : Vérifier que Vercel pointe vers le bon repo GitHub. Si on change de repo, reconnecter Vercel.

### [2026-03-31 → mis à jour 2026-05-11] Leçon : Billing API + boutique dev — flag `test` obligatoire
Contexte : Impossible d'upgrader le plan via l'app sur la boutique de développement
Erreur initiale : On envoyait `test: false` à `appSubscriptionCreate` parce que `process.env.NODE_ENV === "production"` côté Vercel — Shopify rejette les charges réelles sur les dev stores. On contournait en modifiant la DB à la main.
Résolution (commit 9fd96e8) : Détecter le type de boutique via GraphQL (`shop.plan.partnerDevelopment`) et passer `test: true` automatiquement pour les Partner Dev Stores, indépendamment de NODE_ENV.
Règle : Le flag `test` de `appSubscriptionCreate` doit dépendre du **type de boutique** (dev vs prod), jamais de NODE_ENV. Helper `isDevelopmentStore()` dans `billing.server.ts`.

### [2026-03-31] Leçon : Screenshots Shopify App Store = exactement 1600x900
Contexte : Les captures d'écran ne se chargeaient pas dans le formulaire
Erreur : Dimensions incorrectes (1615x892 au lieu de 1600x900)
Règle : Shopify est strict sur les dimensions. Toujours vérifier et recadrer à exactement 1600x900 px avant upload.

### [2026-12-05] Leçon : ne jamais citer un domaine qui n'appartient pas au projet
Contexte : En préparant la déclaration `[network_access]` exigée par Shopify, l'inventaire des hôtes a révélé `carboniq.app` (lien « Propulsé par » du bloc thank_you, adresse security@ de /security-policy) et `app.carboniq.dev` (repli des URL de vérification des certificats). Aucun domaine n'a jamais été acheté pour Carboniq : carboniq.app appartient à un tiers.
Erreur : Les clients des marchands étaient envoyés vers un site tiers (en panne au 2026-12-05), et un signalement de faille serait parti chez le propriétaire de carboniq.app.
Règle : Ne jamais écrire un domaine non possédé dans le code, les e-mails ou la fiche App Store. Utiliser carboniq-sigma.vercel.app, apps.shopify.com/carboniq ou carboncommerce@outlook.com, et ne déclarer dans `[network_access]` que des hôtes réellement utilisés.
