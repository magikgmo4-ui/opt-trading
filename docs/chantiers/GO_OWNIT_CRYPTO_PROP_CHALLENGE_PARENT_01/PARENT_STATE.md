---
doc_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01_PARENT_STATE
doc_type: parent_state
repo: opt-trading
project: opt-trading
module:
go_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01
status: open
lifecycle_stage: continuity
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
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/00_INITIAL_PROJECT_DOC.md
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/NEXT.md
  - docs/index/inbox/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01.md
reference_canonique_principale: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md
point_de_reprise: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/NEXT.md
---

# GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01 — CANONICAL STATE

Date : 2026-12-31 (Montréal) | Révision : 2 | Statut parent : OUVERT
État : CADRAGE IMPORTÉ SUR GITHUB — audit à ouvrir, pas d'achat, pas d'ordre.

## 7_CANONICAL_STATE
- Parent : GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01
- Cadrage V1.0 : `01_cadrage_parent.md`
- Document initial (source figée) : [00_INITIAL_PROJECT_DOC.md](00_INITIAL_PROJECT_DOC.md), snapshot historique V0.1.
- Mode : documentation et monitor-only ; support Git dédié `go/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01` ; aucune opération financière, wallet, PR, merge ou code runtime engagé.
- GO courant : aucun GO enfant exécuté.
- NEXT_GO : GO_OWNIT_CRYPTO_RULES_AUDIT_01
- Décision d’ouverture : utilisateur a demandé de créer le parent avec le plan de la session pour assurer la continuité.
- La documentation contractuelle OWNIT n'a pas été consultable directement dans la session d'analyse ; les règles supplémentaires restent à confirmer.
- Les paramètres de trading proposés sont à valider sur données, pas des résultats.

## 1_MASTER_TARGET
Préparer, tester et qualifier une méthode de challenge OWNIT puis éventuellement préserver un compte financé simulé jusqu'au premier retrait USDC vérifié, sans compromettre la discipline et les limites de risque.

## 2_INITIAL_PROJECT_DOC
La fiche initiale et le cadrage parent doivent être relus lors de chaque reprise. L'original reste inchangé, le cadrage parent est la version de référence des axes approuvés.

## 4_MASTER_PROJECT_PLAN
A. Audit contractuel, sécurité et fiabilité. B. Playbook/risk. C. Backtest/forward. D. Décision GO/NO GO sur achat. E. Challenge progressif. F. Funded et retrait. G. Revue/scaling et éventuel suivi Desk Pro.

## 5_GO_PLAN
| GO | Statut | Dépendance |
|---|---|---|
| GO_OWNIT_CRYPTO_RULES_AUDIT_01 | NEXT_GO — prêt à ouvrir | aucune |
| GO_OWNIT_CRYPTO_RISK_PLAYBOOK_01 | EN ATTENTE | audit |
| GO_OWNIT_CRYPTO_BACKTEST_VALIDATION_01 | EN ATTENTE | playbook |
| GO_OWNIT_CRYPTO_EVALUATION_EXECUTION_01 | BLOQUÉ PAR GATE | tests et autorisation |
| GO_OWNIT_CRYPTO_FUNDED_PAYOUT_01 | BLOQUÉ PAR GATE | challenge réussi |

## 6_FINAL_TARGET
Prochaine phase uniquement : établir la matrice des règles de l'évaluation et du compte funded, la sécurité/fiabilité et l'admissibilité au Québec, ainsi que les éléments nécessaires à une décision de poursuite.

## 8_VALIDATED_PLAN
Cadrage et ordre des phases validés au niveau du projet par la demande d'ouverture ; le passage aux phases suivantes est conditionnel. Compte, risque, univers, seuils de performance et achat ne sont pas encore validés.

## 9_SELECTED_SOLUTION
Stratégie intraday H4/H1 → M15/M5, 2 setups à qualifier : sweep et retournement ; VWAP reclaim/cassure-retest et continuation. BTC principal envisagé, ETH/SOL secondaires ; disponibilité et coût à valider.

## 10_SELECTED_SETUP
Base de simulation proposée : compte 5K ou 10K ; risque 0,25 % tout compris par trade et cumulé ; stop jour -0,5 % ou 2 pertes, max 3 trades ; stop semaine -1,5 % ; suspension -3 % (sommet equity ou capital initial, premier seuil atteint) ; ratio net cible ≥2R ; réduire risque à proximité de l'objectif. Ce ne sont pas des paramètres autorisés pour achat/trading réel.

## 11_KEY_DECISIONS
- Ouverture du parent documentaire et maintien d'un état évolutif.
- Priorité à l'audit et à la simulation ; aucune action financière sans décision explicite.
- Les phases futures ne sont pas engagées ; pas de montée de taille ni intégration d'exécution.
- Fiche initiale conservée intacte.

## 12_INVARIANTS
Pas de martingale, pas de rattrapage de pertes, pas de réachat automatique, aucune obligation quotidienne de trader ; ne jamais partager la seed phrase ; portefeuille dédié si nécessaire ; vérification du contrat et des preuves ; discipline des gates.

