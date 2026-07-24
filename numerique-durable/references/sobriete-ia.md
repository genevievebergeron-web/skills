# Sobriété IA dans les projets numériques — Référence détaillée

Source : Green Software Foundation, AFNOR Spec 2314 "IA frugale", AI Impact Calculator (aiimpactcalculator.com), Alliance Green IT (2025), greenplaces.com, research papers sur l'empreinte IA.

---

## L'impact réel de l'IA — chiffres clés

- **L'inférence représente 60-80 %** de l'empreinte vie entière d'un modèle (vs entraînement = 20-40 %)
- **Google a vu ses émissions augmenter de 48 %** entre 2019 et 2023, principalement à cause de l'IA
- La consommation énergétique mondiale des data centers devrait **doubler entre 2022 et 2026** en raison de l'IA
- Entraîner Mistral Large 2 = 20 400 tonnes CO2e + 281 000 m³ d'eau + 660 kg de ressources
- Un appel GPT-4o consomme ~0,001-0,01 kWh selon la longueur ; multiplié par des millions d'appels/jour, l'impact s'accumule

**Conclusion pratique :** l'entraînement est fait une fois. Ce qui compte au quotidien, c'est l'inférence — chaque appel API LLM que votre application fait.

---

## AFNOR Spec 2314 "IA frugale"

Référentiel français (2024) pour une utilisation sobre et responsable de l'intelligence artificielle.

**3 piliers :**
1. **Mesure** : quantifier l'empreinte de chaque flux IA (tokens consommés, énergie, eau)
2. **Optimisation** : sélection de modèle adaptée, prompts efficaces, caching
3. **Gouvernance** : politique d'usage IA de l'organisation, reporting, formation

**Principes clés AFNOR 2314 :**
- Choisir le modèle le plus petit capable d'accomplir la tâche
- Documenter les décisions de sélection de modèle
- Auditer régulièrement les flux IA automatisés
- Communiquer honnêtement sur l'usage IA (pas de "IA responsable" sans mesure)

---

## Sélection du modèle — le levier principal

**Principe :** "Appeler moins, pas entraîner moins. La vraie question est : est-ce que ça méritait un modèle ?"

### Hiérarchie de sélection
| Complexité de la tâche | Modèle recommandé | Économie vs grand modèle |
|---|---|---|
| Classification, extraction simple, oui/non | Haiku, Flash, Llama 3.2 3B | ~10× moins d'énergie |
| Résumé court, transformation structurée | Sonnet, GPT-4o-mini, Mistral 8×7B | ~5× moins d'énergie |
| Raisonnement complexe, génération créative longue | Opus, GPT-4o, Claude Sonnet 5 | Base de référence |
| Systèmes embarqués, IoT | Phi-3, Llama 3.2 1B | ~50× moins d'énergie |

### Cartographier les tâches IA de votre projet
Avant de choisir un modèle, lister toutes les tâches IA et les catégoriser :

| Tâche | Input moyen | Output moyen | Fréquence/jour | Modèle actuel | Modèle recommandé |
|---|---|---|---|---|---|
| Tagger une image produit | 100 tokens | 20 tokens | 5 000 | GPT-4o | Haiku / Flash |
| Résumer un article client | 500 tokens | 150 tokens | 200 | GPT-4o | Sonnet / Mistral |
| Rédiger une réponse complexe | 1 500 tokens | 800 tokens | 50 | GPT-4o | GPT-4o (justifié) |

---

## Prompt caching — réduction ~90 % des tokens répétés

Le prompt caching permet de réutiliser les parties stables d'un prompt (system prompt, contexte long) sans les re-envoyer et re-traiter à chaque appel.

### Anthropic (Claude)
```python
import anthropic

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": "Votre system prompt long ici (> 1024 tokens pour bénéficier du cache)",
            "cache_control": {"type": "ephemeral"}  # Active le caching
        }
    ],
    messages=[{"role": "user", "content": "Question spécifique"}]
)
# Premier appel : coût normal
# Appels suivants dans les 5 min : ~90% de réduction sur les tokens du system prompt
```

### OpenAI
```python
# OpenAI active le prompt caching automatiquement pour les prompts > 1024 tokens
# Aucune configuration requise — vérifier dans le dashboard les "cached_tokens"
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "Long system prompt..."}, # Mis en cache auto si > 1024 tokens
        {"role": "user", "content": "Question"}
    ]
)
```

### Quand le prompt caching s'applique
- **Fonctionne pour :** system prompts longs et stables, documents de référence, exemples few-shot
- **Ne fonctionne pas pour :** messages utilisateur variables (par définition uniques)
- **Fenêtre de cache :** 5 minutes (Anthropic ephemeral) ou plus long selon les fournisseurs

---

## Optimisation des prompts

**Données :** réduire la taille des prompts de 40 % → économie estimée ~3 kg CO2/an pour une application à 10 000 appels/jour.

### Techniques d'optimisation

