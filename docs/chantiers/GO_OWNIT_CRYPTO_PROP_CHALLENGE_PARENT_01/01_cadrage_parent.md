---
doc_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01_CADRAGE_PARENT
doc_type: cadrage_parent
repo: opt-trading
project: opt-trading
module:
go_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01
status: open
lifecycle_stage: opening
topic_keys:
  - opt-trading
  - ownit
  - prop_trading
  - solana
  - parent_continuity
surface: chantier
source_kind: canonical
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/00_INITIAL_PROJECT_DOC.md
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/NEXT.md
  - docs/index/inbox/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01.md
  - docs/governance/MATRICE_DOC_OPS_MASTER_MATRIX_01.md
GO_ID: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01
GO_STRUCTURAL_ROLE: GO_PARENT
PF_ID: null
MASTER_TARGET_ID: null
MASTER_PROJECT_PLAN_ID: null
PARENT_GO_ID: null
parent_scope: cadre et continuité de qualification d'une méthode de challenge OWNIT
MASTER_TARGET_CANDIDATE: méthode de challenge documentée, qualifiée en simulation, exploitable et vérifiable, avec décision de poursuite et retrait test conditionnel
NEXT_ATTACH_TARGET: "Qualifier le rattachement à MPP_PERF_ENGINE_TRADING_LAB / PF_PERF_ENGINE_TRADING_LAB ou à une surface dédiée ; ne pas créer de nouveau PF sans arbitrage."
"6_FINAL_TARGET": "Cadrage documenté et reprenable ; audit des règles contractuelles à ouvrir ensuite."
BUNDLE_TARGET: null
TRANSPORT_MODE: none
CLOSE_GATE_MASTER_TARGET: pending
NEXT_GO: GO_OWNIT_CRYPTO_RULES_AUDIT_01
reference_canonique_principale: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md
point_de_reprise: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
---

# GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01

Date d'ouverture : 2026-12-31 (Montréal) | Version : V1.0 | État : OUVERT — CADRAGE DOCUMENTAIRE

Rôle : chantier parent, référence durable et plan directeur. L'utilisateur a demandé explicitement son ouverture avec le plan élaboré. Cette validation porte sur le cadrage et la roadmap ; elle ne vaut pas validation des hypothèses, choix de compte ou autorisation de trading/achat.

> État opérationnel évolutif : `PARENT_STATE.md`. Relire ce fichier en premier à chaque reprise. Ce cadrage reste stable ; n'y modifier les axes ou invariants qu'après décision explicite et journalisée.

## 1_MASTER_TARGET
Établir une stratégie intraday, vérifiée en simulation, permettant de tenter l'évaluation OWNIT sans précipitation, puis de préserver un compte financé simulé et tester les paiements USDC.

## 2_INITIAL_PROJECT_DOC
Document initial conservé intact : [00_INITIAL_PROJECT_DOC.md](00_INITIAL_PROJECT_DOC.md), version historique 0 (proposition V0.1).
Le présent parent reprend intégralement les axes de ce document dans un cadrage V1.0 ouvert. Les paramètres techniques restent à éprouver ; les règles contractuelles restent à confirmer avant tout achat. La fiche historique est figée ; le présent cadrage ne change que sur décision explicite.

## 3_INITIAL_NEED
Préparer un plan pour OWNIT.XYZ sur Solana, adapté au trading de cryptoactifs et au workflow existant (TradingView, H4/H1, M15/M5, VWAP, liquidité, journal).

## 4_MASTER_PROJECT_PLAN
- A — Due diligence : conditions applicables, admissibilité Québec, sécurité wallet, preuve de paiements, frais, levier, marge et règles.
- B — Playbook et protocole de risque, deux setups seulement.
- C — Backtest puis forward test en démo aux mêmes conditions ; établir la performance nette et les drawdowns.
- D — Décision GO/NO GO sur un premier challenge 5K ou 10K ; un seul compte ; budget de frais plafonné et assumé perdu.
- E — Évaluation par paliers, sans échéance imposée.
- F — Compte financé simulé, conservation du capital, premier retrait de test admissible, contrôle on-chain.
- G — Revue de performance et de fiabilité de la firme avant toute montée en taille ; intégration monitor-only optionnelle dans Desk Pro.

