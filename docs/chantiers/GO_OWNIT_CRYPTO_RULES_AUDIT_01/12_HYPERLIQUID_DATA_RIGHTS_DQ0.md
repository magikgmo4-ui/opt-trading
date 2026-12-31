---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_DATA_RIGHTS_DQ0
doc_type: audit_data_rights
repo: opt-trading
project: opt-trading
go_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01
status: open
lifecycle_stage: continuity
surface: chantier
source_kind: canonical
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/11_MARKET_DATA_COLLECTION_PROTOCOL.md
---

# V8 — DQ0 droits d'utilisation Hyperliquid

> **État V16 prioritaire :** snapshot historique conservé ; ne pas exécuter les anciens points de reprise ni demander un nouvel envoi H01. H01_EMAIL/D01 ACK_VERIFIED, formulaire wallet non soumis, Student CLOSED_FINAL, DQ0 HOLD et attache HOLD. Reprendre [NEXT](NEXT.md), [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md).

31 décembre 2026 (Montréal). **PARTIAL_DOC / HOLD — aucune autorisation juridique générale établie.** Ce document n'est ni une licence, ni un avis juridique, ni une acceptation de conditions. Source marché externe, pas le moteur OWNIT.

## 13_ESTABLISHED — preuves documentaires
- [Historical data (S39)](https://hyperliquid.gitbook.io/hyperliquid-docs/historical-data) indique qu'il est possible de constituer d'autres historiques en enregistrant les données de l'API. La documentation d'accès est un indice positif d'usage prévu, non une licence couvrant chaque usage. Les archives AWS sont requester-pays, sans garantie de couverture. Pas d'accès AWS.
- [Info (S36)](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint), [API servers (S45)](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/api-servers), [WS subscriptions (S37)](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/websocket/subscriptions) et [limites (S38)](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits) documentent les interfaces et quotas publics ; pas de garantie de service ni de droits de redistribution.
- [SDK officiel (S46)](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/master/LICENSE.md) est MIT : licence du logiciel, pas licence explicite du flux de marché. Aucun SDK installé ni fork.
- [Terms (S44)](https://app.hyperliquid.xyz/terms) consultés mais texte/version non lisibles par ce canal. Aucun texte contractuel actuel complet vérifié ; ne pas interpréter ce résultat comme absence de restrictions.
- [Support officiel (S47)](https://hyperliquid.gitbook.io/hyperliquid-docs/support) : [formulaire](https://hyperliquid.zendesk.com/hc/en-us/requests/new) disponible. Préparer seulement. La documentation [accès node (S48)](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/foundation-non-validating-node) mentionne des modalités particulières : ne pas extrapoler aux API publiques, ni contourner restrictions/quotas. 
- Données trades WS : champs utilisateur et hash documentés (S37). Exclure ces champs à la projection avant écriture, journalisation ou export. Pas de payload brut, pas d'enrichissement d'adresse, pas de suivi de compte.
- [Perpetuals (S36)](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/perpetuals) montre un timestamp funding qui n'est pas aligné exactement à l'heure UTC : conserver ms source, association à la période à qualifier ; pas d'invention d'un timestamp.

| Usage envisagé | Qualification V8 | Décision |
|---|---|---|
| Lecture API publique sans wallet ni authentification de compte | DOC_SUPPORTED ; disponibilité/territoire/conditions à confirmer | HOLD réseau V8 |
| Constitution d'historique de données publiques par API | Usage documenté S39 ; licence précise non vérifiée | HOLD collecte réelle |
| Conservation privée locale, 7 j détail / 30 j agrégats, compression et traitement | Candidat ; droits, périmètre, durée et obligations non vérifiés | HOLD écriture |
| Analyse interne de spread, impact, funding et qualité (non trading) | Candidat ; usage privé/professionnel à préciser | HOLD données réelles |
| Export vers Trading Lab/partage multi-hôte, sauvegarde, données dérivées | Non qualifié, même agrégé | INTERDIT sans confirmation |
| Redistribution publique, commerciale, GitHub, revente, flux tiers | Non qualifié | INTERDIT |
| S3 historique requester-pays, accès node, comptes / ordres | Hors périmètre | INTERDIT |
| Accès depuis Québec/Canada, serveur et IP | Non confirmé par conditions actuelles | HOLD, aucun contournement |

## 14_HYPOTHESIS
L'usage d'un historique privé de marché minimal et d'agrégats internes pourrait être compatible avec l'usage documenté. Il ne devient pas un droit établi. La qualification AMF de OWNIT (D02 reportée) est distincte de celle de l'accès lecture seul Hyperliquid ; ni la disponibilité de la documentation ni le mode monitor-only ne valent approbation réglementaire. Ne pas conclure sur géoblocage à partir d'une copie tierce ou d'une règle node. Aucune donnée de marché réelle collectée.

## 15_REMAINING_GAP — DQ0
1. Obtenir Terms complets, datés, contrepartie et clauses applicables aux API directes ; vérifier usage depuis Québec et depuis lieu réel du serveur.
2. Préciser droits de capturer, normaliser, conserver et analyser les snapshots/trades publics/mark/oracle/funding/OHLCV, durées et obligations d'attribution, suppression, sécurité.
3. Distinguer données brutes, données dérivées, partage interne entre machines, sauvegarde, publication/vente, recherche privée et usage professionnel. Refuser publication/export tant que non établis.
4. Vérifier limitations IP/cadence et changements de conditions ; absence de réponse = NON QUALIFIÉ, pas de présomption d'accord.

## 16_TODO — demande écrite préparée, NON ENVOYÉE
Canal officiel S47 ; aucun identifiant utilisateur, wallet, clé ou détail financier. Envoyer seulement après autorisation spécifique (l'autorisation D01 OWNIT ne vaut pas pour Hyperliquid).

Subject: Public market-data API — private research, retention and derived data permissions

Hello, could you point us to the current Terms and market-data licence governing direct read-only public REST and WebSocket access? For a private non-execution research project on BTC, ETH and SOL perpetuals, we would like to clarify: (1) whether access from Québec, Canada, and a separately located server is allowed, (2) permission to collect and normalize public order-book snapshots, trades with addresses and transaction hashes excluded, OHLCV, funding and mark/oracle context, (3) local private retention for seven days of observations and thirty days of aggregated statistics, backup and deletion requirements, (4) internal use and transfer of derived non-identifying statistics across our own private machines, including any professional/research distinctions, (5) attribution, redistribution restrictions, IP rate limits and notification of changes. No execution, wallet, account access, commercial redistribution or paid archive access is planned. Please identify the current dated terms and any further approvals required. Thank you.

Réponse à archiver sous forme de preuve datée expurgée. Faire examiner les clauses ambiguës si besoin. DQ0 ne passe qu'avec droits et accès établis, et décision opérateur séparée sur budget, machine et collecte. Aucun nouvel envoi cette session ; D01 OWNIT accusé uniquement, D02 reportée, G01–G09 ouverts.

[Préflight Student Lab](13_COLLECTOR_PREFLIGHT_STUDENT_LAB.md) · [Protocole V7](11_MARKET_DATA_COLLECTION_PROTOCOL.md) · [NEXT](NEXT.md)
