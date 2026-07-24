# Analytics éco-responsables — Référence détaillée

Source : Plausible Analytics (2026), Fathom Analytics, humblytics.com, Masse Critique Guide Éco-Mesure Digital, recherches Loi 25 Québec.

---

## Pourquoi GA4 est problématique sur les 3 plans

### Plan environnemental
- **Poids du script GA4** : 25-45 KB de JavaScript chargé sur chaque page
- **Connexions tierces** : requêtes vers `google-analytics.com`, `googletagmanager.com`, `doubleclick.net`
- **Économie Plausible vs GA4** : sur un site de 10 000 visites/mois, Plausible économise ~4,5 kg CO2/an en réduisant le poids de page et le nombre de requêtes

### Plan légal (Loi 25 Québec)
- GA4 envoie des données personnelles (IP, identifiants) vers des serveurs Google aux États-Unis
- Transfert hors Québec sans protection adéquate = violation potentielle Loi 25
- Sans bannière de consentement opt-in conforme, toute collecte GA4 est non conforme
- Les amendes Loi 25 peuvent atteindre 25 M$ CAD ou 4 % du CA mondial

### Plan confidentialité
- GA4 dépose des cookies tiers et utilise des techniques de fingerprinting
- Les bloqueurs de publicité (30-40 % des internautes) bloquent GA4 → données incomplètes
- Google utilise les données collectées pour son propre usage publicitaire

---

## Comparatif détaillé des alternatives

| Outil | Poids script | Cookies | Sans fingerprinting | Loi 25 | RGPD natif | Hébergement | Prix/mois |
|---|---|---|---|---|---|---|---|
| **GA4** | 25-45 KB | Oui (3rd party) | Non | Non par défaut | Non natif | Serveurs Google (USA) | Gratuit |
| **Plausible** | < 1 KB | Non | Oui | Oui | Oui | EU + self-host option | ~9 USD |
| **Fathom** | < 1 KB | Non | Oui | Oui | Oui | EU (Canada dev) | ~14 USD |
| **Pirsch** | < 1 KB | Non | Oui | Oui | Oui | EU + self-host | Gratuit (100K vues/mo) |
| **Cabin** | < 1 KB | Non | Oui | Oui | Oui | Carbon-aware | Variable |
| **Simple Analytics** | < 3 KB | Non | Oui | Oui | Oui | EU (Pays-Bas) | ~9 USD |
| **Umami** (self-host) | < 2 KB | Non | Oui | Oui (si hébergé QC) | Oui | Self-host (votre serveur) | Gratuit |
| **Matomo** (self-host) | ~20 KB | Option | Option | Oui (si hébergé QC) | Oui | Self-host ou EU cloud | Gratuit / ~29 USD cloud |

### Recommandation principale
**Plausible** pour la plupart des sites : < 1 KB, aucun cookie, conformité Loi 25 native, tableau de bord simple, données exportables. Option self-host disponible pour héberger en Québec.