## 5_GO_PLAN
GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01 (ouvert)
1. GO_OWNIT_CRYPTO_RULES_AUDIT_01
2. GO_OWNIT_CRYPTO_RISK_PLAYBOOK_01
3. GO_OWNIT_CRYPTO_BACKTEST_VALIDATION_01
4. GO_OWNIT_CRYPTO_EVALUATION_EXECUTION_01
5. GO_OWNIT_CRYPTO_FUNDED_PAYOUT_01
Support Git : `go/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01`, issu de `sot/mainline`. Lot documentaire uniquement ; intégration Desk Pro et modifications runtime non engagées.

## 6_FINAL_TARGET
Phase actuelle : valider les conditions, les paramètres de risque et le protocole de qualification, pas acheter un challenge.

## 7_CANONICAL_STATE
Capture d'écran fournie : application OWNIT, évaluation 1 cible +10 %, perte journalière 3 %, totale 8 %, pas de durée maximale ni minimum de jours annoncés, frais à partir de 49 USD, fonds simulés, jusqu'à 90 % de partage, premier payout conditionnant le remboursement. Les sources externes recoupent ces annonces mais la documentation officielle contractuelle n'a pas pu être ouverte.
NEXT_GO initial : GO_OWNIT_CRYPTO_RULES_AUDIT_01. Pour l’état courant, consulter le document CANONICAL_STATE.

## 8_VALIDATED_PLAN
Le plan directeur et l’ouverture du parent sont approuvés par la demande utilisateur du 31 décembre. La séquence ci-après est la référence de travail ; les seuils chiffrés restent indicatifs et devront être validés par les résultats.
1. Capturer contrats et détail du challenge (évaluation ET funded).
2. Fixer compte de simulation, risque et univers tradé.
3. Tester setups et règles sur historique ; 100 trades au minimum comme premier échantillon indicatif ; isoler un échantillon hors optimisation ; tester des régimes distincts.
4. Forward test 20 séances au moins, sans violation ; répéter en démo si nécessaire.
5. Passer uniquement si expectancy nette positive, profit factor indicatif >= 1,4, drawdown <= 3 %, aucune violation et résultats raisonnablement stables. Ces seuils ne garantissent rien.
6. Si GO explicite, achat unique après vérification des frais et conditions.

## 9_SELECTED_SOLUTION (proposée)
Intraday BTC-PERP principal ; ETH-PERP secondaire ; SOL-PERP optionnel une fois la liquidité et les coûts validés. Vérifier les symboles et le flux de prix exacts de l'application. Approche sans obligation quotidienne de trading.

### Playbook
Contexte H4/H1 : structure HH/HL ou LH/LL, niveaux journée/semaine antérieure, régime tendance/range, VWAP de session défini, niveaux de liquidité.
Exécution M15 pour confirmation, M5 pour déclenchement :
- Setup A — sweep d'un sommet/creux significatif, réintégration, changement de structure confirmé puis retest ; stop au-delà de l'invalidation ; objectif vers liquidité opposée.
- Setup B — reprise de tendance après cassure et retest d'un niveau ou VWAP, confirmation M15, stop derrière structure, cible vers prochain niveau.
Les signaux sont des hypothèses à tester ; aucun signal de marché actuel.
A+ : contexte clair, niveau objectif, confirmation, invalidation, R:R net >= 2, coûts et corrélation acceptables, aucune restriction. Sinon no trade.
Exclure les entrées tardives, ranges illisibles, volatilité extrême/annonce majeure, FOMO, revenge trade.
Session principale à tester : 08:30–11:30 Montréal, attendre stabilisation après les annonces et l'ouverture cash US si nécessaire. Trader seulement si un setup apparaît.

