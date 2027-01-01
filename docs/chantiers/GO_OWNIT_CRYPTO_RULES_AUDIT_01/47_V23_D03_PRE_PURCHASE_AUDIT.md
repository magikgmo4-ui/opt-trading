# V23 — D03 audit préachat : preuves d'affichage 5K/10K et règles

Date de réception : 2026-12-31 (Montréal). Base : `a298022b56a60324bfabdb8d81a4eefbcb5c3e54`. Suite de la recommandation D03, quatre captures fournies par l'opérateur. Horloge 9 h 50 affichée, date de production/version d'app non visibles ; ne pas inférer date de capture à partir de l'heure. Périmètre documentaire. Aucune navigation checkout, action Continue, achat, acceptation, paiement, connexion wallet, signature, transaction, relance, ou contrôle Gmail par l'assistant. Aucun original, lien privé ou ID Library publié dans Git. La nouvelle preuve substantielle est l'affichage 5K 24,50 $ / 49 $ avec première remise 50 % ; 10K et résumé des règles corroborent S16, pas un nouveau contrat.

## 7_CANONICAL_STATE
V23 D03 audit préachat partiel sur quatre captures opérateur S70/E07–E10 (quatre fichiers, trois vues informatives distinctes : sélection 5K, sélection 10K, règles répétées). Nouveau prix affiché 5K 24,50 $ contre 49 $ ; 10K 47,50 $ contre 95 $ reconfirmé ; remise 50 % première évaluation, fee unique décrite remboursable, règles évaluation 10/3/8 %, délai de réussite illimité, best day 50 %, refund 100 % conditionné au premier payout. Aucun checkout final, devise/taxes/frais/expiration, texte funded/Risk Disclosure, clause refund/rétractation ou activation/inactivité obtenus ; D03 PARTIAL_APP_EVIDENCE_NO_CHECKOUT, G01/G03/G04/G08 réévalués et maintenus OPEN ; G09 P0 maintenu sur V22 D04 preuves spécifiques partielles (programme/ProgramData/autorité/rotation, build non vérifié, registre primaire, aucun audit/garde/solvabilité suffisants). 18 gates non levés (4 Gxx V23, G09 V22, autres Gxx V21, DQ0-Rxx V17), DQ0 HOLD. Décisions V20 SCOPE_AND_STEWARDSHIP_PAPER_APPROVED et B_DESIGN_ONLY_APPROVED intactes : Trading Lab evidence-only consommateur principal fonctionnel, Data Center steward descriptif, market_cost_evidence.v0 candidat ; adoption/attache/autorité opérationnelle non approuvées. Parent autonome GO_PARENT, child unique hérite branche, attache HOLD ; Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN ; divergence index global à batch distinct. D01/H01_EMAIL ACK_VERIFIED dernier contrôle enregistré CHECK_POST_V20_SUPPORT_01, boîte non recontrôlée V23, aucune relance ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET/NOT_SUBMITTED ; D02 NON COMPLET/REPORTÉ. NO GO achat, HOLD playbook ; aucun réseau marché, stockage réel, export, runtime ni déploiement.

## 13_ESTABLISHED — S70 pièces fournies
| Réf. | Fichier original fourni | Écran | Observation | Limite |
|---|---|---|---|---|
| E07 | 4980.png | Choose evaluation size | EVAL / ONE STEP, 5 000 $, prix de référence 49 $, prix affiché 24,50 $, remise première évaluation 50 %, fee unique indiquée remboursable ; règles identiques toutes tailles. | Sélection, pas checkout ; devise non explicitée, pas taxes/frais, expiration ni preuve d'achat. |
| E08 | 4981.png | Evaluation rules | 10 % profit target, 3 % max daily loss, 8 % max loss (equity sous le départ), durée illimitée pour passer, best day 50 %, refund 100 % au premier payout. | Résumé évaluation, aucun texte funded/Risk Disclosure, aucune clause de rétractation ou reset détaillée. |
| E09 | 4982.png | Choose evaluation size | EVAL / ONE STEP, 10 000 $, prix de référence 95 $, prix affiché 47,50 $, remise première évaluation 50 %, fee unique indiquée remboursable ; règles identiques toutes tailles. | Confirme l'affichage déjà vu E01 ; pas prix final, devise/frais/taxes/expiration non visibles. |
| E10 | 4983.png | Evaluation rules | Même résumé visible qu'E08 : 10/3/8, unlimited, best day 50 %, refund 100 % au premier payout. | Corroboration visuelle, pas quatrième jeu de règles distinct, pas d'égalité binaire présumée. |

Quatre fichiers, trois vues informatives distinctes. E08/E10 même texte visible ; aucune égalité binaire / métadonnée de capture inférée. Les écrans de sélection portent Continue, pas un récapitulatif total de paiement. Symbole $ affiché ; USD hypothèse cohérente avec Terms S17 anciens, non attesté par ces images ; pas d'estimation de taux de conversion ni taxes. Pas de preuve d'achat, de réservation du prix, d'éligibilité personnelle, de tarif ultérieur, ou choix de compte. Les valeurs promotionnelles sont exactement 50 % des références affichées.