**Pirsch** si budget limité : tier gratuit généreux (jusqu'à 100 000 vues/mois).

**Umami self-host** sur serveur Infomaniak (Québec) si contrôle total des données est requis.

---

## Stratégie A — Migration complète depuis GA4

### Étapes
1. **Installer l'alternative** (ex. Plausible) sur toutes les pages
2. **Période de transition** : faire tourner les deux en parallèle pendant 30 jours pour valider les métriques
3. **Supprimer GA4** : retirer le tag GTM ou le snippet GA4 du code
4. **Supprimer GTM** si GA4 était la seule raison de GTM
5. **Nettoyer** : supprimer la propriété GA4, révoquer les accès OAuth, supprimer les données dans Google Analytics

### Métriques disponibles dans les alternatives légères
- Pages vues, visiteurs uniques, sessions
- Source de trafic (référents, UTM campaigns)
- Pays / région / ville
- Appareil (mobile, desktop, tablet) et OS
- Navigateur
- Durée de session
- Taux de rebond
- Pages les plus visitées

### Métriques absentes (et pourquoi c'est acceptable)
- Parcours utilisateur détaillé par session → perte de valeur : moyenne
- Audiences pour remarketing → perte de valeur : dépend de la stratégie pub
- Attribution multi-touch avancée → perte de valeur : élevée si Google Ads actif

---

## Stratégie B — Garder GA4 et minimiser l'empreinte

À utiliser uniquement si Google Ads est actif et que les données d'attribution sont critiques.

### Étape 1 — Implémentation sGTM (Server-Side GTM)

**Principe :** au lieu de charger les scripts GA4/Meta depuis le navigateur de l'utilisateur, les requêtes passent par votre propre serveur → un seul cookie first-party, aucun script tiers côté client.

```
// Sans sGTM (actuel)
Navigateur → google-analytics.com (3rd party)
           → googletagmanager.com (3rd party)
           → doubleclick.net (3rd party)

// Avec sGTM
Navigateur → analytics.votredomaine.com (1st party)
           → Votre serveur sGTM → google-analytics.com (serveur à serveur)
```

**Avantages :**
- Moins de scripts côté client → meilleure performance
- Cookies first-party → meilleure conformité Loi 25
- Données moins bloquées par les adblockers
- Possibilité de filtrer les données avant envoi à Google

**Mise en place :** conteneur serveur GTM sur Cloud Run (GCP), App Engine ou service dédié.

### Étape 2 — Limiter les events collectés

GA4 collecte par défaut une dizaine d'events automatiques. Les désactiver si non utilisés :

```js
// Dans la configuration GA4
gtag('set', 'user_properties', {
  // Ne pas utiliser Google Signals
});

// Désactiver events automatiques non nécessaires
gtag('config', 'G-XXXXXXXXXX', {
  'send_page_view': true,
  // Tout le reste désactivé par défaut
});
```

Events à garder : `page_view` + events de conversion intentionnels.
Events à désactiver : `scroll`, `file_download`, `video_start`, `video_progress`, `video_complete`, `click` (unless specifically needed).

### Étape 3 — Désactiver Google Signals

Google Signals = partage de données inter-appareils + publicité cross-site = transfert massif de données.

Dans GA4 : Admin → Collecte de données → Désactiver Google Signals.

### Étape 4 — Désactiver le partage de données avec Google

Admin → Paramètres de compte → Partage des données → Décocher toutes les cases sauf "Respect des exigences techniques".

### Étape 5 — Bannière de consentement conforme Loi 25

GA4 ne doit charger qu'après consentement opt-in explicite :

```js
// Charger GA4 seulement après consentement
document.getElementById('accepter').addEventListener('click', function() {
  localStorage.setItem('ga4_consent', 'true');
  loadGA4();
});

function loadGA4() {
  const script = document.createElement('script');
  script.src = 'https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX';
  document.head.appendChild(script);
}

// Au chargement : vérifier le consentement stocké
if (localStorage.getItem('ga4_consent') === 'true') {
  loadGA4();
}
```

### Étape 6 — Supprimer les pixels non essentiels

Chaque pixel de suivi = requête externe + données personnelles transférées.

| Outil | Poids | À garder si... |
|---|---|---|
| Meta Pixel | ~30 KB | Campagnes Meta actives avec budget > 1 000$/mo |
| LinkedIn Insight | ~20 KB | Campagnes LinkedIn actives |
| TikTok Pixel | ~25 KB | Campagnes TikTok actives |
| Hotjar | ~50 KB | Recherche UX active (supprimer après) |

**Règle :** si un outil de suivi tiers n'est pas connecté à une source de revenus active, le supprimer.

---

## Audit des pixels et scripts tiers — Procédure

```bash
# 1. Ouvrir DevTools Chrome → Network → cocher "Disable cache" → recharger
# 2. Filtrer par "third-party"
# 3. Pour chaque domaine tiers, noter :
#    - Taille du transfert
#    - Propriétaire (WHOIS ou builtwith.com)
#    - Si actif ou zombie

# Outil CLI alternatif
npx unlighthouse --site https://votresite.com --reporter json
# → génère un rapport des scripts tiers
```

### Score analytics pour l'audit numérique-durable

| Situation | Score /10 |
|---|---|
| Umami self-hosted QC + aucun tiers | 10 |
| Alternative légère (Plausible/Fathom/Pirsch) + no cookies | 10 |
| GA4 avec sGTM + consentement opt-in + Google Signals off | 7 |
| GA4 standard avec consentement opt-in conforme | 5 |
| GA4 sans consentement opt-in | 1 |
| GA4 + 3+ pixels tiers actifs sans consentement | 0 |

---

## Priorité aux initiatives locales québécoises et canadiennes

Prioriser les alternatives locales réduit la latence réseau, assure la conformité Loi 25 sans clause contractuelle additionnelle, et soutient l'économie numérique québécoise.

### Analytics — alternatives locales

| Outil | Siège | Avantage local | Loi 25 |
|---|---|---|---|
| **Umami** (self-hosted) | Open source | Hébergeable sur serveur QC/CA → données 100 % locales | Oui si hébergé QC |
| **canner.ca** | Québec | Stats d'hébergement intégrées pour sites hébergés chez eux | Oui (Québec) |
| Plausible | Lituanie (EU) | Conforme par design, option self-host | Oui |
| Pirsch | Europe | Gratuit tier, conforme | Oui |

---

## Marketing courriel éco-responsable

Le courriel est l'un des canaux marketing les plus durables en termes d'empreinte CO2 par conversion — mais les pratiques d'envoi (fréquence excessive, listes non nettoyées, HTML lourd) peuvent annuler cet avantage.

### Empreinte du courriel marketing

- 1 courriel sans pièce jointe = ~0,3 g CO2
- 1 courriel HTML riche avec images = ~4 g CO2
- 1 courriel avec pièce jointe (~1 MB) = ~50 g CO2
- Newsletter mensuelle à 10 000 abonnés (HTML moyen) ≈ 40 kg CO2/an
- **Nettoyage d'une liste** : supprimer les inactifs > 12 mois → économie directe proportionnelle

### Bonnes pratiques courriel durable

1. **Nettoyage trimestriel des listes** : supprimer les contacts sans engagement depuis 6-12 mois
2. **Double opt-in** : réduit les faux abonnés et améliore l'engagement (moins d'envois inutiles)
3. **HTML sobre** : éviter les images décoratives lourdes, préférer texte + 1 image significative
4. **Hébergement des images** sur le même serveur que le site (pas de CDN tiers supplémentaire)
5. **Segmentation** : envoyer à qui ça concerne, pas à toute la liste
6. **Fréquence réaliste** : la fréquence d'envoi optimale est celle que les abonnés attendent ; sur-envoyer = désabonnements + spam = ressources gaspillées
7. **Mesurer le taux d'ouverture et de clic** : arrêter les séquences avec < 10 % ouverture
8. **Désinscription facile** : 1 clic, immédiate — légalement obligatoire et éthiquement essentiel

