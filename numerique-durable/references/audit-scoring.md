# Grille de scoring numérique durable — 9 axes détaillés

Ce document détaille les critères exacts pour chacun des 9 axes de scoring du skill `numerique-durable`. Chaque axe est noté de 0 à 10. Score cible : 90/100.

---

## Axe 1 — Hébergement et infrastructure (max 10 pts)

| Critère | Pts |
|---|---|
| Hébergeur vérifié The Green Web Foundation (100 % renouvelable) | 5 |
| Serveurs physiques en Québec ou Canada (conformité Loi 25 + réseau proche) | 2 |
| CDN actif pour fichiers statiques | 1 |
| Compression gzip/brotli activée sur le serveur | 1 |
| Score Website Carbon < 0,5 g CO2/visite (zone verte) | 1 |

**Comment vérifier :**
- The Green Web Foundation : `thegreenwebfoundation.org/green-web-check/`
- Website Carbon Calculator : `websitecarbon.com`
- EcoIndex : `ecoindex.fr`
- Brotli : `curl -H "Accept-Encoding: br" -I https://votresite.com | grep content-encoding`

**Hébergeurs recommandés (priorité locales/vertes) :**
- **Infomaniak** (Suisse, 100 % ER, certifié ISO 14001) — meilleure option EU/Francophone
- **GreenGeeks** (300 % ER compensés, data center Montréal disponible) — bonne option nordaméricaine
- **canner.ca** (hébergement canadien, valeurs locales) — option locale à prioriser
- **parle.ca** (service québécois, hébergement responsable) — option locale à prioriser
- **OVH** (data center Beauharnois QC, mix hydraulique québécois) — conformité Loi 25

---

## Axe 2 — Performance frontend et sobriété web (max 10 pts)

| Critère | Pts |
|---|---|
| Poids de page < 500 KB (sur réseau mobile 3G) | 2 |
| Nombre de requêtes HTTP < 50/page | 2 |
| Images en WebP ou AVIF avec fallback JPEG | 2 |
| Police variable ou police système (pas de Google Fonts CDN) | 1 |
| Pas de vidéo en autoplay | 1 |
| LCP < 2,5 s (Core Web Vitals) | 1 |
| Lazy loading natif sur images hors-écran | 1 |

**Comment mesurer :**
- PageSpeed Insights : `pagespeed.web.dev`
- WebPageTest : `webpagetest.org`
- Chrome DevTools → Network tab → Disable cache → filtrer "Img", "JS", "CSS"
- `npx lighthouse https://votresite.com --output json`

---

## Axe 3 — Backend, code et API (max 10 pts)

| Critère | Pts |
|---|---|
| Index DB sur toutes les colonnes filtrées (vérifiées avec EXPLAIN ANALYZE) | 2 |
| Cache HTTP correct (Cache-Control avec max-age) sur assets statiques | 2 |
| Pas de N+1 queries identifiées (profiling en place) | 2 |
| Pagination sur toutes les listes API | 1 |
| Compression gzip/brotli sur les réponses JSON | 1 |
| Architecture SSG ou SSR préférable à SPA pure (si applicable) | 1 |
| Pas de dépendances npm inutilisées (`npx depcheck`) | 1 |

---

## Axe 4 — Analytics et tracking (max 10 pts)

| Situation | Score |
|---|---|
| Analytics léger (Plausible / Umami / Pirsch / canner.ca stats) + aucun cookie | 10 |
| Analytics québécois/local self-hosted conforme Loi 25 | 10 |
| GA4 avec sGTM + consentement opt-in + Google Signals désactivé | 7 |
| GA4 standard + consentement opt-in conforme Loi 25 | 5 |
| GA4 sans consentement opt-in mais avec politique de confidentialité | 2 |
| GA4 sans consentement + pixels tiers (Meta, LinkedIn) sans consentement | 0 |

**Outils recommandés (alternatives locales en priorité) :**
- **Umami** self-hosted sur serveur QC/CA (aucune donnée hors frontière)
- **Plausible** (Lituanie, RGPD natif, conformité Loi 25)
- **Pirsch** (gratuit tier disponible)
- **Cabin** (carbon-aware analytics)

---

## Axe 5 — Sobriété IA (max 10 pts)

*Axe applicable uniquement si le projet intègre des fonctionnalités IA.*

| Critère | Pts |
|---|---|
| Sélection du modèle adapté à la complexité de la tâche (pas de GPT-4 pour une classification) | 3 |
| Prompt caching activé pour les system prompts longs | 2 |
| Cache des réponses IA (Redis/TTL) pour les requêtes répétables | 2 |
| Prompts optimisés (pas de redondances, output formaté) | 1 |
| Flux IA automatisés audités (log tokens, alertes dépassement) | 1 |
| API LLM sur serveur en région à faible intensité carbone (Montréal de préférence) | 1 |

**Chatbots sur site web — alternatives locales/durables :**
- **GreenPT** — chatbot IA éco-responsable, développé au Québec, positionné comme alternative sobre à Intercom/Drift
- **FridaPT** — assistante IA conversationnelle féministe et éthique, Québec
- Chatbots custom auto-hébergés (Botpress open-source sur serveur QC)
- Éviter : Intercom (USA, lourd), Drift (USA, RGPD problématique), Zendesk (USA)

---

## Axe 6 — GEO et visibilité durable (max 10 pts)

| Critère | Pts |
|---|---|
| Fichier `llms.txt` à la racine du site | 3 |
| Données structurées schema.org sur les pages clés (Organization, FAQPage, Article) | 3 |
| HTML sémantique propre (`<header>`, `<main>`, `<article>`, `<h1>` unique) | 2 |
| Contenu factuel avec sources citables | 1 |
| `lang="fr-CA"` sur la balise `<html>` | 1 |

