# Techniques web éco-responsables — Référence détaillée

Source : GreenIT 115 bonnes pratiques v5 (2025), RGESN v2 (mai 2024), *L'écoconception pour les graphistes* (Pyramyd, 2023), Masse Critique Guide Éco-Mesure.

---

## Images et médias

### Formats modernes
- **WebP** : compression supérieure à JPEG/PNG avec qualité comparable ; support navigateur > 98 % en 2026
- **AVIF** : meilleure compression encore (25-50 % plus léger que WebP) ; support navigateur > 90 % en 2026
- **Procédure** : utiliser `<picture>` avec source AVIF en priorité, WebP en fallback, JPEG pour navigateurs anciens

```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" width="800" height="600" loading="lazy">
</picture>
```

### Compression
- Cible : qualité 70-80 % pour JPEG/WebP ; visible sans différence perceptible
- Outils : Squoosh (interface web), `cwebp`, `avifenc`, ImageOptim, Sharp (Node.js)
- Dimensions exactes : ne jamais servir une image 2× plus grande que l'affichage (`srcset` + `sizes`)

### Chargement différé
- `loading="lazy"` natif sur toutes les images hors viewport initial
- `loading="eager"` uniquement sur l'image hero Above The Fold (LCP)
- Toujours spécifier `width` et `height` pour éviter le Cumulative Layout Shift

### SVG
- Privilégier SVG pour icônes, logos, illustrations vectorielles
- SVG inline dans le HTML pour les icônes fréquentes (pas de requête HTTP séparée)
- Optimiser avec SVGO (`svgo --multipass`)

### Vidéo
- **Pas d'autoplay** — consomme de la bande passante sans consentement de l'utilisateur
- Format WebM (VP9 ou AV1) en priorité, MP4 (H.264) en fallback
- `preload="none"` ou `preload="metadata"` par défaut
- Héberger sur son propre serveur ou hébergeur vert — YouTube/Vimeo = requêtes third-party (Google/Verizon)
- Transcription obligatoire (accessibilité + référencement + réduction des re-visionnements)

---

## Typographie

### Polices système (meilleure option)
Aucun téléchargement réseau. Stack recommandée :

```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
             Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
```

### Variable fonts (si police custom obligatoire)
- Un seul fichier `.woff2` remplace toute la famille (regular, bold, italic, etc.)
- Économie : 1 variable font vs 6 fichiers statiques = 60-80 % de moins en HTTP et octets
- Sites de référence : v-fonts.com, fonts.google.com (filtre "Variable")

### Subsetting unicode
- Ne charger que les glyphes utilisés (Latin de base = 250 glyphes vs 2 000+ pour une fonte complète)
- Outil : FontSquirrel Webfont Generator, `pyftsubset` (fonttools)

### font-display
```css
@font-face {
  font-display: swap; /* affiche la police système jusqu'au chargement */
}
```

### Polices éco-conçues pour le print
- **EcoFont** : micro-trous dans les lettres → 28 % d'économie d'encre
- **Ryman Eco** : traits ultra-fins → 33 % d'économie d'encre
- **Garamond, Century Gothic** : formes de lettres efficaces, faible couverture d'encre

---

## Scripts et requêtes externes

### Audit des scripts tiers
Chaque script externe = une requête HTTP + exécution JS + données envoyées à un tiers.

**Catégories à auditer :**
- Analytics : GA4 (25-45 KB), Hotjar (env. 50 KB), Heap (env. 70 KB)
- Publicité : pixels Meta (~30 KB), LinkedIn Insight, TikTok Pixel
- Chat : Intercom (~130 KB), Crisp, Drift
- Polices : Google Fonts (1-2 requêtes HTTP, données transmises à Google)
- Autres : Zendesk, Segment, HubSpot tracking, heatmaps

**Procédure d'audit :**
1. Ouvrir DevTools → Network → filtrer par "third-party"
2. Calculer le poids total des ressources tierces
3. Pour chaque script : valeur métier réelle vs coût (poids + vie privée + Loi 25)
4. Supprimer tout ce qui n'est pas activement utilisé