**1. Supprimer les politenesses inutiles**
```
// Mauvais (tokens gaspillés)
"Pourriez-vous s'il vous plaît, si vous en avez le temps, analyser ce texte et me donner..."

// Bon
"Analyse ce texte. Retourne: ton, mots-clés (max 5), sentiment [positif/négatif/neutre]."
```

**2. Formater la sortie attendue explicitement**
```
// Mauvais (génère une réponse verbose)
"Extrais les informations importantes de ce document"

// Bon (contraint et réduit l'output)
"Extrais en JSON: {nom, email, téléphone, date}. Si absent: null."
```

**3. Exemples few-shot ciblés**
- 2-3 exemples suffisent pour la plupart des tâches
- Des exemples trop nombreux = tokens gaspillés
- Si les exemples sont identiques à chaque appel → mettre dans le system prompt caché

**4. Max tokens adaptatif**
```python
# Mettre max_tokens selon la tâche, pas une valeur universelle haute
response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=100,  # Pour une classification — pas 4096 !
    messages=[...]
)
```

---

## Cache des réponses IA

Pour les requêtes identiques ou très similaires, mettre en cache la réponse plutôt que de rappeler l'API.

```python
import redis
import hashlib
import json

redis_client = redis.Redis()

def get_ai_response(prompt: str, model: str) -> str:
    # Clé de cache basée sur le hash du prompt + modèle
    cache_key = f"ai:{hashlib.md5(f'{model}:{prompt}'.encode()).hexdigest()}"

    # Vérifier le cache
    cached = redis_client.get(cache_key)
    if cached:
        return json.loads(cached)

    # Appeler l'API
    response = call_llm_api(prompt, model)

    # Mettre en cache (TTL 24h pour les réponses stables)
    redis_client.setex(cache_key, 86400, json.dumps(response))
    return response
```

**Quand cacher les réponses IA :**
- Descriptions de produits (stable jusqu'à mise à jour)
- Réponses FAQ générées
- Classifications de catégories
- Résumés de contenu qui ne change pas

**Quand NE PAS cacher :**
- Réponses personnalisées par utilisateur
- Contenu temps réel
- Réponses créatives qui doivent varier

---

## Batching des requêtes

```python
# Mauvais : 100 appels API séparés
results = []
for item in items[:100]:
    result = call_llm(f"Classifie: {item}")
    results.append(result)

# Bon : 1 appel avec batch
prompt = "Classifie chacun des éléments suivants. Retourne un JSON array.\n"
prompt += "\n".join([f"{i+1}. {item}" for i, item in enumerate(items[:100])])
result = call_llm(prompt)
results = json.loads(result)  # parser le JSON retourné
```

**Avantages du batching :**
- Réduit le nombre d'appels API (overhead fixe par appel)
- Meilleure utilisation du contexte disponible
- Coût souvent inférieur (certains fournisseurs ont des prix batch réduits)

---

## Carbon-aware routing

Les data centers IA ont des mix électriques très différents selon la région.

| Région | Fournisseur | Intensité CO2 estimée |
|---|---|---|
| Nordique (Stockholm, Oslo) | Any | ~15-50 gCO2/kWh |
| Montréal | AWS ca-central-1 | ~10-30 gCO2/kWh |
| Californie | AWS us-west-1 | ~200-300 gCO2/kWh |
| Virginie | AWS us-east-1 | ~400-500 gCO2/kWh |

**Outils :**
- `aiimpactcalculator.com` : estimateur d'empreinte par modèle et requête
- `electricitymap.org` : intensité carbone en temps réel par région

**Pratique :** pour les batch jobs IA non urgents, utiliser `electricitymap.org` API pour déclencher le traitement quand le grid est propre.

---

## Auditer les flux IA automatisés

Les agents IA et webhooks peuvent déclencher des milliers d'appels LLM sans supervision.

**Checklist d'audit IA :**
- [ ] Lister tous les flux qui appellent une API LLM (agents, crons, webhooks)
- [ ] Pour chaque flux : combien d'appels/jour ? Quel modèle ? Est-ce justifié ?
- [ ] Vérifier si une règle logique simple (regex, lookup) ne suffirait pas
- [ ] Activer les logs de tokens consommés par flux
- [ ] Mettre en place des alertes si la consommation de tokens dépasse un seuil

**Dashboard de surveillance recommandé :**
- LangSmith (LangChain) : trace les appels LLM avec tokens et coûts
- Helicone : proxy API avec monitoring et coûts
- Custom : logger `usage.input_tokens + usage.output_tokens` dans votre système de monitoring

---

## Règle de l'IA minimale

Avant d'intégrer un LLM dans un flux :

1. **Est-ce qu'une règle logique suffit ?** (if/else, regex, lookup table) → si oui, ne pas appeler de LLM
2. **Est-ce qu'un modèle plus petit suffit ?** (tester avec Haiku avant Opus)
3. **Est-ce que le résultat peut être mis en cache ?** (au moins partiellement)
4. **Est-ce que le prompt caching est activé ?** (pour les system prompts longs)
5. **Est-ce que les appels sont batchés ?** (pour les traitements en lot)