---

## Axe 7 — Interface et design éco-responsable (max 10 pts)

| Critère | Pts |
|---|---|
| Dark mode disponible avec palette OLED (vrais noirs `#000000`) | 2 |
| Palette de couleurs sobre (pas de blanc pur `#FFFFFF` comme fond principal sur OLED) | 1 |
| Polices : variable fonts OU polices système OU auto-hébergées (pas Google Fonts CDN) | 2 |
| Animations CSS limitées au strict nécessaire (pas d'animations décoratives) | 1 |
| SVG préféré aux PNG/JPEG pour icônes et logos | 1 |
| Éco-encrage < 30 % (si version imprimable ou PDF généré) | 1 |
| `prefers-reduced-motion` respecté dans le CSS | 1 |
| Composants réutilisables (pas de duplication CSS/JS par page) | 1 |

---

## Axe 8 — Gouvernance, Loi 25 et données (max 10 pts)

| Critère | Pts |
|---|---|
| Politique de confidentialité publiée sur le site (accessible depuis toutes les pages) | 2 |
| Bannière de consentement opt-in conforme (pas d'opt-out présupposé) | 2 |
| Responsable de Protection nommé et joignable | 1 |
| Registre des incidents de confidentialité en place | 1 |
| Données hébergées au Québec/Canada OU accord de protection adéquat documenté | 2 |
| Durée de conservation définie et appliquée | 1 |
| Mécanisme d'accès/correction/destruction des données utilisateur | 1 |

---

## Axe 9 — Communication et anti-greenwashing (max 10 pts)

| Critère | Pts |
|---|---|
| Aucune allégation environnementale sans données mesurables vérifiables | 4 |
| Certifications tierces uniquement (pas de badges maison) | 2 |
| Score EcoIndex ou Website Carbon publié avec date de mesure | 2 |
| Rapport de durabilité ou page dédiée à la démarche | 1 |
| Vocabulaire contrôlé (pas de "vert", "éco-friendly", "respectueux de l'environnement" sans données) | 1 |

---

## Tableau de priorisation par impact

Lors de l'audit, classer les recommandations par impact × effort :

| Axe | Impact CO2 | Impact Loi 25 | Effort | Priorité |
|---|---|---|---|---|
| Hébergement vert | ★★★★★ | ★★★ | Moyen | 1 |
| Suppression GA4 ou sGTM | ★★★ | ★★★★★ | Moyen | 2 |
| Images WebP/AVIF | ★★★★ | — | Faible | 3 |
| Polices variables auto-hébergées | ★★★ | — | Faible | 4 |
| Consentement opt-in conforme | ★★ | ★★★★★ | Moyen | 5 |
| LLMs.txt | ★★ | — | Très faible | 6 |
| Prompt caching IA | ★★★ | — | Faible | 7 |
| Politique confidentialité | — | ★★★★ | Faible | 8 |
| dark mode OLED | ★★ | — | Moyen | 9 |

---

## Template de rapport d'audit complet

```markdown
# Rapport numérique durable — [Nom du projet]
**Date :** [DATE]
**Auditeur·trice :** [NOM]
**URL :** [URL]
**Version :** [VERSION DU SKILL]

## Score global : [X]/90

| Axe | Score | Statut |
|---|---|---|
| 1. Hébergement et infrastructure | /10 | 🟢/🟡/🔴 |
| 2. Performance frontend | /10 | 🟢/🟡/🔴 |
| 3. Backend et code | /10 | 🟢/🟡/🔴 |
| 4. Analytics et tracking | /10 | 🟢/🟡/🔴 |
| 5. Sobriété IA | /10 | 🟢/🟡/🔴 |
| 6. GEO et visibilité | /10 | 🟢/🟡/🔴 |
| 7. Interface et design | /10 | 🟢/🟡/🔴 |
| 8. Gouvernance et Loi 25 | /10 | 🟢/🟡/🔴 |
| 9. Communication | /10 | 🟢/🟡/🔴 |

🟢 = 8-10 | 🟡 = 5-7 | 🔴 = 0-4

## Plan d'action priorisé

### Priorité 1 — Impact élevé, effort moyen (à faire dans 30 jours)
- [ ] Action 1 — [détail] [Impact : ★★★★★]
- [ ] Action 2 — [détail] [Impact : ★★★★]

### Priorité 2 — Impact moyen, effort faible (à faire dans 60 jours)
- [ ] Action 3 — [détail]
- [ ] Action 4 — [détail]

### Priorité 3 — Impact moyen, effort plus long (à planifier)
- [ ] Action 5 — [détail]

## Métriques de référence
- Score EcoIndex : [X/100 ou N/A] — mesuré le [DATE]
- Website Carbon : [X g CO2/visite] — mesuré le [DATE]
- Poids de page (mobile) : [X KB]
- Nombre de requêtes : [X]
- Hébergeur certifié : [Oui/Non — source]
```

---

## Bandes de score global

| Score /90 | Bande | Signification |
|---|---|---|
| 81-90 | 🟢 Exemplaire | Référence de durabilité numérique, peut communiquer la démarche |
| 63-80 | 🟡 Engagé | Bonne démarche, axes à renforcer identifiés |
| 45-62 | 🟠 En transition | Points critiques à traiter en priorité |
| < 45 | 🔴 À refondre | Refonte prioritaire — risques légaux et/ou impact élevé |