## 10_SELECTED_SETUP (proposé)
- 5K ou 10K, premier test en démo ; un seul challenge payant éventuel.
- Risque fixe nominal : 0,25 % du solde initial par trade, coûts inclus ; risque cumulé maximum 0,25 % (BTC/ETH/SOL fortement corrélés).
- Stop quotidien -0,50 % ou 2 pertes ; maximum 3 trades/jour. Stop hebdo -1,50 %. Suspension à -3 % de drawdown depuis sommet d'equity, ou -3 % du capital initial, le premier atteint. Ne pas reprendre avant audit en démo.
- Pas de martingale, de moyennage perdant, de rattrapage de perte, de pyramiding non testé. Ne pas garder de position au reset UTC pendant la première phase.
- Si progression 0 à +8 %, risque 0,25 % ; +8 à +10 %, risque 0,10–0,15 % ; compte funded : 0,10–0,25 % initialement après vérification des règles. Ces paliers restent à valider.
- Calcul notionnel = budget de risque / (distance stop en décimal + frais entrée/sortie + provision de glissement/funding). Vérifier marge et levier ; stop n'est pas garantie.
- Exemple 10K, risque 25 USD, stop 0,50 %, frais hypothétiques 0,06 % aller-retour, glissement hypothétique 0,04 % : notionnel maximum ≈ 4 166 USD. Risque théorique au stop ≈ 25 USD. Pas de recommandation d'ordre réel.

## 11_KEY_DECISIONS (à valider)
Priorité survie plutôt que vitesse ; commencer petit ; aucune augmentation de taille avant preuves et retrait vérifié ; pas de bot d'exécution initialement.

## 12_INVARIANTS (proposés)
Ne pas dépasser les limites personnelles même si la firme autorise davantage ; jamais de seed phrase partagée ; portefeuille dédié ; ne jamais utiliser d'argent nécessaire aux dépenses ; pas de réachat automatique après échec ; aucun objectif quotidien obligatoire.

## 13_ESTABLISHED
Annonces et sources secondaires :
| Taille USD | Frais USD | +10 % | -3 % nominal | -8 % | Seeker 50 % hypothétique |
|---:|---:|---:|---:|---:|---:|
| 5000 | 49 | 500 | 150 | 400 | 24,50 |
| 10000 | 95 | 1000 | 300 | 800 | 47,50 |
| 25000 | 239 | 2500 | 750 | 2000 | 119,50 |
| 50000 | 449 | 5000 | 1500 | 4000 | 224,50 |
| 100000 | 749 | 10000 | 3000 | 8000 | 374,50 |

Annonce du compte social OWNIT : reset 00:00 UTC et perte quotidienne incluant PnL fermé et latent, soit 19 h Montréal l'hiver et 20 h l'été. Il faut confirmer référence du calcul, frais, funding et conditions de franchissement.
Offre Seeker annoncée le 28 décembre 2026 : 50 % sur première évaluation ; éligibilité effective et prix finaux à confirmer.

## 14_HYPOTHESIS
- Drawdown statique de 8 % ; best-day rule 50 % sur somme des jours positifs ; périmètre évaluation/funded à confirmer. Exemple : meilleur jour +200 sur gains des jours positifs +500 = 40 % ; les jours perdants n'entrent pas dans ce dénominateur si la définition rapportée est exacte.
- Flux Hyperliquid, frais BTC/ETH 0,03 % par côté, levier BTC/ETH 5x et autres cryptos 2x selon Fundedlytics ; confirmer dans l'application.
- Attente mathématique (scénarios, pas prévisions) pour gain net +2R, perte nette -1R et risque 0,25 % initial constant :
  - 40 % win rate : +0,2R/trade ; +0,05 % ; 200 trades pour une progression moyenne de +10 %.
  - 50 % : +0,5R ; +0,125 % ; 80 trades.
  - 55 % : +0,65R ; +0,1625 % ; ~62 trades.
  - 60 % : +0,8R ; +0,20 % ; 50 trades.
  Ces projections ignorent les variations de risque, les seuils d'arrêt, les distributions de résultats et les conditions de marché. Ne donnent ni probabilité de réussite ni durée garantie.

