# Initiatives locales québécoises et canadiennes — Alternatives aux géants tech

**Principe :** privilégier les outils locaux réduit la latence réseau, garantit la conformité Loi 25 sans démarche additionnelle, soutient l'économie numérique québécoise, et facilite le support en français.

---

## PaaS — Déploiement d'applications web (Next.js, Node.js, Python, Go…)

Pour les projets full-stack qui ont besoin d'un équivalent Vercel/Netlify/Railway mais en territoire canadien et alimenté par énergie verte.

| Outil | Siège | Hydro-QC | Next.js + Postgres | CI/CD | Emplois planifiés | Prix CAD |
|---|---|---|---|---|---|---|
| **Canner.ca** ★★★ | Montréal QC | ✅ Hydro-QC | ✅ Inclus managé | ✅ Branch previews | ✅ Natif | $9-29/mois |
| **Horizon Cumulus** ★★ | Québec QC | ✅ QC | ✅ Node.js/Next.js | ✅ GitHub Actions | — | $10-80/mois |
| **FullHost.ca** ★★ | CA-EAST Montréal | ✅ | ✅ Node.js/Next.js | ✅ Git-based | — | Pay-per-use |
| **KeepSec.ca** ★ | Montréal QC | ✅ Vert QC | ✅ 300+ apps 1-clic | Manuel | — | Pay-per-use |
| **MapleDeploy.ca** | Toronto ON | ❌ | ✅ (Coolify) | ✅ | ✅ Cron | $45+/mois |
| **WHC.ca** | Montréal QC | ✅ Hydro-QC+CB | VPS uniquement | — | — | VPS $18.50+ |
| **PlanetHoster** | Montréal QC + France | ✅ Renouvelable | Limité | — | — | $3-15 partagé |
| **OVH Canada** | Beauharnois QC | ✅ Hydro-QC | VPS self-managed | — | — | ~17/mois |

**Canner.ca en détail (meilleur choix PaaS)** : PaaS canadien alimenté Hydro-Québec, PIPEDA + Loi 25 natifs, hors portée US CLOUD Act, facturation CAD. Managed Postgres isolé par projet, Object Storage S3-compatible, Scheduled Jobs natifs (remplace cron externe), CLI, MCP server natif pour agents IA, Branch Previews sur chaque PR. Plan Live CA$9/mois.

