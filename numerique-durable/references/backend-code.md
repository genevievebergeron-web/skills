# Backend, code épuré et API durable — Référence détaillée

Source : Green Software Foundation (ISO/IEC 21031:2024 SCI), GreenIT 115 pratiques v5, RGESN v2, *Sustainable Web Design* (Mightybytes 2026), Green Software Foundation 8 principes.

---

## Software Carbon Intensity (SCI) — ISO/IEC 21031:2024

La SCI est la métrique officielle pour mesurer et comparer l'intensité carbone d'un système logiciel. C'est maintenant un standard ISO.

**Formule :**
```
SCI = (E × I) + M / R

E = énergie consommée (kWh)
I = intensité carbone de l'énergie (gCO2/kWh selon région et moment)
M = émissions embodied du matériel (fabrication + transport + fin de vie)
R = unité fonctionnelle (visite, requête API, transaction, utilisateur·trice actif·ve/jour)
```

**Utilisation pratique :**
- Choisir une unité fonctionnelle adaptée au projet (ex. : gCO2/visite pour un site, gCO2/appel API pour une API)
- Mesurer AVANT optimisation pour établir une baseline
- Mesurer APRÈS pour démontrer la réduction
- Outils : Cloud Carbon Footprint (open source), Cloud providers' sustainability dashboards

**Les 8 principes Green Software Foundation :**
1. **Energy Efficiency** : minimiser l'énergie consommée par unité fonctionnelle
2. **Hardware Efficiency** : maximiser l'utilisation du matériel existant (pas de sur-provisionnement)
3. **Carbon Awareness** : décaler les workloads vers les moments/régions avec un mix électrique propre
4. **Network Efficiency** : réduire les données transmises sur le réseau
5. **Measurement** : mesurer avant d'optimiser ; utiliser SCI comme métrique
6. **Climate Commitments** : comprendre la différence entre neutralité carbone, net-zéro et carbon-negative
7. **Demand Shaping** : façonner la demande pour correspondre à l'offre d'énergie propre disponible
8. **Optimization** : itérer continuellement sur les points 1-7

---

## Algorithmes et structures de données

**Principe :** la complexité algorithmique a un impact direct sur la consommation CPU → énergie.

### Choisir la bonne structure
| Opération | Mauvais choix | Bon choix | Gain CPU |
|---|---|---|---|
| Recherche dans une liste | Array `includes()` O(n) | Set `has()` O(1) | × 100 sur grande liste |
| Tri d'une grande liste | Bubble sort O(n²) | Quicksort/Timsort O(n log n) | Immense |
| Lookup par clé | Array + find() O(n) | Map/objet O(1) | × 10-100 |
| Déduplication | Array + includes O(n²) | Set O(n) | × n |

### Profiling avant optimisation
- Python : `cProfile` + `snakeviz` pour visualisation
- Node.js : `--prof` flag + `node --prof-process` ou Clinic.js
- Java : VisualVM, async-profiler
- Go : `pprof`

**Règle :** ne pas optimiser sans avoir profilé. L'intuition sur les bottlenecks est fausse dans > 80 % des cas.

### Éviter le travail redondant
- Mémoïsation (cache en mémoire) pour les calculs déterministes coûteux
- Lazy evaluation : ne calculer que ce qui est nécessaire
- Short-circuit evaluation dans les conditions
- Préférer les opérations vectorisées (NumPy, SIMD) aux boucles explicites pour le traitement de données

---

## API design sobre

### Pagination et curseurs
Ne jamais retourner une liste non paginée :

```json
// Mauvais
GET /api/articles
→ [1000 articles]

// Bon
GET /api/articles?cursor=abc123&limit=20
→ { "data": [...], "next_cursor": "def456", "has_more": true }
```

Les curseurs (keyset pagination) sont plus efficaces que l'offset pour les grandes tables.

### Sparse fieldsets
Permettre au client de ne demander que les champs dont il a besoin :

```
// REST
GET /api/users?fields=id,name,email

// GraphQL — intrinsèquement sparse
query {
  users { id name email }
}
```

Réduction typique du payload : 40-70 % selon le modèle de données.

### Compression des réponses API
Activer gzip/brotli sur toutes les réponses JSON (Express.js : middleware `compression`) :

```js
// Express.js
import compression from 'compression';
app.use(compression({ threshold: 1024 })); // compresser si > 1 KB
```

### Cache-Control sur les réponses API
```
# Données immuables
Cache-Control: public, max-age=31536000, immutable

# Données changeantes (listes paginées)
Cache-Control: private, max-age=60, stale-while-revalidate=300

# Données temps réel (ne pas cacher)
Cache-Control: no-store
```

### Webhooks push vs polling
- **Polling** : le client appelle l'API toutes les X secondes → requêtes inutiles quand rien n'a changé
- **Webhooks** : le serveur notifie le client uniquement quand les données changent → 0 requête inutile
- Préférer les webhooks pour tout ce qui est événementiel (paiement reçu, statut changé, nouveau message)

---

## Base de données

### Index
Un index manquant sur une colonne filtrée = full table scan à chaque requête.

```sql
-- Mauvais (full scan sur une table de 1M lignes)
SELECT * FROM orders WHERE user_id = 123;

-- Bon (après CREATE INDEX idx_orders_user_id ON orders(user_id))
-- → Index scan O(log n)
```

**Colonnes à indexer en priorité :**
- Colonnes dans `WHERE`, `ORDER BY`, `GROUP BY`
- Clés étrangères (foreign keys)
- Colonnes utilisées dans les jointures

