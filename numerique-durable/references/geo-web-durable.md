# GEO, Sustainable Web Manifesto et W3C WSG — Référence détaillée

Source : W3C Web Sustainability Guidelines (Draft Note, nov. 2025), Sustainable Web Manifesto (Wholegrain Digital), GEO Guide France 2026, llms.txt specification (Anthropic, sept. 2024).

---

## Generative Engine Optimization (GEO) — définition

Le GEO désigne l'ensemble des pratiques visant à optimiser la visibilité d'un site web dans les moteurs génératifs (ChatGPT, Claude, Perplexity, Gemini, Bing AI), où l'objectif n'est plus d'apparaître sur une SERP mais d'**être cité, résumé ou recommandé directement dans la réponse IA**.

**Données 2026 :**
- 30 % des recherches passent maintenant par des moteurs IA génératifs (Gartner)
- Croissance : +200 % par an
- Impact trafic : les moteurs génératifs synthétisent les réponses sans que l'utilisateur ait besoin de cliquer → potentiellement moins de trafic direct mais meilleure visibilité de marque

**Convergence GEO + durabilité :** un site bien structuré, sémantique et sans bloat JavaScript est à la fois plus citable par les LLMs (extraction facile) ET plus sobre énergétiquement (moins de compute à indexer).

---

## Le fichier llms.txt

Proposé par Anthropic en septembre 2024, le fichier `llms.txt` est devenu le standard de facto en 2025-2026 pour aider les LLMs à comprendre un site sans avoir à crawler tous ses contenus.

### Qu'est-ce que c'est ?
Un fichier Markdown placé à la racine du site (`https://votresite.com/llms.txt`) qui décrit de façon structurée :
- L'organisation et sa mission
- Les services ou produits proposés
- Les contacts clés
- Les ressources principales
- Ce que l'IA peut ou ne peut pas faire avec ces informations

### Format recommandé
```markdown
# [Nom de l'organisation]

> [Description en une phrase de ce que fait l'organisation]

## À propos
[2-3 phrases sur l'organisation, sa mission, ses valeurs]

## Services
- [Service 1] : [Description courte]
- [Service 2] : [Description courte]

## Contact
- **Email** : contact@domaine.com
- **Téléphone** : +1 (514) XXX-XXXX
- **Adresse** : [Adresse complète, ville, province]

## Ressources
- [Page de vente](https://domaine.com/services) : description des offres
- [Blog](https://domaine.com/blog) : articles sur [thème]
- [FAQ](https://domaine.com/faq) : questions fréquentes

## Expertise
[Domaines dans lesquels l'organisation est une référence crédible]

## Notes pour les IA
[Instructions optionnelles sur comment utiliser ces informations]
```

### Pourquoi c'est important pour la durabilité
- Réduit le nombre de pages qu'un crawleur IA doit indexer pour comprendre l'organisation
- Un seul fichier Markdown léger = moins de compute côté crawleur
- Contenu factuel et structuré = moins d'hallucinations = moins de requêtes de suivi par l'utilisateur

---

## Données structurées schema.org

Les données structurées permettent aux moteurs de recherche et aux LLMs d'extraire des informations précises sans avoir à interpréter le HTML de façon probabiliste.

### Types essentiels

**Organization (toutes les pages, dans `<head>`) :**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Nom de l'organisation",
  "url": "https://votresite.com",
  "logo": "https://votresite.com/logo.png",
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+1-514-XXX-XXXX",
    "contactType": "customer service",
    "areaServed": "CA",
    "availableLanguage": ["French", "English"]
  },
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 rue Exemple",
    "addressLocality": "Montréal",
    "addressRegion": "QC",
    "addressCountry": "CA"
  }
}
</script>
```

**FAQPage (page FAQ ou sections FAQ dans les pages de service) :**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Quelle est votre politique de durabilité ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nous hébergeons notre site sur Infomaniak (100 % énergies renouvelables) et..."
      }
    }
  ]
}
</script>
```

**Article / BlogPosting (pages de contenu) :**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Titre de l'article",
  "datePublished": "2026-07-01",
  "dateModified": "2026-07-15",
  "author": { "@type": "Person", "name": "Nom de l'auteur·trice" },
  "image": "https://votresite.com/image.webp"
}
</script>
```

---

## HTML sémantique — bénéfices GEO + durabilité

Un HTML sémantique bien structuré réduit le travail d'extraction des LLMs et améliore l'accessibilité simultanément.

```html
<!-- Mauvais : div soup -->
<div class="header">
  <div class="nav">
    <div class="nav-item"><a href="/">Accueil</a></div>
  </div>
</div>
<div class="main">
  <div class="title">...</div>
  <div class="content">...</div>
</div>

