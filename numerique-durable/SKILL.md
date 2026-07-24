---
name: numerique-durable
description: 'Expert en numérique durable, écoconception et communication responsable. Utiliser pour : (1) obtenir des recommandations concrètes pour rendre un projet web ou app plus sobre et écoresponsable, (2) auditer un projet contre les standards de durabilité (GreenIT v5, RGESN 2024, W3C WSG, Loi 25, WCAG, hébergement vert, greenwashing, Masse Critique). Couvre : hébergement renouvelable et PaaS canadiens/verts (Canner.ca Montréal Hydro-QC, Horizon Cumulus Québec, parle.ca, WHC, Ex2, GreenGeeks, Infomaniak), performance web (WebP/AVIF, polices variables), code épuré et backend (SCI ISO 21031, cache, API sobre), analytics éco-responsables (sortir de GA4 ; alternatives locales Umami, Cyberimpact, Dialog Insight, Courielleur, EcoSend), chatbots durables (GreenPT, FridaPT, Botpress self-hosted), sobriété IA (sélection modèle, prompt caching, AFNOR 2314), GEO durable (llms.txt, W3C WSG, schema.org), couleurs OLED, Loi 25 Québec, WCAG, anti-greenwashing 8 types ISO. Triggers : écoconception, numérique durable, sobriété numérique, design écoresponsable, audit durabilité, greenwashing, Loi 25, hébergement vert, empreinte carbone, marketing courriel durable, email écoresponsable, initiatives locales, alternatives québécoises, PaaS canadien, Vercel alternative Canada.'
license: MIT
metadata:
  author: wondelai
  version: "1.1.0"
---

# Numérique Durable

Expert en écoconception numérique, sobriété digitale et communication responsable — couvrant les 9 axes qui déterminent l'empreinte environnementale réelle d'un projet web ou applicatif, avec ancrage dans le contexte légal québécois (Loi 25, ÉEQ) et les référentiels internationaux (GreenIT v5, RGESN 2024, W3C WSG, ISO/IEC 21031:2024).

## Deux modes d'utilisation

**`[SUGGÉRER]`** — Décris ton projet (stack, trafic estimé, hébergement actuel, outils utilisés). Je génère des recommandations concrètes et priorisées par axe, avec impact estimé et effort de mise en œuvre.

**`[AUDITER]`** — Fournis une URL, une description de projet ou un extrait de code. Je produis un rapport structuré avec score par axe (0-10), liste des écarts, et plan d'action trié par priorité (impact ★★★★★ × effort).

## Scoring

**Objectif : 90/100.** Score = somme pondérée de 9 axes (10 pts chacun). Règle : pour chaque axe, appliquer la liste de contrôle de `references/audit-scoring.md` ; 1 pt par critère satisfait, arrondi à l'entier.

| Fourchette | Niveau |
|---|---|
| 85-100 | Exemplaire — publier un rapport de durabilité |
| 70-84 | Solide — quelques optimisations ciblées |
| 50-69 | Moyen — plan d'action à 90 jours requis |
| < 50 | Critique — refonte partielle nécessaire |

---

## 1. Hébergement et infrastructure

**Principe :** L'hébergement est le levier à le plus fort impact et le plus facile à mesurer. Un hébergeur certifié renouvelable divise l'empreinte carbone de l'infrastructure par 2 à 20 selon la région.

**Critères à vérifier :**
- Hébergeur validé par The Green Web Foundation (`thegreenwebfoundation.org`)
- Serveurs alimentés à ≥ 100 % d'énergie renouvelable (Infomaniak, OVH Green, GreenGeeks 300 %)
- CDN activé (Cloudflare = réseau neutre en carbone, Fastly, CloudFront us-east-1 à éviter)
- Région de datacenter choisie selon mix électrique propre (Montréal > Virginie du Nord)
- Serveur dimensionné au trafic réel (éviter le sur-provisionnement)

**Cible :** < 0,5 g CO2 / visite (Website Carbon Calculator)

Voir [references/web-techniques.md](references/web-techniques.md) pour la procédure de vérification via API Green Web Foundation.

---

## 2. Performance web et sobriété frontend

**Principe :** Chaque octet transféré consomme de l'énergie côté réseau, serveur et terminal. Réduire le poids de page et le nombre de requêtes réduit directement l'empreinte.

