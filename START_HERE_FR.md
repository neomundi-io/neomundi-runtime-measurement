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
| Intégrer depuis Python | [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk) | 2.2.0 qualifié en direct (REST et SSE) |
| Connecter un agent avec MCP | [Connecteur MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) | 0.2.0 local évalué en pilote ; source 0.3.0-rc.1 |
| Valider un contrat portable | [Interopérabilité](docs/INTEROPERABILITY.md) | Exemples v0.1 signés ; schéma et fixtures v0.2 |
| Comprendre les signaux | [Contrat de mesure](docs/MEASUREMENT_CONTRACT.md) | Contrat sémantique Draft v0.0 |
| Utiliser l’instrument hébergé | [NeoMundi Station](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) | Accès au cas par cas |

## Parcours principal

```text
Votre invite et votre réponse existantes
                 ↓
           POST /v1/govern
                 ↓
     Réponse de mesure versionnée
                 ↓
 Contrat d’interopérabilité signé (sur demande)
                 ↓
 Votre interprétation, politique et action
```

NeoMundi mesure ; votre système décide. `governance.decision` est un signal consultatif sur lequel votre système agit selon sa propre politique.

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

Chaque signal arrive avec son propre statut : vous savez toujours ce qui a été mesuré. Un signal absent est déclaré indisponible — lisez-le comme indisponible, pas comme zéro. Stabilité, factualité et dérive sont des mesures distinctes ; une tendance se lit sur une série d’observations. Chaque contrat se lit selon la version de schéma qu’il déclare.