## 13_ESTABLISHED
- Capture utilisateur : compte simulé, cible annoncée +10 %, max daily loss 3 %, max loss 8 %, absence de délai/minimum de jours annoncée, frais dès 49 USD, partage jusqu'à 90 %, remboursement annoncé au premier retrait admissible.
- Annonces secondaires recensées dans le document initial (tarifs, promotion Seeker et reset UTC). Leur existence est établie, pas leur applicabilité contractuelle actuelle.
- Parent ouvert le 31 décembre 2026. Aucune donnée de trading personnelle mesurée dans le projet à cette date.

## 14_HYPOTHESIS
- Drawdown global statique, best-day 50 %, PnL latent inclus, reset UTC et modalités précises à confirmer ; autres règles et tarifs à vérifier.
- Promotion Seeker et éligibilité effective ; disponibilité des marchés, flux Hyperliquid, commissions, levier, KYC et délais de paiement.
- Compte 5K/10K et paramètres de risque du playbook à éprouver ; aucune estimation de probabilité de réussite validée.

## 15_REMAINING_GAP
- Contrat officiel actuel et détail des règles évaluation/funded (sources primaires).
- Admissibilité Québec/Canada, identité/entité et statut réglementaire applicable, conditions de litige.
- Tarifs réels utilisateur, preuves des retraits, sécurité, frais, financement, marges et conditions d'exécution.
- Choix utilisateur du compte, sessions disponibles et données de performance.
- Journal, backtest et forward test à construire lors des GO dédiés.

## 16_TODO — ouverture du NEXT_GO
1. Obtenir les écrans de l'app Rules / Terms / FAQ / Fees / Payouts et choix des comptes ; dater les preuves.
2. Rechercher et contrôler les clauses officielles ; catégoriser chaque règle CONFIRMED / SECONDARY / UNKNOWN / CONFLICT.
3. Établir une matrice évaluation vs funded (objectif, drawdowns, calcul, reset, PnL, frais, best-day et conséquences, interdictions, paiement, remboursement).
4. Vérifier admissibilité du Québec, entité et rôle du portefeuille ; rechercher les preuves de paiement sans partager de données sensibles.
5. Vérifier marchés, prix et frais réels, y compris promotion Seeker ; produire le rapport audit et GO/NO GO.
6. Mettre à jour ce CANONICAL_STATE avec preuves et prochaines actions. Ne pas ouvrir le playbook si un blocage critique interdit la poursuite.

## 17_RESUME_POINT
NEXT_GO = GO_OWNIT_CRYPTO_RULES_AUDIT_01

Commande de reprise à utiliser dans n'importe quelle nouvelle conversation :
"Reprendre GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01. Retrouve et lis `docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md` sur GitHub dans `go/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01`, puis `01_cadrage_parent.md` et `00_INITIAL_PROJECT_DOC.md`. Repars de 7_CANONICAL_STATE, puis 1/2/4 et 5/6. Exécute uniquement le NEXT_GO ; distingue ESTABLISHED, HYPOTHESIS et TODO. À la clôture, mets à jour l'état canonique et le point de reprise. Ne modifie pas le plan initial sans décision explicite."

## 18_TO_DOCUMENT
Mettre à jour après chaque session : 7_CANONICAL_STATE, 5_GO_PLAN, 6_FINAL_TARGET, 11_KEY_DECISIONS, 13_ESTABLISHED, 14_HYPOTHESIS, 15_REMAINING_GAP, 16_TODO et 17_RESUME_POINT. Conserver les preuves et rapports du GO par fichier indépendant.

## 19_TO_REMEMBER
Bloc de continuité : ID parent + chemins Git + NEXT_GO + invariants. Git est la source de vérité après import.

## JOURNAL_SESSION
| Date | Action | Résultat | Suite |
|---|---|---|---|
| 2026-12-31 | Analyse initiale et plan V0.1 sauvegardés | Règles annoncées et scénarios, conditions officielles non ouvertes | Audit |
| 2026-12-31 | Ouverture du parent à la demande de l'utilisateur | Cadrage V1.0, état initial, GO dépendants, reprise intersession | GO_OWNIT_CRYPTO_RULES_AUDIT_01 |

| 2026-12-31 | Import direct GitHub demandé | Lot documentaire sur branche dédiée ; indexation locale/inbox ; aucun PR/merge | GO_OWNIT_CRYPTO_RULES_AUDIT_01 |

## Rattachement et reprise Git
- GO_STRUCTURAL_ROLE: GO_PARENT ; NEXT_ATTACH_TARGET : qualifier la surface et le MPP existant ou proposer une surface dédiée, sans rattachement inventé.
- Repo : `magikgmo4-ui/opt-trading`, branche `go/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01`. Base d'ouverture : `4b974100b0703cec743023dfa665ae50ddd9813d`.
- Index global inchangé ; entrée atomique `docs/index/inbox/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01.md` à agréger ultérieurement.
- Commande de reprise : lire PARENT_STATE, 01_cadrage_parent, 00_INITIAL_PROJECT_DOC puis NEXT.md ; exécuter uniquement NEXT_GO et mettre à jour l'état canonique en fin de session.