### Éliminer les N+1 queries
```js
// Mauvais : 1 query pour les posts + N queries pour chaque auteur
const posts = await Post.findAll();
for (const post of posts) {
  post.author = await User.findById(post.userId); // N queries !
}

// Bon : 2 queries au total (eager loading)
const posts = await Post.findAll({ include: [{ model: User, as: 'author' }] });
```

Avec GraphQL : DataLoader pour batching automatique des requêtes.

### EXPLAIN ANALYZE systématique
```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)
SELECT * FROM orders WHERE status = 'pending' ORDER BY created_at DESC LIMIT 20;
```

Chercher : `Seq Scan` sur grande table (signe d'index manquant), `Sort` avec grand coût, nested loops inefficaces.

### Connection pooling
Sans pooling, chaque requête HTTP ouvre une nouvelle connexion DB (lente, coûteuse).

- PostgreSQL : **PgBouncer** (proxy de pooling) ou pool intégré à l'ORM (Prisma, Sequelize)
- Taille recommandée du pool : `(nombre de workers × 2) + 1` ← formule HikariCP

### Archivage des données froides
- Déplacer les données > 2 ans en storage froid (S3 Glacier, Azure Archive) : 10× moins cher et moins énergivore
- Mettre en place des politiques de rétention automatiques

---

## Cache multi-niveaux

### Architecture recommandée
```
Client → CDN (L3) → Application (L2 Redis) → In-process cache (L1) → Base de données
```

### L1 : Cache in-process (en mémoire de l'application)
```js
const cache = new Map();
function getUser(id) {
  if (cache.has(id)) return cache.get(id);
  const user = db.query('SELECT * FROM users WHERE id = ?', [id]);
  cache.set(id, user);
  return user;
}
```
- TTL court (secondes à minutes)
- Non partagé entre instances → à utiliser pour données très fréquentes et stables

### L2 : Redis (cache distribué inter-services)
```js
// Cache-aside pattern
async function getProduct(id) {
  const cached = await redis.get(`product:${id}`);
  if (cached) return JSON.parse(cached);

  const product = await db.getProduct(id);
  await redis.setex(`product:${id}`, 3600, JSON.stringify(product)); // TTL 1h
  return product;
}
```

### L3 : CDN (cache réseau)
- Cloudflare, Fastly : cache les réponses HTTP à la périphérie du réseau
- Utiliser `Cache-Control: public, s-maxage=3600` pour activer le cache CDN
- `Surrogate-Key` (Fastly) ou `Cache-Tag` (Cloudflare) pour invalidation précise par groupe

### Stale-While-Revalidate
Stratégie optimale pour la plupart des endpoints API :
```
Cache-Control: max-age=60, stale-while-revalidate=3600
```
→ Sert le cache jusqu'à 60 s frais, puis jusqu'à 1h périmé pendant revalidation en arrière-plan.

---

## CI/CD et infrastructure carbon-aware

### Carbon-aware scheduling
L'intensité carbone du grid électrique varie selon l'heure et la région.

- **electricitymap.org** : API en temps réel pour intensité carbone par région
- **Watttime.org** : alternative avec données historiques
- Planifier les builds CI lourds et les batch jobs aux heures creuses (en dehors des heures de pointe de consommation)

```yaml
# Exemple : GitHub Actions avec planification heures creuses
on:
  schedule:
    - cron: '0 2 * * *'  # 2h du matin UTC (heures creuses dans la plupart des grids)
```

### Architecture : SSG vs SSR vs SPA
| Type | Compute serveur | Énergie par visite | Recommandé pour |
|---|---|---|---|
| Statique (SSG) | Zéro à la requête | Très faible | Blogs, sites vitrine, documentation |
| SSR (Next.js, Nuxt) | 1 render/requête | Moyen | Contenu personnalisé, e-commerce |
| SPA (React, Vue CSR) | Zéro serveur, tout client | Élevé (CPU client) | Applications interactives avec état complexe |

**Privilégier SSG** quand le contenu change moins de 1 fois par heure.

### Choix de région cloud
| Région | Mix électrique | Intensité CO2 |
|---|---|---|
| Montréal (AWS ca-central-1) | ~99 % hydraulique | ~10-30 gCO2/kWh |
| Stockholm (AWS eu-north-1) | > 90 % renouvelable | ~15-50 gCO2/kWh |
| Virginie du Nord (AWS us-east-1) | Mix charbon/gaz/nucl. | ~400-500 gCO2/kWh |
| Oregon (AWS us-west-2) | Mix hydraulique | ~200-300 gCO2/kWh |

**Recommandation Québec :** `ca-central-1` (Montréal) pour les données Québec + conformité Loi 25.

---

## Dead code et dépendances

### Audit des dépendances npm
```bash
# Trouver les dépendances inutilisées
npx depcheck

# Analyser la taille du bundle
npx webpack-bundle-analyzer dist/stats.json

# Vérifier les vulnérabilités ET la taille
npm audit
npx bundlephobia [nom-du-paquet]
```

### Tree-shaking
```js
// Mauvais : importe toute la bibliothèque lodash (70 KB)
import _ from 'lodash';
const result = _.groupBy(items, 'category');

// Bon : importe uniquement la fonction utilisée (< 1 KB)
import groupBy from 'lodash/groupBy';
const result = groupBy(items, 'category');
```

### Règle de la dépendance minimale
Avant d'ajouter une dépendance, se demander :
1. Est-ce qu'on utilise vraiment > 20 % de ses fonctionnalités ?
2. Est-ce que 20 lignes de code maison ne feraient pas la même chose ?
3. Quel est le poids de ce paquet + ses propres dépendances (bundlephobia) ?