### Budget de requêtes HTTP
- Cible : < 50 requêtes par page en production (PageSpeed cible < 30)
- Merger les fichiers CSS si > 3 feuilles séparées
- Inline les CSS critiques Above The Fold (< 14 KB)
- Bundler le JavaScript (webpack, Vite, esbuild)

### Hébergement des polices Google Fonts
Ne pas charger depuis `fonts.googleapis.com` — utiliser `google-webfonts-helper.herokuapp.com` pour auto-héberger les fichiers `.woff2` sur votre serveur.

---

## Cache et compression

### Compression serveur
- **Brotli** : meilleure compression que gzip (15-25 % de gain supplémentaire) — support > 95 %
- **Gzip** : fallback universel
- Activer sur tous les assets texte : HTML, CSS, JS, JSON, SVG, XML

### En-têtes HTTP Cache-Control
```
# Assets immutables (fichiers avec hash dans le nom)
Cache-Control: public, max-age=31536000, immutable

# HTML (toujours frais)
Cache-Control: no-cache

# Assets changeants (images sans hash)
Cache-Control: public, max-age=86400
```

### Stale-While-Revalidate
```
Cache-Control: max-age=3600, stale-while-revalidate=86400
```
Sert le cache périmé immédiatement, revalide en arrière-plan = 0 latence perçue + actualisation.

### CDN
- Cloudflare (réseau neutre en carbone) : CDN gratuit + cache automatique + HTTP/3
- Éviter de déployer sur CDN sans politique d'invalidation claire

### Service Workers (applications web)
- Cache les assets critiques pour fonctionnement offline
- Stratégie `Cache First` pour assets statiques, `Network First` pour HTML
- Nettoyer les anciens caches régulièrement

---

## Validation de l'hébergement vert

### The Green Web Foundation
API publique pour vérifier si un hébergeur utilise des énergies renouvelables :

```bash
curl "https://api.thegreenwebfoundation.org/api/v3/greencheck/votredomaine.com"
```

Réponse `"green": true` = hébergeur certifié.

### Hébergeurs certifiés recommandés (classement)
| Hébergeur | Énergie | Certifications | Prix indicatif |
|---|---|---|---|
| Infomaniak (Suisse) | 100 % renouvelable | ISO 14001, EcoVadis | ~8-15$/mo |
| OVH Green | Mix vert + refroidissement naturel | ISO 14001 | ~5-20$/mo |
| GreenGeeks | 300 % renouvelable (RECs) | EPA Green Power Partner | ~3-10$/mo |
| Cloudflare (CDN) | Neutre en carbone | — | Gratuit-Pro |

### Éviter
- Hébergeurs dont la déclaration "verte" n'est pas vérifiable
- Hébergeurs hébergeant exclusivement en us-east-1 (Virginie du Nord = mix électrique charbonnier)

---

## Métriques de performance à surveiller

| Métrique | Outil | Cible verte |
|---|---|---|
| g CO2/visite | websitecarbon.com | < 0,5 g |
| Score EcoIndex | ecoindex.fr | A ou B |
| LCP (Largest Contentful Paint) | PageSpeed Insights | < 2,5 s |
| Poids total de page | WebPageTest | < 500 KB |
| Nombre de requêtes HTTP | WebPageTest | < 50 |
| Score Performance Lighthouse | Chrome DevTools | > 90 |

---

## Checklist rapide frontend

- [ ] Images en WebP/AVIF avec `<picture>` + `loading="lazy"`
- [ ] Polices système en premier ; variable font si custom obligatoire
- [ ] `font-display: swap` sur toutes les `@font-face`
- [ ] Pas d'autoplay vidéo ; `preload="none"` par défaut
- [ ] Scripts tiers audités — supprimer tout ce qui n'est pas actif
- [ ] Compression brotli/gzip activée côté serveur
- [ ] Cache-Control avec `immutable` sur les assets hashés
- [ ] Budget HTTP < 50 requêtes
- [ ] Hébergeur vérifié sur The Green Web Foundation
- [ ] Score Website Carbon < 0,5 g CO2/visite
