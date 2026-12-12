<div align="center">

[![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README_FR.md) · [![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md)

# NeoMundi Measurement

**[Créer une clé API — 500 observations offertes](https://controltower.neomundi.io/welcome)**

**Une couche de mesure.**  
**De multiples cas d’usage.**  
**De multiples infrastructures.**

### Une infrastructure indépendante de mesure de l’IA pour vos systèmes existants.

L'infrastructure de mesure fournit les observations traçables et la provenance des signaux qui alimentent les usages d'audit, de qualité et d'Evidence Packs, à commencer par la documentation EU AI Act.

Utilisez les mesures REST après appel ou le proxy de génération SSE pour éclairer le pilotage de vos systèmes existants. Les politiques et leur application restent du ressort de l'application intégratrice.

Ce dépôt documente l'**instrument de mesure** lui-même : les contrats REST et SSE, les signaux, leur provenance et leurs états d'indisponibilité. Un signal non mesuré n'est jamais publié comme un nombre.

[Architecture produit](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md) · [Audit des capacités](https://github.com/neomundi-io/.github/blob/main/docs/V2_FUNCTIONAL_AUDIT_2026-11-15.md) · [Tous les composants](https://github.com/orgs/neomundi-io/repositories)

**INSTALL → TRACE → MEASURE → VERIFY → ACT**

[![Evidence Pack EU AI Act](https://img.shields.io/badge/EU_AI_Act-d%C3%A9monstration_Evidence_Pack-D4A545?style=flat-square)](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)
[![Measurement](https://img.shields.io/badge/Measurement-Mesurer-2563eb?style=flat-square)](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/README_FR.md)
[![Intégrations](https://img.shields.io/badge/Int%C3%A9grations-Catalogue-7c3aed?style=flat-square)](https://github.com/neomundi-io/neomundi-integrations)
[![Station](https://img.shields.io/badge/Station-Observer-0f766e?style=flat-square)](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md)
[![Evidence](https://img.shields.io/badge/Evidence-Verifier-D4A545?style=flat-square)](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/README.fr.md)
[![Use cases](https://img.shields.io/badge/Cas_d_usage-Explorer-64748b?style=flat-square)](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md)

**[Obtenir une première mesure](QUICKSTART.md)** · **[Explorer les cas d’usage](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md)**

**[neomundi.io](https://neomundi.io/)**

</div>

---

## Documentation et intégrations

[Commencer](START_HERE_FR.md) · [Première mesure](QUICKSTART.md) · [Guide API](API_INTEGRATION_GUIDE.md) · [Signaux](docs/MEASUREMENT_CONTRACT.md) · [Interopérabilité](docs/INTEROPERABILITY.md) · [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk) · [Connecteurs de framework](https://github.com/neomundi-io/neomundi-integrations) · [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp)

Les statuts techniques détaillés (REST, SSE, interopérabilité, SDK, MCP) figurent dans [Statut des intégrations](#statut-des-intégrations).

---


## L'attacher à la pile que vous utilisez déjà

**Intégrez NeoMundi à votre pile d'IA existante.** Une API de mesure. Des intégrations publiées. Des preuves vérifiables.

Les contrats documentés ici sont ce qu'une intégration parle. Si votre application fait déjà tourner
l'un de ces hôtes, vous n'avez pas à les parler vous-même : attachez la mesure au point d'accroche
que l'hôte vous donne déjà, et l'observation porte la latence et le décompte de jetons **que cet
hôte a réellement observés**.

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
généré fait foi pour la liste complète et pour chaque niveau — cette page ne tient pas de décompte.

**E2** est calculé, pas revendiqué : la CI ouvre un fichier de preuve sous le dossier `evidence/` de
l'intégration et compare ses chiffres à ce que le manifeste affirme. Cela signifie des appels réels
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

Le même instrument permet de mesurer une réponse existante en REST ou de produire une génération accompagnée de mesures en SSE. Un transport réussi ne garantit pas que tous les signaux ont été mesurés. Le système destinataire conserve l’autorité d’interprétation et d’action.

---

## La chaîne de produits NeoMundi

**Measurement → Station → Evidence** : trois produits complémentaires le long de ce parcours, un parcours cohérent pour mesurer le comportement des IA et vérifier indépendamment les preuves techniques.

| Étape | Produit | Fonction |
|---|---|---|
| **1 · Mesurer** | [Measurement](https://github.com/neomundi-io/neomundi-runtime-measurement) | Produire des mesures versionnées, leurs statuts et la couverture des évaluateurs. Accès par [API REST](https://github.com/neomundi-io/neomundi-runtime-measurement), [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk) ou [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp). |
| **2 · Contextualiser** | [Station](https://github.com/neomundi-io/neomundi-station-public) | Organiser les observations et campagnes contrôlées, conserver la provenance et exporter les dossiers. |
| **3 · Vérifier** | [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) | Contrôler l’intégrité des archives, relier les artefacts et vérifier les attestations signées. [Mode d’emploi](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.fr.md) · [Démonstration](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.fr.md#contrôler-nos-chiffres--les-quatre-commandes). |

**Poursuivre :** [Explorer Station](https://github.com/neomundi-io/neomundi-station-public) · [Vérifier avec Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/README.fr.md) · [Discuter d’un pilote](mailto:contact@neomundi.io).

La chaîne a été qualifiée sur un cas expérimental réel Q-2 avec attestation Ed25519. Les contrôles techniques sont réussis, mais le verdict global Q-2 reste **PARTIAL**. Le corpus figé Q-2 demeure privé et ne constitue pas une démo publique.

---

NeoMundi mesure une exécution d’IA dans des conditions déclarées et renvoie un enregistrement structuré et horodaté. Votre système peut le conserver, comparer des observations compatibles ou demander un contrat d’interopérabilité signé.

NeoMundi ne décide **pas** si votre application doit autoriser, bloquer, rediriger ou approuver quoi que ce soit. L’interprétation, la politique et l’exécution restent sous l’autorité du système consommateur.

```text
Mesure ≠ Interprétation ≠ Politique ≠ Exécution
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

Le parcours principal mesure une exécution que vous détenez déjà. Il ne demande pas à NeoMundi de générer la réponse et ne nécessite aucune clé API de fournisseur.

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

Les valeurs `token_count: 1` et `latency_ms: 120` ci-dessus sont des données d’exemple illustratives, non mesurées et non issues d’une observation live.

La route et les champs sont confirmés par les documents d’intégration existants. Aucune valeur de réponse n’est affichée, car cette refonte n’a effectué aucun nouvel appel live. Conservez la réponse brute, ses versions et tous les états partiels ou indisponibles ; ne remplacez jamais une valeur absente par zéro.

[**Suivre le parcours REST complet →**](QUICKSTART.md)

## Ce que mesure NeoMundi

NeoMundi produit des signaux comportementaux et opérationnels bornés pour une observation. Selon la version déployée et les contrôles disponibles, ils peuvent concerner la stabilité, la cohérence, la factualité, la variabilité sémantique ou le risque.

Le vocabulaire du Metric Contract, les travaux expérimentaux `G`/`g_score`/`∆G` et les champs RGC sont distincts. Aucun mapping non documenté n’est sous-entendu. Consultez le [contrat de mesure](docs/MEASUREMENT_CONTRACT.md) et la [table d’interprétation](docs/MEASUREMENT_INTERPRETATION_TABLE.md).

## Fonctionnement

```text
Votre exécution d’IA
       ↓
API de mesure NeoMundi
       ↓
Enregistrement de mesure versionné
       ├──── contrat d’interopérabilité signé facultatif
       ↓
Votre stockage, interprétation, politique et action
```

L’API contient un champ historique nommé `governance.decision`. Les valeurs `ALLOW`, `FLAG`, `REROUTE`, `HUMAN_REVIEW` ou `STOP` sont des signaux de mesure—ni permissions, ni commandes, ni actions exécutées par NeoMundi. Le schéma impose `execution_permission_changed: false`.

## Ce que reçoit votre système

Une réponse peut contenir un identifiant, un horodatage, des versions, la provenance, des valeurs mesurées, l’état, la couverture, les limites et des champs consultatifs. Pour un échange portable, demandez un contrat JSON versionné, validez-le avec le schéma correspondant et vérifiez son empreinte SHA-256 et sa signature Ed25519/JWS.

## Statut des intégrations

Statuts vérifiés le **28 novembre 2026**.

| Parcours | Statut | Preuve et limite |
|---|---|---|
| API REST | **Disponible ; exemples qualifiés** | Route et champs confirmés. Valeurs illustratives jusqu’à leur capture live. |
| API SSE | **Alternative disponible** | NeoMundi appelle le fournisseur et reçoit son identifiant pour cet appel. |
| SDK Python 2.2.0 | **Qualifié en direct le 26 novembre 2026 : REST réussi, SSE réussi** | Qualifié contre la production en `measurement_version` 3.5.0 — quatre appels REST autorisés couvrant les deux métriques d'exécution présentes, chacune absente et les deux absentes, plus un flux SSE authentifié. N'ont **pas** été exercés : un agrégat retenu, un chemin d'erreur (402, 429…) ni plus d'un fournisseur SSE. [Preuves](https://github.com/neomundi-io/neomundi-python-sdk/tree/main/docs/evidence/) |
| Plugin MCP local 0.2.0 | **Évalué en pilote** | Qualification REST/SSE bornée le 26 octobre 2026. |
| Source MCP 0.3.0-rc.1 | **Release candidate** | Déploiement backend compagnon et nouvelle qualification requis. |
| MCP hébergé | **Transport validé ; contrat en attente** | Les preuves locales ne qualifient pas le serveur séparé. |
| Interop v0.1 | **Historique, signée, revérifiée** | Deux exemples passent schéma, empreinte et signature. |
| Interop v0.2 | **Schéma disponible ; exemples illustratifs** | Fixtures valides mais explicitement non signées et non live. |

## Données, confidentialité et provenance

Distinguez trois frontières :

1. **Données envoyées à la mesure.** REST peut inclure l’invite et la réponse. SSE transmet les paramètres et un identifiant fournisseur configuré.
2. **Traitements internes.** Le contenu peut être traité par les évaluateurs et services activés. Conservation et destinations dépendent du déploiement.
3. **Divulgation d’interopérabilité.** Le contrat signé exclut par conception les invites, réponses et identifiants bruts de fournisseur ou modèle.

Un export sans texte brut ne prouve pas qu’aucun texte brut n’a été traité en amont. Consultez [Données et confidentialité](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md).

## Confiance, conformité et protection des données

Runtime Measurement fournit des preuves techniques bornées : mesures, couverture, provenance, états indisponibles et contrats d'échange signés facultatifs. Ces éléments peuvent soutenir une démarche de gouvernance ou de conformité, mais ne constituent ni une évaluation de conformité, ni une décision juridique, ni une certification.

- [**AI Act & RGPD — preuves opérationnelles**](https://github.com/neomundi-io/ai-act-rgpd/blob/main/README_FR.md) — met en correspondance la contribution technique et les démarches de conformité, sans transférer les responsabilités juridiques à la couche de mesure.
- [**Protection des données et confidentialité**](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md) — documente ce qui peut être transmis à l'API et aux évaluateurs, ce que Station enregistre ou masque, et pourquoi la conservation doit être vérifiée par déploiement.

## Preuves

- Deux contrats historiques v0.1 ont été revérifiés pour le schéma, l’empreinte SHA-256 et la signature Ed25519/JWS.
- Les schémas v0.2 imposent des états partiels et indisponibles explicites.
- Les fixtures v0.2 sont des illustrations non signées, pas des observations de production.
- Le vérificateur Python a été contrôlé avec les exemples signés v0.1.
- Le code d’exemple de bout en bout n’est pas qualifié comme client de production.

## Limites architecturales

NeoMundi ne fournit ni verdict universel de vérité, ni certification de sécurité, ni détermination de conformité, ni moteur de politique, ni exécution automatique.

```text
stabilité élevée ≠ exactitude factuelle
FLAG ≠ erreur prouvée
ALLOW ≠ vérité ou permission prouvée
observation unique ≠ dérive
```

## Documentation

| Document | Objet |
|---|---|
| [START_HERE_FR.md](START_HERE_FR.md) | Choisir un parcours d’intégration. |
| [QUICKSTART.md](QUICKSTART.md) | Obtenir une mesure REST et un contrat facultatif. |
| [Guide API](API_INTEGRATION_GUIDE.md) | REST, SSE, erreurs et vérification. |
| [Contrat de mesure](docs/MEASUREMENT_CONTRACT.md) | Sens et limites des signaux. |
| [Interopérabilité](docs/INTEROPERABILITY.md) | Contrat, versions et vérification. |
| [Limites consommateur](docs/CONSUMER_BOUNDARIES.md) | Mesure, politique et action. |
| [VERSIONING.md](VERSIONING.md) | Versions et différences non résolues. |
| [schema/](schema/) | Schémas v0.1 et v0.2 faisant autorité. |
| [reference/python/](reference/python/) | Intégration pédagogique et vérificateur. |

## Infrastructure et programmes de soutien

La démarche indépendante d'observation et de mesure des IA de NeoMundi bénéficie de soutiens en matière d'infrastructure et de programmes d'accompagnement des startups :

- **[Infomaniak](https://www.infomaniak.com/)** — Partenaire infrastructure soutenant le développement de l'instrument indépendant d'observation des IA de NeoMundi.
- **[OVHcloud Startup Program](https://startup.ovhcloud.com/)** — NeoMundi participe au programme d'accompagnement des startups.
- **[NVIDIA Inception](https://www.nvidia.com/en-us/startups/)** — NeoMundi est membre du programme NVIDIA Inception destiné aux startups innovantes.

Ces relations soutiennent le développement de NeoMundi et n'impliquent ni certification ni approbation de ses résultats scientifiques.

## Limites connues

- Les valeurs de réponse sont illustratives sauf mention d’un exemple réel signé.
- Aucun mapping officiel ne réconcilie Metric Contract, vocabulaire `G` et champs RGC.
- `metric_version` et `measurement_version` ne sont pas réconciliés.
- Un exemple signé v0.1 combine `complete` et une couverture `0.6` ; il reste historique, pas modèle v0.2.
- Une observation unique n’établit ni tendance ni dérive.
- Les garanties globales de destination, conservation et effacement ne sont pas établies ici.
- SDK, MCP local et MCP hébergé ont des états de qualification différents.

---

**Une couche de mesure.**  
**De multiples cas d’usage.**  
**De multiples infrastructures.**

> **Votre système. Vos décisions. Notre signal de mesure.**
