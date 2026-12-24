<div align="center">

[![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README_FR.md) · [![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md)

# NeoMundi Measurement

Mesurez une réponse déjà produite par votre chatbot. Consultez les indicateurs disponibles et demandez un contrat signé pour partager le résultat.

[![Créer une clé API — 500 observations offertes](https://img.shields.io/static/v1?label=API&message=500%20observations%20offertes&color=1d4ed8&style=flat)](https://controltower.neomundi.io/welcome)

</div>

## Obtenez votre première mesure

**Sans clé**, ouvrez [une réponse réelle de l’API](examples/first-measurement.json) et [son reçu de vérification](examples/first-verification.json). Les deux fichiers portent le même `request_id`.

**Avec une clé [Control Tower](https://controltower.neomundi.io/welcome)**, exécutez cet exemple dans Bash avec curl 7.76 ou plus récent. La requête utilise une observation. Elle envoie les deux textes à NeoMundi sans appeler votre fournisseur d’IA. Utilisez des données d’essai.

```bash
read -rsp 'Clé API Control Tower : ' NEOMUNDI_API_KEY
printf '\n'
curl --fail-with-body --silent --show-error https://api.neomundi.io/v1/govern \
  -H 'Content-Type: application/json; charset=utf-8' -H @- \
  -d '{
    "source_type": "llm",
    "mode": "OBS",
    "llm_prompt": "Quelle est la capitale de la France ?",
    "llm_response": "Paris."
  }' <<EOF
X-API-Key: $NEOMUNDI_API_KEY
EOF
unset NEOMUNDI_API_KEY
```

## Lire les signaux

Gardez le JSON complet. Trois champs permettent de lire la mesure.

| Champ | Comment l’utiliser |
|---|---|
| `request_id` | Retrouver la mesure dans la console et demander son contrat. |
| `measurement.status` et `measurement.coverage` | Contrôler si la mesure est complète et connaître sa couverture. |
| `measured_signals` | Repérer les indicateurs calculés. Garder les valeurs absentes à `null`. |

Transmettez `raw_metrics.token_count` et `raw_metrics.latency_ms` uniquement si vous les avez observés. Ici, l’API les signale dans `measurement.absent_runtime_metrics`. Comparez les résultats à version de mesure identique. Un signal `ALLOW` ou `FLAG` laisse la décision à votre application.

## Preuves

1. [Demandez un contrat signé](QUICKSTART.md#2-request-the-signed-interoperability-contract) pour cet identifiant avec `POST /v1/rgc/contracts/{request_id}`.
2. Une fois le contrat émis, vérifiez-le sans clé via `GET /v1/rgc/verify/{request_id}`. Comparez l’identifiant et l’empreinte au contrat exporté.
3. Pour vérifier le contenu du fichier lui-même, suivez le [guide d’interopérabilité](docs/INTEROPERABILITY.md). La signature atteste l’origine et l’intégrité du contrat. L’exactitude de la réponse reste à évaluer.

## Choisissez votre parcours

| Objectif | Point de départ |
|---|---|
| Ajouter une mesure dans n8n auto-hébergé | [Connecteur et exemple n8n](https://github.com/neomundi-io/n8n-nodes-neomundi) |
| Instrumenter un chatbot Python | [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/README_FR.md) ou [intégrations](https://github.com/neomundi-io/neomundi-integrations/blob/main/README_FR.md) |
| Mesurer depuis un agent | [Connecteur MCP](https://github.com/neomundi-io/neomundi-measurement-mcp/blob/main/README_FR.md) |
| Suivre la génération d’une réponse en direct | [API de flux SSE](API_INTEGRATION_GUIDE.md#3-step-1--v1governstream-get-the-model-response) |
| Étudier plusieurs observations ou vérifier une archive | [Station](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) et [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/README.fr.md) |

## Données, confidentialité et provenance

La mesure REST transmet votre question et la réponse. Certaines mesures conservent des extraits de la réponse.
En mode SSE, NeoMundi reçoit aussi les paramètres de génération et l’identifiant d’accès au fournisseur. [Traitements et conservation](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md).

## Statut des intégrations

[Mesures REST 3.8.0 du SDK Python](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/docs/COMPATIBILITY_380.md) · [Catalogue des connecteurs et niveaux de preuve](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md) · [Historique des vérifications](START_HERE_FR.md#statut-des-intégrations)

## Documentation

[Guide de la mesure](START_HERE_FR.md) · [Parcours REST complet](QUICKSTART.md) · [Sens des indicateurs](docs/MEASUREMENT_CONTRACT.md) · [Cas d’usage](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md) · [Discuter d’un pilote](mailto:contact@neomundi.io)
