---
doc_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01_INITIAL_PROJECT_DOC
doc_type: initial_project_doc
repo: opt-trading
project: opt-trading
module:
go_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01
status: reference
lifecycle_stage: cadrage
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
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
reference_canonique_principale: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md
point_de_reprise: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
---

> Snapshot historique V0.1 de la session de cadrage du 31 décembre 2026. Corps original conservé ; les mentions « proposé » et « aucune branche » décrivent l'état historique, non l'état courant. Le parent V1.0 et PARENT_STATE portent l'ouverture et la reprise. Le frontmatter et ce préambule documentent uniquement l'import Git.

# OWNIT — INITIAL PROJECT DOC 01
Date : 2026-12-31 | État : V0.1 — PROPOSITION À VALIDER, aucun achat ni ordre
Identifiant proposé : GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01

## 1_MASTER_TARGET
Établir une stratégie intraday, vérifiée en simulation, permettant de tenter l'évaluation OWNIT sans précipitation, puis de préserver un compte financé simulé et tester les paiements USDC.

## 2_INITIAL_PROJECT_DOC
Ce document est la fiche de démarrage proposée. Il deviendra la référence figée après validation explicite du plan. Les règles de la firme doivent être confirmées à partir des conditions applicables au compte avant tout achat.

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
GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01 (proposé)
1. GO_OWNIT_CRYPTO_RULES_AUDIT_01
2. GO_OWNIT_CRYPTO_RISK_PLAYBOOK_01
3. GO_OWNIT_CRYPTO_BACKTEST_VALIDATION_01
4. GO_OWNIT_CRYPTO_EVALUATION_EXECUTION_01
5. GO_OWNIT_CRYPTO_FUNDED_PAYOUT_01
Aucune branche ni modification de dépôt effectuée.

## 6_FINAL_TARGET
Phase actuelle : valider les conditions, les paramètres de risque et le protocole de qualification, pas acheter un challenge.

## 7_CANONICAL_STATE
Capture d'écran fournie : application OWNIT, évaluation 1 cible +10 %, perte journalière 3 %, totale 8 %, pas de durée maximale ni minimum de jours annoncés, frais à partir de 49 USD, fonds simulés, jusqu'à 90 % de partage, premier payout conditionnant le remboursement. Les sources externes recoupent ces annonces mais la documentation officielle contractuelle n'a pas pu être ouverte.
NEXT_GO proposé : GO_OWNIT_CRYPTO_RULES_AUDIT_01.

## 8_VALIDATED_PLAN
À ce stade aucun plan n'a été validé par l'utilisateur. Séquence proposée :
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
Extraire 1, 2, 4, 7, 8, 10, 12, 13, 14, 15, 16 après validation ; conserver règles contractuelles datées et journal à part.

## 19_TO_REMEMBER
Proposition uniquement : aucun Memory Brick à enregistrer avant validation explicite.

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
