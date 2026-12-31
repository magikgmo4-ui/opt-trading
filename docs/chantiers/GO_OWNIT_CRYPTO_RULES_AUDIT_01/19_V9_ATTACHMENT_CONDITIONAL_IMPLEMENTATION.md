---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_ATTACHMENT_IMPLEMENTATION_V9
doc_type: conditional_implementation_plan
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/13_COLLECTOR_PREFLIGHT_STUDENT_LAB.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/18_V9_DQ0_RIGHTS_SUBMISSION.md
---

# V9 — Arbitrage Trading Lab / Student Lab et plan d'implémentation conditionnel

> **État V16 prioritaire :** snapshot historique conservé ; ne pas exécuter les anciens points de reprise ni demander un nouvel envoi H01. H01_EMAIL/D01 ACK_VERIFIED, formulaire wallet non soumis, Student CLOSED_FINAL, DQ0 HOLD et attache HOLD. Reprendre [NEXT](NEXT.md), [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md).

31 décembre 2026. **DOCUMENT_ONLY_HOLD**. Pas de module runtime, aucun nouveau GO ou réservation machine, réseau marché ou stockage réel. Les JSON et 86 preuves V8 demeurent historiques, inchangés et désactivés.

## 7_CANONICAL_STATE / 11_KEY_DECISIONS
- Rattachement fonctionnel retenu : **Trading Lab comme consommateur de recherche et d'évidence**, pas Student Lab comme produit final. PF_PERF_ENGINE_TRADING_LAB / MT_PERF_ENGINE_TRADING_LAB / MPP_PERF_ENGINE_TRADING_LAB. Le parent Trading Lab est OPEN / NOT_YET_ACCEPTED (99_PARENT_ACCEPTANCE_STATUS.md).
- Le MPP Trading Lab existant couvre event/position tracker, métriques de performance, scoring, API et tests. Il ne définit pas explicitement un collecteur historique externe. Donc `NEXT_ATTACH_TARGET` devient `SELECTED_FUNCTIONAL_PENDING_FORMAL_SCOPE` : pas d'attache structurelle effective, pas de promotion GO_PARENT_ATTACHED_TO_MASTER_PROJECT_PLAN, pas de PF nouveau ni mutation de MPP. Avant promotion, valider l'inscription de la recherche OWNIT comme dépendance/evidence_source ou une extension explicite du MPP, et réception/contrat consommateur. Le GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01 garde GO_PARENT et son unique child audit. Les objectifs contractuels OWNIT restent autonomes de la surface Perf.
- Le collecteur serait un **support P3 producteur**, pas un produit final autonome ; Data Center éventuel contrat producteur/consommateur (plus tard, pas d'ingestion dans le registre ni perf.db maintenant). Trading Lab ne doit recevoir que des agrégats/rapports autorisés par droits et contrat de données.
- Student/Ollama **CLOSED_FINAL**, NEXT_STUDENT_GO NONE, aucun runtime actif d'après machine split canonique (pas de vérification live). Décision V9 : exclu comme cible opérationnelle actuelle ; ne pas rouvrir ni réallouer. Le rôle historique sandbox_learning n'est pas une autorisation. Toute future réouverture exigerait décision indépendante documentée.
- **Host = UNASSIGNED**. Pour travail hors ligne ultérieur, environnement de développement isolé sur cursor-ai (rôle IDE) ou espace transitoire, candidat seulement. Pour pilote de collecte durable, évaluer db-layer (data layer) contre fantome (tests isolés) avec anti-conflit, lieu réel, IP, capacité et isolation. Pas de machine sélectionnée pour live ; admin-trading reste dépôt de vérité et services existants, hors collecte ; aucun accès /shared, /opt/trading, prod, port ou cron. La préférence db-layer pour persistance éventuelle est une hypothèse, pas une affectation.
- V8 policy 14 (candidate_host=student, permissions false) reste une fixture historique, pas une configuration à utiliser. Nouvelle policy versionnée uniquement dans futur lot d'implémentation après arbitrage ; `network_enabled=false` et deny-all par défaut.

## 9_SELECTED_SOLUTION / 10_SELECTED_SETUP (conditionnel)
```text
HL public REST / WS [DQ0 + autorisation par lot]
  -> allowlist exacte + budget IP + réseau désactivé par défaut
  -> tampon mémoire borné / suppression users, hash, champs non autorisés
  -> validation stricte + normalisation versionnée + horloge/source
  -> qualité/déduplication/observations et agrégats PRIVÉS (autorisation distincte)
  -> manifeste + rapport coûts proxy (aucune attribution de fill OWNIT)
  -> [contrat consommateur et droits de transfert] Trading Lab evidence only
```
Aucun client d'ordre ou SDK d'exécution, aucun /exchange, endpoint de compte, wallet, auth, clé, signer, service exposé, S3 requester-pays, redirection, fallback automatique, contournement géographique. Rejeter inconnues ; ne jamais écrire payload brut, logs de données non projetées ou métadonnées personnelles. Interdire copies dans Git, /shared, production, perf.db, Telemetry externe, exports interhôtes et backups non qualifiés. Seuls enregistrements synthétiques V8 dans docs.

## 8_VALIDATED_PLAN — plan proposé en lots, pas d'ouverture

| Lot candidat | Livrable | Entrée obligatoire | Critère de sortie |
|---|---|---|---|
| L0 / DQ0 | Décision écrite droits/territoire, périmètre autorisé ; preuve MPP, machine + capacité/IP et décision opérateur | H01 et revue sources | R01–R09 résolus pour le périmètre retenu ; budget, machine et règles qualité approuvés |
| L1 / OFFLINE | Schéma/policy vNext, parseur brut et projection, tests unitaires et intégration via transport factice sans socket | Autorisation explicite d'implémentation offline (nouveau lot à ouvrir seulement après décision) | 86 cas V8 reproduits sans altération + nouveaux cas sécurité, parsers, qualité et stockage simulé ; aucun réseau ni données réelles |
| L2 / DQ1 | Préflight machine réel read-only, puis test lecture minimal BTC/ETH/SOL en mémoire | L0 + L1, décision distincte réseau ; opérateur, host et budgets validés | 3 marchés résolus via meta, unités, timestamps, bornes, reject/stop, aucun write ; revue et permission séparée avant stockage |
| L3 / DQ2 | Pilote 24 h borné, local et privé | L2 + autorisation explicite écriture/rétention/lancement, seuils qualité approuvés | rapport couverture, trous/rejets/dup, latence, poids, stockage, purge, incidents ; stop automatique si gate, cap ou conditions changent |
| L4 / DQ3 | Au plus 7 j détaillés et 30 j agrégats, si licence et capacité le permettent | L3 revue PASS + autorisation distincte extension | rapport coût externes (spread/impact/funding) par marché/régime, provenance et qualité ; pas de calcul OWNIT faute de rapprochement |
| L5 / DQ4 | Revue X01–X18/G06/G07 et contrat consommateur | preuves indépendantes OWNIT, droits agrégats/transfert ; validation MPP | rapport comparatif borné, aucun remplissage simulé présenté comme réel |
| DQ5 | Playbook/backtest uniquement si gate contractuel entier | G01–G09 résolus au niveau requis + décision utilisateur | ouvrir GO suivant uniquement après gate ; aucun achat impliqué |

L0 est la préparation actuelle, pas un PASS. L1 ne signifie pas autorisation de commencer du code. Préflight réel L2 doit être autorisé et peut être réalisé avant l'autorisation réseau, jamais avant allocation. Aucune modification config existante. Lot futur multi-machine/IDE : prévoir patch canonique et transport uniquement si demandé, tests et rollback documentaire ; la V9 reste doc-only sur la branche parent.

## Critères de tests futurs (NON EXÉCUTÉS)
- Régression V8 : 86 assertions de référence (38 observations, 24 formes/budget, 24 HOLD) ; ne pas les comptabiliser comme tests d'un vrai client.
- Transport : zero socket quand gate false ; deny URL/méthode, payload inconnu, /exchange, user, DNS/redirect ou alias, API key, WS send non listé ; permissions réseau et stockage indépendantes. Revue défaillance au démarrage, changement de policy à chaud, erreurs, pause/backoff 429 avec Retry-After, coupe-circuit sans boucle de reconnexion.
- Parser/projection : fixtures brutes synthétiques multi-événements avec champs users/hash ou ajout futur supprimés avant toute trace ; si type/forme/coin/precision invalide, rejet sans log du payload ; decimal exact ; limites taille/profondeur/tampon ; dédup coin/tid/time, monotonicité et timezone UTC ; aucun mélange flux Hyperliquid/OWNIT, symboles default perp uniquement.
- Qualité : grille 2s et slots manquants explicites, book/bbo stale >2s, contexte réception >10s, offset >250 ms (candidats à approuver) ; test prix non positifs, carnet croisé/troué, bougie non close, snapshot futur, funding ms brut ; si source_ts absent, pas de latence source déduite. Pas de taux de complétude magique : seuils de sortie du pilote à faire approuver avant lancement, publier distribution et effectifs.
- Persistance : uniquement formats/champs/durées permis, écriture atomique temporaire rename et manifeste sha256, cap disque incluant fichiers temporaires/manifestes et logs, test corruption, panne, disque plein et purge/rétention, arrêt propre, ne pas exporter le brut. Pas de zéro implicite, ni imputation ou réécriture silencieuse.
- Exports : deny par défaut même agrégats, provenance venue, unité, effectifs, période UTC et quality flags ; contrat consommateur versionné, pas de fusion dans perf.db. Le manque de profondeur ne doit pas devenir un impact nul.
- Gate contractuel : données de marché jamais un substitut au pacte funded, Risk Disclosure, Québec/AMF, refund, payout, limites propres OWNIT ou preuves indépendantes.

## Budget candidat, relecture dimensionnelle
- Grille 2s : 3 * 86 400/2 = 129 600 slots/j. À 1024 octets synthétiques par slot, 132 710 400 octets/j (132,7104 MB décimaux), 928 972 800 octets/7j. Sur cap total 2 000 000 000 octets, le reliquat théorique 1 071 027 200 octets ne couvre pas nécessairement trades, bbo, contextes, manifestes, overhead, copies temporaires, compressions et logs ; le débit événementiel est inconnu. Aucun budget de stockage validé, cap strict, arrêt avant dépassement et purge qualifiée ; 5 GB libres candidat, pas mesurés.
- REST 120 poids/60 s glissante interne vs 1200 fournisseur par IP, une requête en vol ; funding 45 et candle 104 par réserve max V8 ; combinaison 104+20 =124 >120 donc différer (jamais burst) ; deux funding=90, +meta=110 possible seulement avec budget IP restant confirmé. Quota messages WS fournisseur porte sur les messages envoyés à HL, pas sur volume reçu ; limite de tampon local indépendante. Connexion unique, 12 abonnements maximum, 3 reconnexions nouvelles/min, heartbeat 30s, le tout candidat.
- Aucun call ni mesure ; préflight futur lecture seule après décision (hostname, capacité disque/ram, horloge UTC/NTP, charge et autres GO, budget IP/territoire confirmé), log expurgé ; pas de lecture des secrets, aucune installation, aucun timer, aucun port ni service commencé.

## Gates V9
| Gate | État |
|---|---|
| DQ0 droits/géographie | OPEN_PARTIAL_DOC / UNVERIFIED |
| H01 demande droits | AUTHORIZED_CONDITIONAL / BLOCKED_HUMAN_VERIFICATION / NOT_SUBMITTED |
| Rattachement fonctionnel | TRADING_LAB_SELECTED_PENDING_FORMAL_SCOPE |
| Rattachement structurel | HOLD (GO_PARENT, MPP non modifié) |
| Student | CLOSED_FINAL / EXCLUDED_CURRENT |
| Machine / capacity | UNASSIGNED / NOT_RUN |
| Réseau et stockage | DENY / DENY |
| DQ1–DQ3 | HOLD |
| DQ4–DQ5 | BLOCKED |
| G01–G09 | OPEN — NO GO achat / HOLD playbook |

## 17_RESUME_POINT
Rester sur audit. V10 : H01 : autorisation conditionnelle obtenue, vérification humaine à lever sans contournement et contrôler le motif/champs avant soumission ; réponse de fond OWNIT, D02 reportée, D03/D04 et Gxx. Obtenir décisions de scope/rattachement et critères capacité sans activer Student. Aucun lancement L1–L5 implicite. Le plan initial est figé.