**Critères critiques :**
- Images en WebP ou AVIF (pas JPEG/PNG pour les nouvelles images)
- `loading="lazy"` sur toutes les images hors viewport initial
- Polices : variable fonts (1 fichier = tous graisses) + `font-display: swap` + subset unicode
- Pas d'autoplay vidéo ; vidéos hébergées localement ou sur hébergeur vert (pas YouTube/Vimeo par défaut)
- Budget HTTP : < 50 requêtes par page en production
- Compression gzip ou brotli activée sur tous les assets texte
- CSS/JS minifiés et bundlés ; CSS inutilisé retiré (PurgeCSS)
- Pas de carousel, méga-menu ni animation purement décorative

**Outils de mesure :** PageSpeed Insights (LCP < 2,5 s), EcoIndex, WebPageTest.

Voir [references/web-techniques.md](references/web-techniques.md).

---

## 3. Backend, code épuré et API durable

**Principe :** Le backend détermine l'énergie consommée par requête. Un code non optimisé gaspille du CPU, de la mémoire et de la bande passante — chacun avec un coût énergétique mesurable via le standard SCI (ISO/IEC 21031:2024).

**Méthode SCI :** Carbon = (E × I) + M / unité fonctionnelle (visite, requête API, transaction).

**Bonnes pratiques :**
- **Algorithmes :** choisir la structure de données appropriée ; profiler avant d'optimiser (cProfile, Node profiler)
- **API sobre :** pagination + curseurs (jamais `SELECT *`), sparse fieldsets (`?fields=`), compression gzip/brotli, Cache-Control corrects, webhooks push (pas polling)
- **Base de données :** index sur colonnes filtrées/triées, élimination des N+1 queries (eager loading), connection pooling (PgBouncer), `EXPLAIN ANALYZE` systématique, archivage des données froides
- **Cache multi-niveaux :** L1 in-process → L2 Redis → L3 CDN ; stratégie cache-aside vs write-through selon la volatilité des données
- **CI/CD carbon-aware :** builds lourds planifiés en heures creuses de grille électrique (electricitymap.org)
- **Dead code :** `depcheck` pour dépendances inutilisées, tree-shaking, bundle analysis

**Architecture :** SSG/SSR pour les pages à contenu statique (moins de compute serveur) ; cloud region Montréal AWS/Azure = mix électrique plus propre que us-east.

Voir [references/backend-code.md](references/backend-code.md).

---

## 4. Analytics éco-responsables

**Principe :** GA4 charge ~25-45 KB de scripts tiers, dépose des cookies third-party, transfère des données hors Québec et viole Loi 25 sans banière de consentement conforme. Chaque pixel de suivi ajouté est une requête externe supplémentaire.

**Option A — Migrer vers une alternative légère (priorité locales) :**

| Outil | Siège | Script | Cookies | Loi 25 |
|---|---|---|---|---|
| **Umami** (self-host) | Open source / hébergeable QC | < 2 KB | Non | Oui (si sur serveur QC) |
| **canner.ca stats** | Québec | Intégré | Non | Oui (QC) |
| Plausible | Lituanie (EU) | < 1 KB | Non | Oui |
| Fathom | EU (dev CA) | < 1 KB | Non | Oui |
| Pirsch | Allemagne | < 1 KB | Non | Oui |
| Cabin | USA (carbon-aware) | < 1 KB | Non | Oui |

Économie estimée : alternatives légères vs GA4 = ~4,5 kg CO2 économisés / 10 000 visites / an + chargement ~300-500 ms plus rapide.

**Option B — Garder GA4 et minimiser l'empreinte :**
1. Implémenter **sGTM (server-side Google Tag Manager)** : requêtes passent par votre serveur → moins de scripts client
2. Limiter les events : `page_view` + `conversion_event` seulement
3. Désactiver Google Signals (partage de données publicité)
4. Consentement opt-in obligatoire avant chargement (Loi 25)
5. Supprimer pixels Meta/LinkedIn/TikTok non essentiels

**Marketing courriel éco-responsable (initiatives locales à prioriser) :**
- **Cyberimpact** (Montréal QC) — données hébergées QC, Loi 25 natif, FR, premier choix QC
- **Dialog Insight** (Québec City) — automation marketing (courriel + SMS + push), données QC
- **Courielleur** (Québec) — solution courriel QC, CASL compliance
- **EcoSend** (UK) — première plateforme email carbon neutral certifiée (option internationale durable)

