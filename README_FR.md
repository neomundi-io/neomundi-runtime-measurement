<div align="center">

[![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README_FR.md) · [![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md)

# NeoMundi Measurement

Mesurez une exécution existante avec REST ou suivez les signaux pendant la génération avec SSE.

[![Créer une clé API — 500 observations offertes](https://img.shields.io/static/v1?label=API&message=500%20observations%20offertes&color=1d4ed8&style=flat)](https://controltower.neomundi.io/welcome)

[Première mesure](QUICKSTART.md) · [Choisir un parcours](START_HERE.md) · [Cas d’usage](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md)

</div>

---

## Documentation et intégrations

[Commencer](START_HERE_FR.md) · [Première mesure](QUICKSTART.md) · [Guide API](API_INTEGRATION_GUIDE.md) · [Signaux](docs/MEASUREMENT_CONTRACT.md) · [Interopérabilité](docs/INTEROPERABILITY.md) · [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk) · [Connecteurs de framework](https://github.com/neomundi-io/neomundi-integrations) · [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp)

Les statuts techniques détaillés (REST, SSE, interopérabilité, SDK, MCP) figurent dans [Statut des intégrations](#statut-des-intégrations).

---


## L'attacher à la pile que vous utilisez déjà

**Intégrez NeoMundi à votre pile d'IA existante.** Une API de mesure. Des intégrations publiées. Des preuves vérifiables.

Si votre application fait déjà tourner l'un de ces hôtes, attachez la mesure au point d'accroche
que l'hôte vous donne déjà. L'intégration parle pour vous les contrats documentés ici, et chaque
observation porte la latence et le décompte de jetons **que cet hôte a réellement observés**.

| Votre pile | Paquet | Preuve |
|---|---|---|
| LangChain | [`langchain-neomundi`](https://pypi.org/project/langchain-neomundi/) | **E2** |
| LiteLLM | [`litellm-neomundi`](https://pypi.org/project/litellm-neomundi/) | **E2** |
| MLflow | [`mlflow-neomundi`](https://pypi.org/project/mlflow-neomundi/) | **E2** |
| Microsoft Agent Framework | [`agent-framework-neomundi`](https://pypi.org/project/agent-framework-neomundi/) | **E2** |
| SDK OpenAI Agents | [`openai-agents-neomundi`](https://pypi.org/project/openai-agents-neomundi/) | **E2** |
| OpenTelemetry | [`otel-neomundi`](https://pypi.org/project/otel-neomundi/) | **E2** |
| Langfuse | [`langfuse-neomundi`](https://pypi.org/project/langfuse-neomundi/) | **E2** |

Le tableau liste les hôtes dont l'intégration porte le niveau de preuve **E2** ; la bibliothèque
publie aussi des intégrations en **E1**. Le [catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)
généré fait foi pour la liste complète et pour chaque niveau.

**E2** est calculé par la CI : elle ouvre un fichier de preuve sous le dossier `evidence/` de
l'intégration et compare ses chiffres à ce que le manifeste affirme. E2 signifie des appels réels
exécutés contre cette API et relus comme persistés.

**[Bibliothèque d'intégrations](https://github.com/neomundi-io/neomundi-integrations)** ·
**[Catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)**

## De l’interaction IA à la mesure consultable

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-fr-dark.svg">
    <img alt="Parcours de mesure : entrée, évaluateurs et couverture, observation versionnée avec provenance, puis consultation sous l’autorité du système destinataire." src="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-fr-light.svg" width="100%">
  </picture>
</p>

Le même instrument mesure une réponse existante en REST et produit en SSE une génération accompagnée de mesures. Chaque enregistrement indique quels signaux ont été mesurés et avec quelle couverture ; votre système garde toute l’autorité d’interprétation et d’action.

---

## La chaîne de produits NeoMundi

**Measurement → Station → Evidence** : trois produits complémentaires, un parcours cohérent pour mesurer le comportement des IA et vérifier indépendamment les preuves techniques.

| Étape | Produit | Fonction |
|---|---|---|
| **1 · Mesurer** | [Measurement](https://github.com/neomundi-io/neomundi-runtime-measurement) | Produire des mesures versionnées, leurs statuts et la couverture des évaluateurs. Accès par [API REST](https://github.com/neomundi-io/neomundi-runtime-measurement), [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk) ou [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp). |
| **2 · Contextualiser** | [Station](https://github.com/neomundi-io/neomundi-station-public) | Organiser les observations et campagnes contrôlées, conserver la provenance et exporter les dossiers. |
| **3 · Vérifier** | [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) | Contrôler l’intégrité des archives, relier les artefacts et vérifier les attestations signées. [Mode d’emploi](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.fr.md) · [Démonstration](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.fr.md#contrôler-nos-chiffres--les-quatre-commandes). |

**Poursuivre :** [Explorer Station](https://github.com/neomundi-io/neomundi-station-public) · [Vérifier avec Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/README.fr.md) · [Discuter d’un pilote](mailto:contact@neomundi.io).

La chaîne complète a fonctionné de bout en bout sur un cas expérimental réel (Q-2) avec attestation Ed25519 : tous les contrôles techniques sont réussis, et le verdict global Q-2, **PARTIAL**, est rapporté tel que mesuré. Le corpus figé Q-2 est conservé en privé.

---

NeoMundi mesure une exécution d’IA dans des conditions déclarées et renvoie un enregistrement structuré et horodaté. Votre système peut le conserver, comparer des observations compatibles et demander un contrat d’interopérabilité signé, vérifiable par tous.

NeoMundi mesure ; votre système décide. L’interprétation, la politique et l’exécution restent sous l’autorité du système consommateur.

```text
Mesure → Interprétation → Politique → Exécution
NeoMundi └────────────── votre système ──────────┘
```

## Choisissez votre parcours

| Objectif | Parcours | Point de départ |
|---|---|---|
| Mesurer une réponse déjà produite | REST `POST /v1/govern` | [Quickstart](QUICKSTART.md) |
| Générer via NeoMundi et recevoir un flux | SSE `POST /v1/govern/stream` | [Guide API](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response) |
| Intégrer depuis Python | SDK Python | [SDK](https://github.com/neomundi-io/neomundi-python-sdk) |
| Mesurer depuis un agent | Connecteur MCP | [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) |
| Valider un enregistrement portable | JSON Schema et signature | [Interopérabilité](docs/INTEROPERABILITY.md) |
| Utiliser l’instrument hébergé | NeoMundi Station | [Station](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) |

## Obtenez votre première mesure

Le parcours principal mesure une exécution que vous détenez déjà. Aucune clé API de fournisseur n’est nécessaire, et NeoMundi ne régénère pas la réponse.

```bash
curl -X POST "https://api.neomundi.io/v1/govern" \
  -H "X-API-Key: YOUR_NEOMUNDI_KEY" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{
    "source_type": "llm",
    "mode": "OBS",
    "llm_prompt": "Quelle est la capitale de la France ?",
    "llm_response": "Paris.",
    "raw_metrics": {"token_count": 1, "latency_ms": 120}
  }'
```

Renseignez `raw_metrics.token_count` et `raw_metrics.latency_ms` avec les valeurs observées par votre pile. Conservez la réponse complète : elle porte ses versions et l’état explicite de chaque signal, y compris partiel ou indisponible.

Chacun peut ensuite vérifier l’enregistrement, sans clé :

```bash
curl https://api.neomundi.io/v1/rgc/verify/<request_id>
```

[**Suivre le parcours REST complet →**](QUICKSTART.md)

## Ce que mesure NeoMundi

NeoMundi produit des signaux comportementaux et opérationnels bornés pour chaque observation. Selon la version déployée et les contrôles activés, ils portent sur la stabilité, la cohérence, la factualité, la variabilité sémantique ou le risque.

Le vocabulaire du Metric Contract, les travaux expérimentaux `G`/`g_score`/`∆G` et les champs RGC sont chacun documentés selon leurs propres termes dans le [contrat de mesure](docs/MEASUREMENT_CONTRACT.md) et la [table d’interprétation](docs/MEASUREMENT_INTERPRETATION_TABLE.md).

## Fonctionnement

```text
Votre exécution d’IA
       ↓
API de mesure NeoMundi
       ↓
Enregistrement de mesure versionné
       ├──── contrat d’interopérabilité signé (sur demande)
       ↓
Votre stockage, interprétation, politique et action
```

`governance.decision` est un signal consultatif — `ALLOW`, `FLAG`, `REROUTE`, `HUMAN_REVIEW` ou `STOP` — sur lequel votre système agit selon sa propre politique. Le schéma d’interopérabilité fixe `execution_permission_changed` à `false` : le signal informe, votre système exécute.

## Ce que reçoit votre système

Une réponse contient un identifiant, un horodatage, des versions, la provenance, des valeurs mesurées, l’état, la couverture, les limites et des champs consultatifs. Pour un échange portable, demandez un contrat JSON versionné avec `POST /v1/rgc/contracts/{request_id}`, validez-le avec le schéma correspondant et vérifiez son empreinte SHA-256 et sa signature Ed25519/JWS.

## Statut des intégrations

Statuts vérifiés le **28 novembre 2026**.

| Parcours | Statut | Preuve |
|---|---|---|
| API REST | **Disponible — parcours principal** | Route et champs confirmés par le code d’intégration. |
| API SSE | **Disponible** | NeoMundi appelle le fournisseur avec votre identifiant configuré et diffuse la réponse avec ses mesures. |
| SDK Python 2.2.0 | **Qualifié en direct le 26 novembre 2026 : REST réussi, SSE réussi** | Qualifié contre la production en `measurement_version` 3.5.0 — quatre appels REST autorisés couvrant les deux métriques d'exécution présentes, chacune absente et les deux absentes, plus un flux SSE authentifié. [Preuves](https://github.com/neomundi-io/neomundi-python-sdk/tree/main/docs/evidence/) |
| Plugin MCP local 0.2.0 | **Évalué en pilote** | Qualification REST/SSE en direct le 26 octobre 2026. |
| Source MCP 0.3.0-rc.1 | **Release candidate** | Ajoute la validation du schéma de réponse. |
| MCP hébergé | **Transport validé** | Servi séparément du plugin local. |
| Interop v0.1 | **Signée, revérifiée** | Deux exemples passent schéma, empreinte et signature. |
| Interop v0.2 | **Schéma disponible** | Impose des états partiels et indisponibles explicites ; les fixtures fournies illustrent la structure. |

## Données, confidentialité et provenance

Trois frontières claires :

1. **Données envoyées à la mesure.** REST transmet l’invite et la réponse. SSE transmet les paramètres de génération et votre identifiant fournisseur configuré.
2. **Traitements internes.** Le contenu est traité par les évaluateurs et services activés du déploiement.
3. **Divulgation d’interopérabilité.** Le contrat signé exclut par conception les invites, réponses et identifiants bruts de fournisseur ou de modèle.

Destinations de traitement et conservation sont détaillées dans [Données et confidentialité](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md).

## Confiance, conformité et protection des données

Runtime Measurement fournit des preuves techniques — mesures, couverture, provenance, états indisponibles explicites et contrats d’échange signés — sur lesquelles vos équipes de gouvernance et de conformité peuvent s’appuyer.

- [**AI Act & RGPD — preuves opérationnelles**](https://github.com/neomundi-io/ai-act-rgpd/blob/main/README_FR.md) — met en correspondance la contribution technique et les démarches de conformité, les responsabilités juridiques restant à l’organisation.
- [**Protection des données et confidentialité**](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md) — documente ce qui est transmis à l'API et aux évaluateurs, ce que Station enregistre ou masque, et comment la conservation se vérifie par déploiement.

## Preuves

- Deux contrats v0.1 sont revérifiés indépendamment pour le schéma, l’empreinte SHA-256 et la signature Ed25519/JWS.
- Les schémas v0.2 imposent des états partiels et indisponibles explicites.
- Le vérificateur Python est contrôlé avec les exemples signés v0.1.
- Tout enregistrement se vérifie publiquement avec `GET /v1/rgc/verify/{request_id}`, sans clé.

Voir le [statut des sources](source-notes/SOURCE_STATUS.md) pour la provenance et le poids des preuves.

## Lire les signaux

Chaque signal mesure une chose, et l’enregistrement indique ce qui a été mesuré :

- stabilité et exactitude factuelle sont des signaux distincts ;
- `FLAG` et `ALLOW` sont des signaux consultatifs pour votre politique ;
- un signal absent est déclaré indisponible, jamais zéro ;
- dérive et tendance se lisent sur une série d’observations.

## Documentation

| Document | Objet |
|---|---|
| [START_HERE_FR.md](START_HERE_FR.md) | Choisir un parcours d’intégration. |
| [QUICKSTART.md](QUICKSTART.md) | Obtenir une mesure REST et un contrat signé. |
| [Guide API](API_INTEGRATION_GUIDE.md) | REST, SSE, erreurs et vérification. |
| [Contrat de mesure](docs/MEASUREMENT_CONTRACT.md) | Sens et portée des signaux. |
| [Interopérabilité](docs/INTEROPERABILITY.md) | Contrat, versions et vérification. |
| [Limites consommateur](docs/CONSUMER_BOUNDARIES.md) | Comment la mesure alimente votre politique et votre action. |
| [VERSIONING.md](VERSIONING.md) | Schémas de version. |
| [schema/](schema/) | Schémas v0.1 et v0.2 faisant autorité. |
| [reference/python/](reference/python/) | Intégration de référence et vérificateur. |

## Infrastructure et programmes de soutien

La démarche indépendante d'observation et de mesure des IA de NeoMundi bénéficie de soutiens en matière d'infrastructure et de programmes d'accompagnement des startups :

- **[Infomaniak](https://www.infomaniak.com/)** — Partenaire infrastructure soutenant le développement de l'instrument indépendant d'observation des IA de NeoMundi.
- **[OVHcloud Startup Program](https://startup.ovhcloud.com/)** — NeoMundi participe au programme d'accompagnement des startups.
- **[NVIDIA Inception](https://www.nvidia.com/en-us/startups/)** — NeoMundi est membre du programme NVIDIA Inception destiné aux startups innovantes.

---

**Une couche de mesure.**  
**De multiples cas d’usage.**  
**De multiples infrastructures.**

> **Votre système. Vos décisions. Notre signal de mesure.**