## 15_REMAINING_GAP
- Accès aux conditions officielles : admissibilité Québec/Canada, entité contractante, statut légal applicable, droits en cas de litige.
- Formule daily loss et max loss, inclusion PnL latent et frais, référence equity/balance au reset, limites de consistance, règles funded après payout, minimum payout, KYC, politique de remboursement et interdictions.
- Symboles exacts, spread, funding, exécution, protections wallet, historique/financement des payouts. La présence sur Solana ne garantit pas la solvabilité ou les paiements.
- Taille envisagée par l'utilisateur, disponibilité horaire et performances mesurées.

## 16_TODO
1. Fournir captures du choix du compte et écrans Rules/Terms/FAQ/Fees/Payouts.
2. Confirmer capital envisagé et actifs BTC/ETH/SOL ou autres.
3. Établir journal : date UTC/Montréal, asset, setup, grade, prix, stop, TP, taille, risque, R net, frais/funding, MFE/MAE, equity, daily loss, drawdown, best day, capture, conformité.
4. Constituer backtest puis forward test ; calculer expectancy, profit factor, win rate, moyenne gain/perte, max drawdown, séries de pertes, concentration des gains ; simulation de Monte-Carlo ou bootstrap par séances si données suffisantes.
5. Ne payer qu'après audit des conditions et décision explicite de l'utilisateur.

## 17_RESUME_POINT
NEXT_GO : audit contractuel et validation du compte, avant déploiement ou achat.

## 18_TO_DOCUMENT
Blocs à maintenir : 1_MASTER_TARGET, 2_INITIAL_PROJECT_DOC, 4_MASTER_PROJECT_PLAN, 5_GO_PLAN et 12_INVARIANTS (cadrage stable) ; 7_CANONICAL_STATE, 8_VALIDATED_PLAN, 13_ESTABLISHED, 14_HYPOTHESIS, 15_REMAINING_GAP, 16_TODO et 17_RESUME_POINT (état évolutif). Conserver règles contractuelles datées, résultats de tests et journal à part.

## 19_TO_REMEMBER
Références de reprise à extraire : ID parent, noms des deux documents de référence, NEXT_GO, séparation des faits et hypothèses. Source de vérité après import : dossier du parent dans Git ; aucun stockage d'informations personnelles dans le repo.

## Sources consultées (31 décembre 2026)
- https://ownit.xyz — accès direct non obtenu.
- https://docs.ownit.xyz — accès direct non obtenu.
- https://teapawt.org/ownit_xyz — publications OWNIT et Solana Mobile sur remise Seeker.
- https://nitter.cf/ownit_xyz/status/2128098102569570392 — annonce règles et reset.
- https://nitter.cf/ownit_xyz?cursor=DAAHCgABHZiGBUP__-sLAAIAAAATMjEzMTM3MjU0MzMwNTE4ODQ1MAgAAwAAAAIAAA — inclusion PnL latent (publication reproduite par miroir ; vérifier dans contrat).
- https://airdropalert.com/airdrops/ownit-prop-trading-firm/ — tarifs, règles et best-day, source secondaire.
- https://airdrops.io/ownit/ — définition rapportée de drawdown et best-day ; divergence sur PnL latent, retenir prudence.
- https://fundedlytics.com/firms/ownit/rules — frais, instruments, conditions rapportées et tarifs, source secondaire.
- https://lautorite.qc.ca/grand-public/investissements/les-cryptos — recommandations générales de vérification au Québec ; ne démontre pas à elle seule le statut d'OWNIT.

