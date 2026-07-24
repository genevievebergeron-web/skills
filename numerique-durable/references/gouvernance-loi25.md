# Gouvernance des données et Loi 25 Québec — Référence détaillée

Source : Loi 25 (Loi modernisant des dispositions législatives en matière de protection des renseignements personnels), CAI Québec, Commission d'accès à l'information du Québec, PIPEDA (Canada), RGPD (UE — référence de comparaison).

---

## Vue d'ensemble de la Loi 25

La Loi 25 est la réforme majeure de la protection des données personnelles au Québec, inspirée du RGPD européen. Elle s'applique à toutes les entreprises et organisations traitant des données de résidents québécois, quelle que soit la taille de l'organisation.

**Adoption et phases d'entrée en vigueur :**
- **Phase 1 (22 sept. 2022)** : Obligation de nommer un responsable de la protection des renseignements personnels (RPP), registre des incidents de confidentialité, politiques internes obligatoires, nouveaux critères de transfert hors Québec.
- **Phase 2 (22 sept. 2023)** : Déclaration des incidents à la CAI dans les 72 heures, droits des individus renforcés (portabilité, destruction, correction), évaluation des facteurs relatifs à la vie privée (ÉFVP) obligatoire pour les projets à risque élevé, consentement manifeste et libre exigé.
- **Phase 3 (22 sept. 2024)** : Droit à la portabilité des données en vigueur, profilage automatisé soumis à des obligations additionnelles, politiques de confidentialité publiées sur le site web obligatoires.

---

## Les 7 obligations clés pour les sites web et applications

### 1. Nommer un Responsable de la Protection (RPP)
- L'identité du RPP doit être publiée sur le site web
- Le RPP doit être joignable facilement
- Le RPP est responsable de l'ensemble des politiques de protection des données

### 2. Politique de confidentialité publiée sur le site web
La politique doit inclure :
- Les types de renseignements personnels collectés
- Les finalités de la collecte
- Qui a accès aux données
- Durée de conservation
- Droits des individus (accès, rectification, destruction, portabilité)
- Coordonnées du RPP
- Politique sur les cookies et le profilage

### 3. Consentement manifeste (opt-in)
**Ce qui change vs avant :** le consentement présupposé (opt-out) n'est plus suffisant.
- Le consentement doit être **explicite, libre, éclairé et spécifique à chaque finalité**
- Un seul consentement ne peut pas couvrir plusieurs finalités différentes
- Le consentement doit être aussi facile à retirer qu'à donner
- La bannière "En continuant à naviguer, vous acceptez" = non conforme

**Exemple de bannière conforme :**
```html
<!-- Non conforme (opt-out implicite) -->
<div>En utilisant ce site, vous acceptez nos cookies. [Continuer]</div>

<!-- Conforme (opt-in explicite par catégorie) -->
<div>
  <p>Nous utilisons des cookies pour améliorer votre expérience.</p>
  <label><input type="checkbox"> Cookies strictement nécessaires (toujours actifs)</label>
  <label><input type="checkbox"> Cookies analytiques (Plausible — sans données personnelles)</label>
  <label><input type="checkbox"> Cookies marketing (Meta Pixel, LinkedIn)</label>
  <button onclick="saveConsent()">Enregistrer mes préférences</button>
  <button onclick="acceptAll()">Tout accepter</button>
  <button onclick="rejectAll()">Tout refuser</button>
</div>
```

### 4. Registre des incidents de confidentialité
- Documenter TOUT incident (même ceux non déclarés à la CAI)
- Évaluer le risque de préjudice sérieux pour chaque incident
- Déclarer à la CAI dans les 72 heures si risque sérieux
- Notifier les personnes affectées sans délai si risque sérieux

**Gabarit de registre minimal :**
| Date de découverte | Nature de l'incident | Données impliquées | Nb personnes | Risque évalué | Action prise | Déclaré CAI |
|---|---|---|---|---|---|---|
| 2026-03-15 | Accès non autorisé BD | Emails, noms | 150 | Moyen | Mot de passe réinitialisé | Non |

### 5. Évaluation des Facteurs relatifs à la Vie Privée (ÉFVP)
Obligatoire pour tout nouveau projet impliquant des renseignements personnels à risque élevé :
- Projets d'IA traitant des données personnelles
- Systèmes de surveillance
- Partage de données avec des tiers
- Profilage automatisé