### Alternatives de courriel local québécois/canadien (à prioriser)

| Outil | Siège | Points forts | Loi 25 | Prix indicatif |
|---|---|---|---|---|
| **Cyberimpact** | Montréal, QC | Plateforme québécoise, conformité Loi 25 native, support FR, données hébergées QC | Natif | Gratuit jusqu'à 500 contacts, puis ~22 $/mo |
| **Dialog Insight** | Québec City, QC | Plateforme marketing automatisée (courriel + SMS + push), entreprises, données QC | Natif | Sur devis (PME-ENT) |
| **Courielleur** | Québec | Solution québécoise de marketing courriel, CASL compliance, support français | Natif | Variable |
| **EcoSend** | Royaume-Uni | Première plateforme d'email marketing neutre en carbone certifiée, UI simple | Oui (RGPD) | ~19 USD/mo |

**Recommandation Québec :** **Cyberimpact** est la première recommandation pour les PME québécoises — plateforme entièrement en français, données hébergées au Québec, conformité Loi 25 sans action additionnelle, tarifs accessibles.

### Alternatives internationales durables (si aucune locale ne convient)

| Outil | Alternative à | Raison |
|---|---|---|
| **Brevo (ex-Sendinblue)** | Mailchimp | Hébergement EU, tier gratuit généreux (300 emails/jour), RGPD natif |
| **Listmonk** (self-host) | Mailchimp | Open source, hébergeable sur serveur QC, contrôle total |
| **EcoSend** | Constant Contact | Certifié carbon neutral, infrastructure renouvelable |

### À éviter ou minimiser

| Outil | Problème | Alternative |
|---|---|---|
| **Mailchimp** | USA (Loi 25), Intuit (gros corp), données cross-marketing | Cyberimpact, Brevo |
| **Klaviyo** | USA, lourd (tracking pixel propriétaire) | Dialog Insight, Cyberimpact |
| **HubSpot Email** | USA, très lourd, nécessite consentement opt-in | Cyberimpact + CRM local |
| **ActiveCampaign** | USA | Brevo ou Cyberimpact |