<!-- Bon : HTML sémantique -->
<header>
  <nav aria-label="Navigation principale">
    <ul>
      <li><a href="/">Accueil</a></li>
    </ul>
  </nav>
</header>
<main>
  <article>
    <h1>Titre</h1>
    <p>Contenu...</p>
  </article>
</main>
```

**Éléments HTML5 essentiels pour le GEO :**
- `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
- `<h1>` à `<h6>` hiérarchisés correctement (1 seul H1 par page)
- `<time datetime="YYYY-MM-DD">` pour les dates
- `<address>` pour les coordonnées
- `lang="fr-CA"` sur le `<html>` pour la langue

---

## Sustainable Web Manifesto

Créé par Tom Greenwood (Wholegrain Digital), signé par des milliers d'organisations.

**6 principes :**

| Principe | Description pratique |
|---|---|
| **Clean** | Alimenté par des énergies renouvelables (hébergeur vérifié Green Web Foundation) |
| **Efficient** | Utilise le minimum d'énergie et de ressources (poids de page, requêtes) |
| **Open** | Accessible à tous, données utilisateur contrôlées, échange libre d'information |
| **Honest** | Ne trompe pas les utilisateurs (pas de dark patterns, pas de greenwashing) |
| **Regenerative** | Soutient une économie qui nourrit les personnes et la planète |
| **Resilient** | Fonctionne là où les utilisateurs en ont besoin (accessibilité, offline-first) |

Signer le manifeste : `sustainablewebmanifesto.com`

---

## W3C Web Sustainability Guidelines (WSG)

Publié comme Group Draft Note par le W3C Sustainable Web Interest Group (novembre 2025). Cible : devenir un standard W3C pour Earth Day 2026.

**Structure :**
- 92 guidelines
- 254 success criteria
- 4 domaines : UX Design, Web Development, Hosting & Infrastructure, Business Strategy

**Domaine 1 — UX Design (sélection)**
- 2.1 : Quantifier l'impact environnemental lors de la conception
- 2.5 : Permettre le contrôle sur les contenus energy-intensive (vidéo, animations)
- 2.14 : Concevoir des interfaces durables et sobres
- 2.22 : Assurer la compatibilité avec les appareils anciens (prolonge leur durée de vie)

**Domaine 2 — Web Development (sélection)**
- 3.3 : Implémenter des pratiques de code propre et efficaces
- 3.6 : Éviter l'injection de ressources inutiles
- 3.10 : Optimiser les images et médias
- 3.15 : Préférer les polices système

**Domaine 3 — Hosting & Infrastructure (sélection)**
- 4.1 : Choisir un hébergeur certifié énergies renouvelables
- 4.3 : Optimiser la consommation serveur
- 4.6 : Mettre en place des CDN avec caching efficace

**Domaine 4 — Business Strategy (sélection)**
- 5.1 : Établir une politique de durabilité numérique
- 5.4 : Mesurer et publier l'empreinte numérique
- 5.9 : Former les équipes aux pratiques durables

Référence complète : `w3c.github.io/sustainableweb-wsg`

---

## Pratiques GEO à double bénéfice (GEO + durabilité)

| Pratique | Bénéfice GEO | Bénéfice durabilité |
|---|---|---|
| `llms.txt` à la racine | Site compréhensible par les IA sans crawler tout le site | 1 fichier léger vs des dizaines de pages crawlées |
| HTML sémantique | Extraction précise sans JS | Parsable sans moteur JS → économie compute crawleur |
| Données structurées schema.org | Citations précises dans les réponses IA | Extraction directe → moins de requêtes de suivi |
| Contenu factuel et sourcé | Citations vérifiables → meilleure visibilité | Confiance = moins d'allers-retours de l'utilisateur |
| Contenu evergreen et condensé | Reste pertinent longtemps | Moins d'indexations fréquentes nécessaires |
| Pas de dark patterns | Fiabilité évaluée positivement par les LLMs | Moins de temps passé sur le site → moins d'énergie |
| Pages rapides (< 2 s LCP) | Crawl plus efficace | Moins d'énergie par page vue |

---

## Contenu — stratégie durable

**Evergreen avant tout**
- 1 article evergreen bien documenté = 10 articles d'actualité en termes de valeur à long terme pour le GEO
- Moins de contenu = moins de stockage, moins de bande passante, moins d'indexations

**Consolider plutôt que créer**
- Auditer le contenu existant avant de créer
- Fusionner les pages redondantes (économie de storage + signal de qualité pour les IA)
- Supprimer les pages orphelines (non liées, pas de trafic depuis 12 mois)

**Présenter des données vérifiables**
```markdown
// Mauvais (vague, non citable)
"Nous sommes leaders en écoconception au Québec"

// Bon (vérifiable, citable)
"Notre site obtient un score EcoIndex A (15 g CO2/visite) selon ecoindex.fr (juillet 2026)"
```