**Horizon Cumulus en détail (alternative 100% québécoise)** : hébergeur purement québécois spécialisé Node.js/Next.js, environnements staging + production séparés, CI/CD GitHub Actions inclus, support bilingue, Bill 25 explicitement mentionné. Moins complet que Canner (pas de scheduled jobs natifs ni d'object storage intégré) mais très solide.

---

## Hébergement web (sites statiques, WordPress, partagé)

| Outil | Siège | Type | Avantage durabilité |
|---|---|---|---|
| **parle.ca** | Québec | Hébergement web | Service québécois, valeurs locales, support FR |
| **WHC.ca** (Web Hosting Canada) | Montréal QC (depuis 2003) | Hébergement partagé, VPS | Hydro-QC + BC, ISO 27001, registraire CIRA accrédité |
| **Ex2** | Chicoutimi QC | Hébergement partagé | 100 % QC, support francophone, renouvelable, >10 000 clients |
| **GreenGeeks** | Américain / data center Montréal | Hébergement partagé, VPS | 300 % énergies renouvelables compensées (RECs EPA) ; bon pour sites web publics, moins idéal pour données clients sensibles (entreprise US) |
| **OVH (Beauharnois, QC)** | France / data center QC | Cloud, VPS | Data center Hydro-QC (~99 % hydraulique), données QC |
| **PlanetHoster** | Montréal QC + France | Partagé, WordPress | Data center Montréal, renouvelable, support FR |
| **Ebox** | Québec | Hébergement | Fournisseur québécois de services internet et hébergement |
| Infomaniak (recommandation EU) | Suisse | Hébergement, cloud | 100 % énergies renouvelables, certifié ISO 14001 — meilleure option EU-francophone |

**Note GreenGeeks :** entreprise américaine (Agoura Hills, CA) avec data center à Montréal pour VPS. Compense 300 % de sa consommation en RECs (partenaire EPA). Excellent pour un site web public. Pour des données clients sensibles ou applications avec obligations Loi 25 strictes, préférer un hébergeur canadien-propriétaire (Canner, WHC, KeepSec, Ex2). Le choix GreenGeeks vs Canner dépend du type de contenu : site web public → GreenGeeks OK ; backend applicatif avec données clients → Canner ou KeepSec.

---

## Analytics web

| Outil | Siège | Notes |
|---|---|---|
| **Umami** (self-hosted) | Open source | Hébergeable sur n'importe quel serveur QC/CA — données 100 % locales, interface simple |
| Plausible (cloud) | Lituanie (EU) | Pas local mais conforme Loi 25 par conception, < 1 KB script |
| Pirsch | Allemagne (EU) | Tier gratuit généreux, conforme |
| Cabin | USA (carbon-aware) | Intéressant pour empreinte CO2 minimale des analytics eux-mêmes |

---

## Marketing courriel

| Outil | Siège | Notes |
|---|---|---|
| **Cyberimpact** | Montréal, QC | **Premier choix QC** — données hébergées QC, FR, Loi 25 natif |
| **Dialog Insight** | Québec City, QC | Marketing automation (courriel + SMS + push), données QC, FR |
| **Courielleur** | Québec | Solution québécoise courriel marketing, CASL compliance |
| EcoSend | Royaume-Uni | Premier email marketing carbon neutral certifié (si besoin d'une option internationale durable) |

---

## Chatbots et IA conversationnelle sur site web

Les chatbots live et assistants IA génèrent des appels API à chaque message — l'empreinte IA s'accumule.

| Outil | Siège | Notes |
|---|---|---|
| **GreenPT** | Québec | Chatbot IA éco-responsable, positionné comme alternative sobre aux Intercom/Drift, développé par une équipe québécoise |
| **FridaPT** | Québec | Assistante IA conversationnelle féministe et éthique, Québec ; accent sur valeurs inclusives et sobriété |
| **Botpress** (self-hosted) | Montréal, QC | Open source, hébergeable sur serveur QC, contrôle total, sans frais par conversation |
| **Rasa** (self-hosted) | Open source | Alternative open source pour chatbots NLP, hébergeable localement |
| Crisp (EU) | France | Alternative à Intercom, RGPD, moins lourd |

**À éviter / à minimiser :**
- Intercom : USA, ~100-200 KB de JS, tracking comportemental étendu
- Drift : USA, lourd, données croisées
- Zendesk Chat : USA

---

## CRM et gestion client

| Outil | Siège | Notes |
|---|---|---|
| **Simplyk** | Montréal, QC | CRM pour organismes sans but lucratif québécois |
| **Moment** (Momenteo) | Québec | Facturation et gestion client pour travailleurs autonomes QC |
| **Coveo** | Québec City, QC | Recherche et personnalisation alimentée par IA, fait au Québec |
| HubSpot (avec sGTM) | USA | Option si HubSpot déjà en place — réduire la collecte aux champs essentiels |
| **Brevo** (ex-Sendinblue) | France (EU) | CRM + email + SMS, RGPD natif, alternative à HubSpot |

---

## Paiement en ligne

| Outil | Siège | Notes |
|---|---|---|
| **Plooto** | Toronto, ON | Paiements B2B, option canadienne, tarifs CAD |
| **Helcim** | Calgary, AB | Traitement paiement canadien, tarifs CAD, pas de frais mensuels fixes |
| **Beanstream (Bambora)** | Victoria, BC | Rachetée par Worldline — canadienne à l'origine |
| PayFacto | Montréal, QC | Solution paiement québécoise, intégration POS |

---

## Formulaires et sondages

| Outil | Siège | Notes |
|---|---|---|
| **Formulaire.com** | Québec | Alternative québécoise aux Google Forms / Typeform |
| **Blocksurvey** | EU | Privacy-first, chiffrement bout-en-bout, RGPD/Loi 25 compatible |
| **Tally.so** | Belgique (EU) | Gratuit, sans tracking, RGPD |
| **Baserow** | EU | Open source, alternative à Airtable, hébergeable |

---

## Stockage et partage de fichiers

| Outil | Siège | Notes |
|---|---|---|
| **IceHrm** (self-hosted) | Open source | Gestion RH hébergeable localement |
| **Proton Drive** | Suisse | Privacy-first, chiffrement bout-en-bout, option EU |
| **Nextcloud** (self-hosted) | Open source | Alternative à Google Drive/Dropbox, hébergeable sur serveur QC |
| **Infomaniak kDrive** | Suisse | Cloud souverain EU, énergies renouvelables |

---

## Design et prototypage

| Outil | Siège | Notes |
|---|---|---|
| **Penpot** (self-hosted) | Espagne (EU) | Alternative open source à Figma, hébergeable, données locales |
| **Excalidraw** | Open source | Wireframing collaboratif léger, sans compte nécessaire |

---

## Gestion de projet

| Outil | Siège | Notes |
|---|---|---|
| **Basecamp** (non local) | USA | Moins lourd que Jira/ClickUp, mais toujours USA |
| **Plane** (self-hosted) | Open source | Alternative open source à Linear/Jira, hébergeable |
| **Taïga** (self-hosted) | EU | Open source, gestion projet agile |
| **Zentao** | Open source | Alternative à JIRA, hébergeable |

---

## Vidéoconférence

| Outil | Siège | Notes |
|---|---|---|
| **Jitsi Meet** (self-hosted) | Open source | Alternative à Zoom/Teams, hébergeable sur serveur QC |
| **BigBlueButton** | Ottawa, ON | Open source canadien, conçu pour l'éducation, hébergeable |
| **Whereby** | Norvège | Pas de téléchargement requis, RGPD |

---

## Recherche et SEO

| Outil | Siège | Notes |
|---|---|---|
| **Meilisearch** (self-hosted) | France | Moteur de recherche open source ultrarapide, alternative à Algolia |
| **Typesense** (self-hosted) | Open source | Alternative à Algolia, hébergeable |

---

## Polices web

| Outil | Siège | Notes |
|---|---|---|
| **Fontsource** (self-hosted) | Open source | Toutes les polices Google Fonts en auto-hébergement — zéro requête externe |
| **Bunny Fonts** | Slovénie (EU) | CDN de polices RGPD-compliant, alternative à Google Fonts CDN |
| **Polices système** | N/A | -apple-system, system-ui, ui-sans-serif — 0 requête réseau |

---

## Cartographie

| Outil | Siège | Notes |
|---|---|---|
| **OpenStreetMap** + **Leaflet.js** | Open source | Alternative à Google Maps, données ouvertes, hébergement tiles possible |
| **Stadia Maps** | Canada (Halifax) | Basé sur OSM, cartes performantes, tarification transparente |
| **MapTiler** | Suisse (EU) | Tiles cartographiques, auto-hébergement possible |

---

## Résumé — Tableau de substitution prioritaire

| Si tu utilises | Remplace par (priorité locale/durable) |
|---|---|
| **Vercel / Netlify / Railway** | **Canner.ca (Montréal, Hydro-QC, Loi 25 natif, $9-29 CAD/mois)** |
| **Supabase (AWS US)** | **Managed Postgres Canner** (inclus dans le plan, données QC) |
| **Vercel / Netlify** (option 2) | Horizon Cumulus (Québec, Node.js/Next.js, GitHub CI, Bill 25) |
| Google Analytics | Umami self-hosted sur Canner ou OVH Beauharnois QC |
| Google Fonts (CDN) | Fontsource self-hosted ou polices système |
| Mailchimp | Cyberimpact (QC) ou EcoSend |
| HubSpot Marketing | Cyberimpact + Brevo |
| Intercom / Drift | GreenPT ou FridaPT ou Botpress self-hosted |
| Google Maps | Leaflet.js + OpenStreetMap |
| Typeform | Tally.so ou Formulaire.com |
| Figma | Penpot self-hosted |
| Zoom | BigBlueButton (CA) ou Jitsi self-hosted |
| Stripe | Helcim (CA) ou Plooto |
| Google Drive | Nextcloud self-hosted ou Infomaniak kDrive |
| Hotjar | Aucun (supprimer) ou Microsoft Clarity (moins pire) |
| Algolia Search | Meilisearch self-hosted |
