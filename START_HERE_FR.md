# Commencer ici

[English](START_HERE.md) · [Français](START_HERE_FR.md)

[Station — Observer et expérimenter](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) · [Runtime Measurement — Mesurer et intégrer](README_FR.md) · [Use Cases — Applications, pilotes et preuves](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md) · [Créer un compte — ControlTower](https://controltower.neomundi.io/welcome)

[Organisation GitHub NeoMundi](https://github.com/neomundi-io)

NeoMundi Runtime Measurement est le point d’entrée développeur : mesurez une exécution d’IA, recevez un enregistrement versionné et exploitez le signal dans votre propre infrastructure.

## Choisissez votre parcours

| Vous souhaitez… | Point de départ | Statut |
|---|---|---|
| Mesurer une réponse existante | [Quickstart REST](QUICKSTART.md) | Parcours principal |
| Générer via NeoMundi et consommer SSE | [Guide API §3](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response) | Disponible |
| Intégrer depuis Python | [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/README_FR.md) | [Tests REST 3.8.0](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/docs/COMPATIBILITY_380.md) |
| Connecter un agent avec MCP | [Connecteur MCP](https://github.com/neomundi-io/neomundi-measurement-mcp/blob/main/README_FR.md) | [Versions publiées](https://github.com/neomundi-io/neomundi-measurement-mcp/releases) |
| Valider un contrat portable | [Interopérabilité](docs/INTEROPERABILITY.md) | Exemples v0.1 signés ; schéma et fixtures v0.2 |
| Comprendre les signaux | [Contrat de mesure](docs/MEASUREMENT_CONTRACT.md) | Contrat sémantique Draft v0.0 |
| Utiliser l’instrument hébergé | [NeoMundi Station](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) | Accès au cas par cas |
| Connecter n8n auto-hébergé | [Connecteur n8n](https://github.com/neomundi-io/n8n-nodes-neomundi) | [Paquet publié sur npm](https://www.npmjs.com/package/n8n-nodes-neomundi) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-fr-dark.svg">
    <img alt="Parcours de mesure : entrée, évaluateurs et couverture, observation versionnée avec provenance, puis consultation sous l’autorité du système destinataire." src="https://raw.githubusercontent.com/neomundi-io/neomundi-runtime-measurement/main/docs/assets/measurement-fr-light.svg" width="100%">
  </picture>
</p>

## Ce que vous envoyez

REST transmet l’invite et la réponse à mesurer. SSE transmet en plus les paramètres de génération et votre identifiant fournisseur configuré, afin que NeoMundi appelle le fournisseur pour vous. Le contrat d’interopérabilité signé exclut par conception les invites, réponses et identifiants bruts de fournisseur ou de modèle.

[Données et confidentialité](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md) détaille les traitements et la conservation.

## Ordre de lecture conseillé

1. [Quickstart](QUICKSTART.md)
2. [Guide d’intégration API](API_INTEGRATION_GUIDE.md)
3. [Contrat de mesure](docs/MEASUREMENT_CONTRACT.md)
4. [Limites du consommateur](docs/CONSUMER_BOUNDARIES.md)
5. [Interopérabilité](docs/INTEROPERABILITY.md)
6. [Versionnement](VERSIONING.md)
7. [Statut des sources](source-notes/SOURCE_STATUS.md)

## Lire les signaux

Chaque signal a son propre statut. Conservez les valeurs absentes. Une tendance se lit sur une série d’observations. Lisez chaque contrat selon la version du schéma qu’il déclare.

Le contrat de mesure distingue la stabilité, la cohérence, la factualité, la variabilité sémantique et le risque. Consultez la [table d’interprétation](docs/MEASUREMENT_INTERPRETATION_TABLE.md) pour les champs expérimentaux `G`, `g_score` et `∆G`.

`governance.decision` peut signaler `ALLOW`, `FLAG`, `REROUTE`, `HUMAN_REVIEW` ou `STOP` selon le contrat. Le schéma fixe `execution_permission_changed` à `false`. L’application reste responsable de toute action.

## Vérifier et relire une mesure

- Les [schémas](schema/) décrivent les contrats v0.1 et v0.2. Les exemples v0.1 signés servent à tester le [vérificateur Python](reference/python/) et les contrôles d’empreinte SHA-256 et de signature Ed25519/JWS. Les exemples de structure v0.2 couvrent aussi les mesures partielles ou indisponibles.
- [Station](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) conserve le contexte des campagnes. [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.fr.md) vérifie les archives et les attestations.
- Le niveau **E2** du [catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md) documente des appels réels dont la persistance a été vérifiée. Le contrôle automatique compare les résultats consignés et les déclarations de chaque intégration.
- [AI Act et RGPD](https://github.com/neomundi-io/ai-act-rgpd/blob/main/README_FR.md) décrit les apports et les limites des preuves techniques. L’organisation reste responsable de la conformité.

La chaîne complète a fonctionné de bout en bout sur un cas expérimental réel (Q-2) avec attestation Ed25519 : tous les contrôles techniques sont réussis, et le verdict global Q-2, **PARTIAL**, est rapporté tel que mesuré. Le corpus figé Q-2 est conservé en privé.

## Statut des intégrations

État historique au **28 novembre 2026**. Pour les versions actuelles, consultez le tableau en début de page.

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

## Infrastructure et programmes de soutien

La démarche indépendante d'observation et de mesure des IA de NeoMundi bénéficie de soutiens en matière d'infrastructure et de programmes d'accompagnement des startups :

- **[Infomaniak](https://www.infomaniak.com/)** — Partenaire infrastructure soutenant le développement de l'instrument indépendant d'observation des IA de NeoMundi.
- **[OVHcloud Startup Program](https://startup.ovhcloud.com/)** — NeoMundi participe au programme d'accompagnement des startups.
- **[NVIDIA Inception](https://www.nvidia.com/en-us/startups/)** — NeoMundi est membre du programme NVIDIA Inception destiné aux startups innovantes.