### Comparatif arithmétique (unités $ affichées, modèle synthétique S16 uniquement)
| Mesure | 5K | 10K |
|---|---:|---:|
| Solde initial affiché | 5000 | 10000 |
| Fee de référence | 49 | 95 |
| Fee affichée remisée | 24,50 | 47,50 |
| Objectif 10 % | 500 | 1000 |
| Balance cible (S16 E03) | 5500 | 11000 |
| Perte quotidienne au départ, 3 % | 150 | 300 |
| Floor daily au départ (S16 E04) | 4850 | 9700 |
| Perte maximale 8 % | 400 | 800 |
| Floor global (S16 E05) | 4600 | 9200 |
| Best day | 50 % | 50 % |

S70 est un résumé UI et ne réétablit pas à lui seul les formules détaillées E03–E06 (balance à minuit UTC, equity, somme des PnL journaliers positifs). Elles restent historiques, inchangées. Le floor daily dépend de la balance de reset réelle ; au départ seulement les montants ci-dessus. Durée pour passer illimitée ≠ inactivité/activation/résiliation illimitées. Pas de stratégie, budget de risque, sizing réel, choix compte, droit à payout ou remboursement autorisés. Le remboursement annoncé au premier payout ne doit pas être soustrait de la dépense avant preuve contractuelle.

## 15_REMAINING_GAP — Critères inchangés
| Gate | Priorité | Qualification V23 | Preuve restante | Statut |
|---|---|---|---|---|
| G01 | P0 | Aucun pacte funded ni Risk Disclosure visible ; résumé des règles évaluation uniquement. | Obtenir textes datés applicables préconfirmation ; aucun achat pour révéler contrat. | OPEN |
| G03 | P0 | Fee unique décrite remboursable, refund 100 % au premier payout réaffirmé sur E08/E10 ; aucune clause ne précise si la base est la fee remisée, droits de rétractation, exclusions, procédure ou premier payout admissible. Contradictions S17–S22 historiques non résolues. | Obtenir clauses datées reconciliant refund, remise, éligibilité, ordre/fill et rétractation ; ne pas compter refund dans le budget. | OPEN |
| G04 | P0 | Évaluation sans date limite pour passer, max loss 8 % reconfirmées ; ne traitent ni activation initiale 30j, ni inactivité 90j, suspension/résiliation/réactivation, modifications ou 8–10 % historique. | Obtenir règles datées et distinguer délai de réussite, activation et inactivité ; pas de durée illimitée contractuelle déduite. | OPEN |
| G08 | P1 | Nouveau prix 5K affiché 24,50 $ contre 49 $, 10K affiché 47,50 $ contre 95 $ reconfirmé, remise 50 % première évaluation sur les deux ; capture avant Continue seulement. Devise, taxes, conversion/frais, conditions promotionnelles/expiration, total effectivement payable inconnus. | Attendre récapitulatif expurgé préconfirmation et liens vers clauses datées, uniquement si accessible sans compte/login, wallet, acceptation, signature ou paiement. | OPEN |

4/4 Gxx ciblés examinés, 0 levé ; G02/G05/G06/G07 et G09 non réexaminés (G09 état V22, D04 partiel). Neuf DQ0-Rxx non réexaminés. 18/18 statuts et critères V17 conservés. V20 gouvernance intacte. D03 PARTIAL_APP_EVIDENCE_NO_CHECKOUT. Aucune conclusion d'admissibilité ni lecture juridiquement opposable. Les Terms S17/S18/S19/S20/S22/S28 historiques, non reconsultés V23. D01/H01 non recontrôlés. D02 reportée. D04 V22 inchangée.

## 16_TODO
1. D03 : si accessible en navigation non engageante, transmettre le récapitulatif préconfirmation masqué (produit/taille, prix total, devise, taxes, frais paiement/conversion, éligibilité/expiration remise et liens/versions Terms, Risk Disclosure et accord funded). Arrêt impératif si compte/login, wallet, acceptation contractuelle, signature, paiement ou effet incertain ; aucun achat pour révéler une pièce. Pas de données personnelles.
2. D01/H01 : attendre réponse substantielle, ou nouvelle preuve primaire autorisée ; qualifier date/version/entité/portée et gates affectés. D02 demeure NON COMPLET/REPORTÉ ; toute soumission nécessite mandat explicite distinct. D04 : attendre audit/version/build vérifié, contrôle/garde de la clé, réserves et engagements, garde/flux/garantie éventuelle.
3. ACK seul, délai écoulé, répétition sans preuve/autorisation ne déclenchent pas V24. Refus/incompatibilité : STOP_SOURCE, arbitrage explicite, aucun substitut automatique.
4. V20 et 18 gates inchangés ; aucun achat, transaction, wallet, relance, playbook, backtest, accès marché, export, stockage réel, runtime, déploiement, merge, PR, nouveau GO, allocation, MPP/registry ni promotion globale. Aucun choix définitif de compte ni validation de budget.

NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V23 D03 preuves UI partielles enregistrées, attendre checkout préconfirmation expurgé et conditions, D04 partiel, D02 reportée ; aucun V24 automatique.

## 18_TO_DOCUMENT
[État JSON](48_V23_D03_EVIDENCE_STATE.json), [S16 et S70](05_APP_EVALUATION_EVIDENCE.md), [sources](03_SOURCE_REGISTER.md), [PARENT_STATE](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md) et NEXT parent/child. Comparaisons documentaires et arithmétiques uniquement ; aucun test runtime/CI.