**Chatbots et assistants IA sur site web (alternatives locales) :**
- **GreenPT** — chatbot IA éco-responsable québécois, sobre et aligné avec les valeurs durables
- **FridaPT** — assistante IA féministe et éthique, Québec ; inclusive et sobre
- **Botpress** — open source, développé à Montréal, hébergeable sur serveur QC

**Règle :** chaque outil de suivi tiers = 1 requête externe = auditer sa valeur réelle.

Voir [references/analytics-durables.md](references/analytics-durables.md) et [references/initiatives-locales.md](references/initiatives-locales.md) pour la liste complète des alternatives québécoises/canadiennes.

---

## 5. Sobriété IA dans le projet

**Principe :** L'inférence quotidienne représente 60-80 % de l'empreinte vie entière d'un modèle. Chaque appel API LLM inutile ou surdimensionné est un gaspillage énergétique mesurable.

**Bonnes pratiques :**
- **Sélection du modèle :** petit modèle pour tâches simples (extraction, classification, résumé court) → jusqu'à 10× moins d'énergie ; réserver les grands modèles aux tâches qui le justifient réellement
- **Prompt caching :** Anthropic, OpenAI, Google, Mistral proposent tous le caching de prompts (~90 % de réduction sur les tokens répétés) — activer systématiquement pour les contextes systèmes longs
- **Prompts précis :** réduire la taille des prompts de 40 % = économie ~3 kg CO2 / an / application à faible volume
- **Cache des réponses IA :** mettre en cache les réponses pour requêtes identiques ou similaires (Redis + TTL adapté)
- **Batching :** regrouper les requêtes API plutôt que d'envoyer des appels unitaires en boucle
- **Carbon-aware routing :** choisir la région API avec le mix électrique le plus propre (aiimpactcalculator.com)
- **Éviter la sur-IA :** si une règle logique simple résout le problème, ne pas appeler un LLM ; auditer les agents et webhooks automatisés

**Chatbots IA sur site : préférer les alternatives locales à faible empreinte :**
- **GreenPT** (QC) — chatbot éco-responsable, alternative sobre à Intercom / Drift
- **FridaPT** (QC) — assistante IA éthique et féministe, valeurs inclusives + sobriété
- **Botpress** self-hosted (Montréal) — open source, hébergeable QC, 0 appel tiers

**Référentiel :** AFNOR Spec 2314 "IA frugale" — sélection modèle, gouvernance, communication.

Voir [references/sobriete-ia.md](references/sobriete-ia.md).

---

## 6. GEO et visibilité durable dans les moteurs IA

**Principe :** 30 % des recherches passent maintenant par des moteurs IA génératifs (ChatGPT, Claude, Perplexity, Gemini). Être cité par ces moteurs sans que l'utilisateur ait besoin de cliquer = moins de requêtes HTTP générées = moindre empreinte. Un site bien structuré et sobre est à la fois plus citable ET plus durable.

**Bonnes pratiques :**
- **`llms.txt`** à la racine du site : fichier Markdown décrivant l'organisation, services et contacts pour les LLMs (standard de facto depuis sept. 2024, proposé par Anthropic)
- **Données structurées schema.org** : `Organization`, `Product`, `FAQPage`, `Article` → extraction directe par les LLMs sans scraping coûteux
- **HTML sémantique propre** : parsable sans JS rendering → économie de compute côté crawleur IA
- **Contenu factuel et sourcé** : citations par les IA = moins de hallucinations = moins de requêtes de suivi
- **Contenu evergreen et condensé** : moins de tokens traités par les moteurs IA à chaque indexation
- **Éviter les dark patterns** : les LLMs évaluent la fiabilité et pénalisent les sites manipulateurs

**Convergence GEO + sobriété :** la même pile technique (HTML sémantique, pas de bloat JS, contenu structuré) optimise à la fois pour les moteurs IA et pour l'empreinte énergétique.

**Standard :** W3C Web Sustainability Guidelines (WSG) Draft Note nov. 2025 — 92 guidelines, 254 critères, 4 domaines (UX, Web Dev, Infrastructure, Business Strategy).

Voir [references/geo-web-durable.md](references/geo-web-durable.md).