## 20_GATES — critères de clôture et transition
| GO | Livrable et critère de passage | Dépendance |
|---|---|---|
| GO_OWNIT_CRYPTO_RULES_AUDIT_01 | Matrice datée des règles évaluation/funded, tarif réel Seeker, admissibilité, entité, preuve et limites des paiements, risque wallet/contrat, liens et copies des sources. Chaque point critique confirmé ou explicitement NON VÉRIFIÉ. Décision GO/NO GO sur poursuite. | Aucun |
| GO_OWNIT_CRYPTO_RISK_PLAYBOOK_01 | Deux setups définis sans ambiguïté, grille A/A+, calcul de position net de coûts, limites par jour/semaine/total, règles de sessions et de corrélation, journal. Paramètres validés pour la simulation. | Audit et règles suffisamment établies |
| GO_OWNIT_CRYPTO_BACKTEST_VALIDATION_01 | Historique horodaté, échantillon initial ≥100 trades, test hors échantillon, forward test ≥20 séances, coûts réalistes, expectancy/PF/drawdown/violations ; seuils indicatifs du plan, critères de rejet et revue de robustesse. Rapport GO/NO GO. | Playbook stable |
| GO_OWNIT_CRYPTO_EVALUATION_EXECUTION_01 | Choix de compte et coût réel confirmés par l'utilisateur, autorisation explicite avant achat, journal d'évaluation conforme, progression et décision d'arrêt. Validation réelle du challenge par la firme si réussie, sinon bilan et pause. | Validation simulation + décision explicite |
| GO_OWNIT_CRYPTO_FUNDED_PAYOUT_01 | Vérifier les règles funded avant activité, préservation du compte, premier retrait admissible vérifié (transaction/solde, données sensibles masquées), revue des coûts et fiabilité avant toute montée en taille. Aucun paiement garanti. | Challenge réussi |

### Gouvernance de continuité
- Un seul GO actif à la fois. Geler les GO suivants jusqu'au contrôle de passage ; ne jamais transformer HYPOTHESIS en ESTABLISHED sans preuve.
- À l'ouverture d'une session : lire d'abord CANONICAL_STATE, puis ce cadrage, puis le document initial référencé, positionner 5_GO_PLAN et 6_FINAL_TARGET.
- À la clôture : consigner travail exécuté, preuves et sources datées, tests, décisions, limites, blocages, TODO et NEXT_GO ; mettre à jour uniquement le document d'état et, si nécessaire, les livrables du GO. Ne pas dupliquer ni écraser le document initial.
- Aucun achat, transfert, signature wallet, ordre, automatisation d'exécution ou modification d'opt-trading sans autorisation explicite. Le suivi monitor-only peut être ouvert séparément après validation.
- Si transport IDE externe / autre machine ultérieur, appliquer la matrice et choisir TRANSPORT_MODE avant livraison. La présente importation est directe GitHub, doc-only, TRANSPORT_MODE=none ; pas de patch ni zip nécessaires.
- Si modification du plan : produire une décision datée, justification, impact sur les GO et nouvelle version du parent ; préserver la fiche initiale originale.

### Définition de fin du parent
Le parent est clôturé seulement après un bilan explicite : audit, qualification de la méthode, décision sur challenge, puis, si les conditions et la réussite le permettent, validation d'un premier retrait ; ou arrêt/abandon motivé NO GO sans achat/avec arrêt, sans prétendre que le MASTER_TARGET est livré. Un parent non rattaché ne peut pas être fermé comme livré. Une absence de résultat positif ne justifie pas de poursuivre au-delà des limites.

## Rattachement et support Git (import)
- Rôle structurel : GO_PARENT non encore rattaché ; aucun PF/MPP nouveau déclaré.
- Rattachement candidat principal : qualification via `PF_PERF_ENGINE_TRADING_LAB` / `MPP_PERF_ENGINE_TRADING_LAB` à confirmer repo-first. Desk Pro est une surface secondaire éventuelle, pas un rattachement approuvé.
- Fermeture comme livré interdite sans rattachement prouvé et CLOSE_GATE_MASTER_TARGET validé.
- Branche dédiée justifiée par chantier multi-session et séparation des travaux futurs ; aucune mutation de `sot/mainline` ni PR implicite.
- Indexation : parent local + inbox atomique ; agrégation globale différée (voir INDEX_PATCH/GAP_INDEXATION).