**L'ÉFVP doit répondre à :**
1. Quels renseignements personnels sont concernés ?
2. Pourquoi les collecter (finalité légitime) ?
3. Quels sont les risques pour les personnes ?
4. Quelles mesures de protection sont en place ?

### 6. Transferts hors Québec
Avant de transférer des données hors Québec (y compris vers des serveurs aux États-Unis) :
- Évaluer si le cadre juridique du pays destinataire offre une protection adéquate
- Conclure un accord contractuel si protection insuffisante
- Documenter l'évaluation

**Impact direct :**
- GA4 (Google, USA) : transfert hors Québec → nécessite évaluation + consentement opt-in
- Mailchimp/MailerLite (USA) : idem
- Hubspot (USA) : idem
- Stripe (USA) : données de paiement → idem
- Intercom, Zendesk (USA) : données de support → idem

**Alternatives conformes par défaut :**
- Hébergement sur serveur Québec (OVH Beauharnois, AWS ca-central-1 Montréal)
- Outils québécois/canadiens (Cyberimpact pour email, Dialog Insight, Courielleur)
- Outils EU avec clause de protection adéquate reconnue (Plausible, Infomaniak)

### 7. Droit à la portabilité (depuis sept. 2024)
Les individus peuvent demander leurs données dans un format technologique couramment utilisé.
- Prévoir un mécanisme d'export des données utilisateur (CSV, JSON)
- Délai de réponse : 30 jours

---

## Sanctions

**Amendes administratives CAI :**
- Jusqu'à **25 000 000 $ CAD** ou **4 % du chiffre d'affaires mondial** (le plus élevé des deux)

**Recours civil :**
- Les individus peuvent réclamer des dommages-intérêts
- Responsabilité civile de l'organisation ET de ses administrateurs

---

## Minimisation des données — principe fondamental

**Collecter uniquement les données nécessaires à la finalité déclarée.**

| Donnée | Nécessaire pour... | Peut-on l'éviter ? |
|---|---|---|
| Adresse email | Communication post-achat | Oui si une-seule transaction |
| Téléphone | Livraison physique | Oui pour digital |
| Date de naissance | Âge légal → 18+, vérifiable autrement | Souvent oui |
| IP de l'utilisateur | Analytics (GA4) | Oui avec Plausible (anonymise l'IP) |
| Comportement de navigation | Remarketing | Oui si pas de campagnes retargeting |

---

## Durée de conservation

**Principe :** conserver les données aussi longtemps que la finalité l'exige, puis les supprimer ou les anonymiser.

| Type de données | Durée recommandée |
|---|---|
| Données de contact clients actifs | Durée de la relation + 3 ans |
| Données de contact prospects inactifs | 1 an après dernier contact |
| Données de commandes | 7 ans (obligations fiscales) |
| Logs serveurs (IP, horodatage) | 30-90 jours |
| Données analytiques web (Plausible) | Paramétrable — recommandé 12 mois |

---

## Intersection WCAG + Loi 25 + Durabilité

Beaucoup d'obligations WCAG et Loi 25 convergent vers les mêmes pratiques sobres :

| Pratique | Bénéfice WCAG | Bénéfice Loi 25 | Bénéfice durabilité |
|---|---|---|---|
| Formulaires avec labels explicites | Accessibilité | Consentement clair | Moins de re-remplissage |
| Pas de dark patterns (case pré-cochée) | Confiance utilisateur | Consentement invalide sinon | Moins de désinscriptions/plaintes |
| Politique de confidentialité claire | Compréhension | Obligation légale | Moins de questions support |
| Minimisation des données collectées | N/A | Obligation légale | Moins de storage + requêtes DB |
| Chiffrement des données sensibles | N/A | Obligation sécurité | N/A |

---

## PIPEDA (Canada) vs Loi 25 (Québec)

| Aspect | PIPEDA (fédéral) | Loi 25 (Québec) |
|---|---|---|
| Portée | Commerce interprovinciaux, fédéral | Secteur privé québécois |
| Consentement | Souvent opt-out acceptable | Opt-in explicite requis |
| Amendes | Jusqu'à 100 000 $ CAD | Jusqu'à 25 000 000 $ CAD |
| Notif. incident | 72h si risque réel | 72h si risque de préjudice sérieux |

**Recommandation :** se conformer à Loi 25 = conformité PIPEDA automatique (Loi 25 est plus stricte).