---

## 7. Interface et design éco-responsable

**Principe :** 80 % de l'impact environnemental d'un produit numérique est déterminé à la phase de conception. Les choix de design (couleurs, typographie, images, animations) ont un impact direct sur la consommation énergétique des terminaux.

**Couleurs et modes :**
- Dark mode réduit la consommation sur dalles OLED (économie jusqu'à 40 % en mode sombre pur)
- Éviter le blanc pur `#FFFFFF` comme fond unique sur interfaces OLED
- Palette sobre = moins d'éclairage de pixels = moins d'énergie par frame
- Éco-encrage < 30 % pour toute impression (principe transposable au numérique : éviter les fonds colorés saturés sur print)

**Typographie :**
- Polices système en priorité (aucun chargement réseau) : `-apple-system`, `BlinkMacSystemFont`, `Segoe UI`, `sans-serif`
- Variable fonts si police custom (1 fichier = tous graisses + styles) — HTTPArchive : poids moyen des web fonts = 138 Ko en 2022
- Polices éco-conçues : EcoFont (28 % économie encre), Ryman Eco (33 % économie), Garamond, Century Gothic

**Interface :**
- SVG pour icônes et illustrations vectorielles (vs images raster)
- Pas d'animations décoratives qui ne communiquent pas d'information
- Nudge UX : guider l'utilisateur vers l'information rapidement → éviter l'infinite scroll énergivore
- Mobile-first : les designs mobiles contraignent naturellement à la sobriété

Voir [references/web-techniques.md](references/web-techniques.md) pour les polices et images.

---

## 8. Gouvernance, Loi 25 et données

**Principe :** La Loi 25 (Québec) impose une collecte minimale des données personnelles avec consentement éclairé opt-in. La conformité et la sobriété des données sont alignées : moins de données collectées = moins de stockage, de transferts et d'énergie.

**Obligations Loi 25 (phases 2022-2024) :**
- **Consentement opt-in obligatoire** avant tout collecte de données personnelles
- **Registre des incidents** de confidentialité obligatoire
- **Responsable de la protection** des renseignements personnels désigné
- **Droit d'accès et de correction** des données par les personnes concernées
- **Évaluation des facteurs relatifs à la vie privée (ÉFVP)** pour tout nouveau projet
- **Transferts hors Québec** : accord de confidentialité + évaluation de protection requis
- **Sanctions :** jusqu'à 25 M$ CAD ou 4 % du chiffre d'affaires mondial

**Données minimales (principe de minimisation) :**
- Ne collecter que ce qui est strictement nécessaire
- Définir et appliquer des politiques de rétention (supprimer après X mois)
- Anonymiser ou pseudonymiser dès que possible
- Supprimer régulièrement les données froides (CRM, fichiers médias orphelins)

**Outils analytics Loi 25 :** Plausible, Fathom, Pirsch (sans cookies, données agrégées, hébergées en EU ou self-hosted).

Voir [references/gouvernance-loi25.md](references/gouvernance-loi25.md).

---

## 9. Accessibilité WCAG et durabilité

**Principe :** Accessibilité et durabilité sont profondément alignées. Les pratiques qui rendent un site accessible (HTML sémantique, fallbacks no-JS, textes alternatifs, contraste élevé) réduisent aussi l'empreinte énergétique.

**Convergences WCAG ↔ durabilité :**

| Pratique WCAG | Bénéfice durabilité |
|---|---|
| HTML sémantique (`<nav>`, `<main>`, `<article>`) | Réduit le JS de navigation → moins de compute |
| Textes alternatifs sur images | Évite les requêtes d'images redondantes via lecteurs d'écran |
| Pas de JS pour le contenu essentiel | Pages parsables sans moteur JS = économie crawleur |
| Contraste élevé (WCAG AA = 4,5:1) | Moins de fatigue visuelle = durée de session réduite |
| Sous-titres sur vidéo | Évite le rechargement pour malentendants → 1 seule lecture |
| Focus visible au clavier | Navigation sans souris = moins de scroll = moins de GPU |

**Norme :** WCAG 2.2 (W3C, oct. 2023) — niveau AA minimum recommandé.

---

## 10. Communication responsable et anti-greenwashing

**Principe :** Une allégation environnementale doit être vraie, vérifiable, spécifique et non trompeuse (ISO 14021). Au Québec, le Bureau de la concurrence s'appuie sur la Loi sur la concurrence pour sanctionner les allégations environnementales trompeuses.

**Les 8 types de greenwashing (Masse Critique) :**

| Type | Description | Exemple à éviter |
|---|---|---|
| 001 Vraie mensonge | Allégation factuellement fausse | "Produit zéro émission" (faux) |
| 002 Promesse disproportionnée | Fait réel mais bénéfice amplifié | "Planté 100 arbres" pour une industrie pétrolière |
| 003 Information insuffisante | Allégation sans données vérifiables | "Eco-friendly" sans certification |
| 004 Mots vagues | Termes sans définition acceptée | "Naturel", "Vert", "Durable" seuls |
| 005 Imagerie évocatrice | Visuels nature sans lien avec l'impact réel | Feuilles vertes sur produit polluant |
| 006 Fausse certification | Label auto-créé ressemblant à une certification tierce | Logo "EcoApproved™" maison |
| 007 Hors contexte | Fait vrai mais sans rapport avec l'impact global | "Emballage recyclable" si le produit est toxique |
| 008 Fausse exclusivité | Avantage légalement obligatoire présenté comme différenciant | "Sans CFC" (interdit depuis 30 ans) |

**Mots à bannir absolument :** consommation durable, bon pour la planète, non polluant, ami de la nature, préserve l'environnement, respectueux de l'écologie, zéro impact.

**Règle ÉEQ en 3 étapes pour toute allégation :**
1. L'allégation est-elle factuellement exacte et vérifiable ?
2. Est-elle pertinente à l'impact réel du produit/service ?
3. Ne crée-t-elle pas une impression trompeuse sur l'ensemble ?

**Greenshouting :** sur-communication d'un engagement environnemental réel mais mineur — aussi problématique que le greenwashing car il détourne l'attention des enjeux majeurs.

Voir [references/greenwashing.md](references/greenwashing.md).

---

## Rapport d'audit type

```markdown
# Audit Numérique Durable — [Nom du projet]
**Date :** YYYY-MM-DD | **Version :** X.X | **Auditeur :** Claude / numerique-durable

## Score global : XX/100

| Axe | Score | Statut |
|---|---|---|
| 1. Hébergement et infrastructure | /10 | 🟢🟡🔴 |
| 2. Performance web frontend | /10 | |
| 3. Backend et code | /10 | |
| 4. Analytics | /10 | |
| 5. Sobriété IA | /10 | |
| 6. GEO et visibilité durable | /10 | |
| 7. Interface et design | /10 | |
| 8. Gouvernance et Loi 25 | /10 | |
| 9. Accessibilité WCAG + durabilité | /10 | |
| **TOTAL** | **/100** | |

## Points forts
- [Ce qui est bien fait]

## Écarts identifiés

### 🔴 Critiques (impact élevé, action immédiate)
1. **[Problème]** — Impact estimé : X g CO2/visite | Effort : [S/M/L] | Référentiel : [GreenIT BP-XX / RGESN X.X / Loi 25]

### 🟡 Améliorations (impact moyen, planifier dans 90 jours)
...

### 🟢 Optimisations (impact faible, à traiter quand possible)
...

## Plan d'action priorisé

| # | Action | Impact ★ | Effort | Délai |
|---|---|---|---|---|
| 1 | Migrer vers hébergement vert (Infomaniak) | ★★★★★ | M | 2 semaines |
| 2 | Remplacer GA4 par Plausible | ★★★★☆ | S | 1 semaine |
...

## Estimation empreinte actuelle vs cible
- Actuelle : X g CO2 / visite (Website Carbon Calculator)
- Cible : < 0,5 g CO2 / visite
- Réduction estimée après plan : -X %
```

---

## Erreurs communes

| Erreur | Pourquoi ça échoue | Correctif |
|---|---|---|
| Déclarer "site éco-conçu" sans mesurer | Greenwashing type 003 — allégation non vérifiable | Publier le score Website Carbon + EcoIndex avant de communiquer |
| Optimiser les images mais garder GA4 sans consentement | Le gain frontend est annulé par les scripts tiers lourds | Auditer tous les scripts tiers avant d'optimiser les images |
| Implémenter dark mode mais sans OLED awareness | Dark mode en gris foncé n'économise rien sur LCD | Vrai noir `#000000` pour les surfaces OLED uniquement |
| Utiliser un grand modèle IA pour toutes les tâches | 10× plus énergivore qu'un modèle adapté | Cartographier les tâches IA et sélectionner le modèle minimal suffisant |
| Confondre éco-encrage print et web | Les principes sont analogues mais pas identiques | Transposer : < 30 % d'éco-encrage print = < 200 KB page en web |
| Hébergeur "vert" non vérifié | Certains hébergeurs font du greenwashing d'infrastructure | Vérifier systématiquement via The Green Web Foundation API |
| Loi 25 ignorée parce que "site canadien pas européen" | Loi 25 s'applique à toute organisation traitant des données de résidents québécois | Appliquer les obligations Loi 25 dès qu'un visiteur québécois est possible |

---

## Diagnostic rapide

| Question | Si Non | Action |
|---|---|---|
| Hébergeur validé sur thegreenwebfoundation.org ? | Hébergement non vert = axe 1 critique | Migrer vers Infomaniak, OVH Green ou GreenGeeks |
| Toutes les images en WebP ou AVIF ? | Poids de page trop élevé | Convertir avec cwebp ou Squoosh |
| Polices variables ou système uniquement ? | Surplus de 100-200 KB par fonte | Passer en variable font + subsetting |
| Budget HTTP < 50 requêtes par page ? | Trop de dépendances externes | Auditer avec WebPageTest, supprimer scripts morts |
| Pas de scripts GA4/pixels sans consentement opt-in ? | Violation Loi 25 | Bannière consentement ou migration vers Plausible/Fathom |
| Pas d'autoplay vidéo ? | Consommation bande passante inutile | Supprimer `autoplay` ; vidéo on-demand uniquement |
| Score Website Carbon < 0,5 g CO2/visite ? | Empreinte trop élevée | Suivre le plan d'action par axe |
| Les appels IA utilisent le modèle le plus petit possible ? | Surdimensionnement = gaspillage énergétique | Cartographier les tâches IA et downgrader le modèle |
| Prompt caching activé sur les contextes systèmes longs ? | Tokens dupliqués = coût énergétique inutile | Activer `cache_control` sur les systèmes prompts répétés |
| `llms.txt` présent à la racine du site ? | Invisibilité dans les moteurs IA génératifs | Créer `/llms.txt` avec description organisation + services |
| Données structurées schema.org sur les pages clés ? | Indexation moins précise par les LLMs | Ajouter `Organization`, `Product`, `FAQPage` en JSON-LD |
| Pas d'allégation environnementale vague sur le site ? | Risque greenwashing type 004 | Remplacer par données vérifiables ou supprimer l'allégation |
| Loi 25 : responsable désigné + registre incidents ? | Non-conformité légale | Désigner un responsable et créer le registre |
| WCAG AA minimum sur le site ? | Accessibilité insuffisante + opportunité durabilité manquée | Audit accessibilité + corriger les manquements |
| CI/CD buildé pendant les heures de grille propre ? | Bâtis lourds en heures de pointe carbone | Planifier CI hors heures de pointe (electricitymap.org) |

---

## Références et outils

- **Website Carbon Calculator** : websitecarbon.com — < 0,5 g CO2/visite = zone verte
- **EcoIndex** : ecoindex.fr — score A+ à G selon poids, requêtes, éléments DOM
- **The Green Web Foundation** : thegreenwebfoundation.org — vérification hébergeur
- **GreenIT 115 bonnes pratiques v5** : github.com/cnumr/best-practices
- **RGESN v2 (mai 2024)** : arcep.fr — 78 fiches pratiques, 8 thèmes
- **W3C WSG (nov. 2025)** : w3c.github.io/sustainableweb-wsg — 92 guidelines
- **Sustainable Web Manifesto** : sustainablewebmanifesto.com — 6 principes
- **AI Impact Calculator** : aiimpactcalculator.com — empreinte carbone LLM
- **electricitymap.org** : mix électrique en temps réel par région
- **AFNOR Spec 2314** : "IA frugale" — sélection modèle et gouvernance
- **Loi 25 Québec** : quebec.ca — obligations protection données personnelles
- **Masse Critique EIP 2024** : masse-critique.com — calculateur carbone publicitaire
