---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_RULES_ARITHMETIC_TESTS
doc_type: audit_arithmetic_validation
repo: opt-trading
project: opt-trading
module:
go_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01
status: open
lifecycle_stage: continuity
topic_keys:
  - opt-trading
  - ownit
  - prop_trading
  - solana
  - rules_audit
surface: chantier
source_kind: canonical
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/00_INITIAL_PROJECT_DOC.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/01_RULES_AUDIT_REPORT.md
---

# V5 — validation arithmétique hors ligne des règles publiques

Date : 2026-12-31 (Montréal). Phase A, GO_OWNIT_CRYPTO_RULES_AUDIT_01 uniquement. Statut : **33/33 scénarios arithmétiques convergents après correction de précision, 6 ambiguïtés non résolues**. Calculs synthétiques exécutés en mémoire, sans service externe d'exécution, sans données de marché réelles, sans achat, ordre, wallet, signature, code runtime ni changement de plan. Ces résultats valident des conséquences du modèle public, pas le comportement du moteur OWNIT ni la stratégie. Aucun GO suivant ouvert.

## 13_ESTABLISHED — spécification publique recoupée

Sources déjà enregistrées S18 [Rulebook](https://docs.ownit.xyz/resources/rulebook), S20 [Payouts](https://docs.ownit.xyz/platform/payouts), S22 [Fees](https://docs.ownit.xyz/resources/fees), reconsultées le 31/12/2026. Les deux phases : 3 % de perte journalière selon balance de départ UTC et equity ; plancher total statique 8 % de la balance initiale ; égalité avec l'un des planchers = breach. Cible 10 % sur balance en évaluation, pas de cible funded. Consistance 50 % sur journées de gains clôturés ; zéro ou absence de jours positifs ne suffit pas à valider une demande. Funded conditionnel (revue possible). Payout 90 % du profit simulé admissible ; minimum net 20, plafond journalier beta 10 000, paiement intégral plafonné, reset de balance/equity et de la fenêtre Best Day, surplus perdu. Les tests de gate ne sont pas un droit au paiement ni une attestation d'éligibilité.

## Modèle de référence (hypothèses de calcul explicites)

Toutes les valeurs d'entrée en USD, soldes exprimés en centimes entiers pour les comparaisons ; floors calculés sans arrondi de la plateforme, en comparant après multiplication par 100. Le taux public est un pourcentage, non un montant fixe.

- B0 = balance initiale ; Bd = balance au reset 00 UTC ; B = balance courante coûts déjà comptabilisés ; U = PnL latent évalué au mark ; E = B + U.
- J = 0,97 Bd ; G = 0,92 B0 ; F = max(J,G) ; marge = E−F. Breach si E <= F ou breach antérieur définitif. Une évolution du PnL latent au reset ne change pas Bd.
- Best day : P = somme des journées strictement positives clôturées, M = maximum de ces journées (0 si aucune). Ratio valide si P>0 et 2M<=P. Jours négatifs exclus du dénominateur. Calcul strict avant arrondi d'affichage (T17).
- Claim éligibilité arithmétique : non breach ET B >= 1,10 B0 ET Best day valide ET zéro position ET zéro ordre en attente. Le latent ne compte pas dans B. Les conditions discrétionnaires et contractuelles ne sont pas modélisées.
- Payout : profit simulé net réalisé admissible fourni en entrée ; récompense disponible A = 0,9 × max(0,profit). Gate numérique = A >= 20 (avant arrondi) ET best day valide ET compte non breach et flat ET zéro ordre en attente ET demande intégrale. Pour les cas beta testés, aucun payout précédent ce jour ; montant théorique min(A,10000), surplus max(A−10000,0), reset. Ne pas supposer le traitement du plafond cumulé après un payout ou le fuseau sans preuve.
- Frais crypto : notional par fill × taux maker 0,0001 ou taker 0,0003 ; somme des frais d'entrée/sortie. Prix hypotétiques, pas de remplissage simulé. Calcul exact en micro-USD pour les cas testés ; précision et arrondi de production non confirmés.
- Tests ne renseignent pas la taille de compte à choisir ni le risque indépendant proposé dans le parent. R01–R32 restent soumis aux preuves et limites de la matrice V3.

Exemple de comparaison mécanique (pas de choix de compte) :

| Solde initial | Cible balance | Floor quotidien initial | Floor total | Marge initiale effective |
|---:|---:|---:|---:|---:|
| 5 000 | 5 500 | 4 850 | 4 600 | 150 |
| 10 000 | 11 000 | 9 700 | 9 200 | 300 |

L'exemple didactique du Rulebook illustrant deux journées perdantes exactement à 3 % ne doit PAS être interprété comme un parcours autorisé : le même Rulebook établit que l'égalité au plancher termine le compte. Les états artificiels ci-dessous sont des fixtures isolées, non une succession de positions ni des trajectoires nécessairement réalisables.

## Résultats des tests exécutés (33 cas)

Gate = condition arithmétique dans le modèle ; OUI ne signifie pas autorisation, claim ou paiement garanti. Les coûts sont affichés en USD exacts ; J = daily floor, G = max floor. Les attentes ont été posées avant comparaison. Pour T30–T33, passage à micro-USD exact après détection d'un problème de convention d'arrondi/flottant sur T33 : premier passage 32/33, puis 33/33. A06 conserve l'incertitude d'implémentation de la plateforme plutôt que de forcer une convention.

| ID | Domaine | Scénario synthétique | Attendu et obtenu | Résultat |
|---|---|---|---|---|
| T01 | Planchers | 5K, départ | J 4850.0000; G 4600.0000; marge 150.0000; breach NON | PASS |
| T02 | Planchers | 10K, départ | J 9700.0000; G 9200.0000; marge 300.0000; breach NON | PASS |
| T03 | Planchers | 10K, equity juste au-dessus | J 9700.0000; G 9200.0000; marge 0.0100; breach NON | PASS |
| T04 | Planchers | 10K, equity exactement au floor | J 9700.0000; G 9200.0000; marge 0.0000; breach OUI | PASS |
| T05 | Planchers | 10K, equity sous floor | J 9700.0000; G 9200.0000; marge -0.0100; breach OUI | PASS |
| T06 | Planchers | 10K, balance intacte, perte latente −300 | J 9700.0000; G 9200.0000; marge 0.0000; breach OUI | PASS |
| T07 | Planchers | 10K, reset avec balance 9 400 | J 9118.0000; G 9200.0000; marge 150.0000; breach NON | PASS |
| T08 | Planchers | 10K, floor global atteint | J 9118.0000; G 9200.0000; marge 0.0000; breach OUI | PASS |
| T09 | Planchers | 10K, reset après gain, balance 10 400 | J 10088.0000; G 9200.0000; marge 312.0000; breach NON | PASS |
| T10 | Planchers | 10K, gain latent +500 au reset, balance 10K | J 9700.0000; G 9200.0000; marge 800.0000; breach NON | PASS |
| T11 | Planchers | 10K, perte latente −250 au reset | J 9700.0000; G 9200.0000; marge 50.0000; breach NON | PASS |
| T12 | Planchers | 10K, coût simulé 1 et latent −299 | J 9700.0000; G 9200.0000; marge 0.0000; breach OUI | PASS |
| T13 | Planchers | Breach antérieur, equity remontée (état absorbant) | J 9700.0000; G 9200.0000; marge 400.0000; breach OUI | PASS |
| T14 | Best day | [600,200,200,−100] | P 1000.00; M 600.00; 60.0000 %; gate NON | PASS |
| T15 | Best day | [600,200,200,−100,200] | P 1200.00; M 600.00; 50.0000 %; gate OUI | PASS |
| T16 | Best day | [500,500] | P 1000.00; M 500.00; 50.0000 %; gate OUI | PASS |
| T17 | Best day | [500,499.99] | P 999.99; M 500.00; 50.0005 %; gate NON | PASS |
| T18 | Best day | [0,−100] | P 0.00; M 0.00; ratio N/A; gate NON | PASS |
| T19 | Claim | 10K, équilibre 11K, jours 500/500, flat | OUI | PASS |
| T20 | Claim | 10K, balance 10 800, latent +300, jours 400/400, position ouverte | NON | PASS |
| T21 | Claim | 10K, balance 11K mais 600/400 | NON | PASS |
| T22 | Claim | 10K, balance 11K, 500/500, ordre restant | NON | PASS |
| T23 | Payout | profit 300, jours 150/150, flat | net exact 270.000; gate OUI; paiement théorique 270.000; surplus 0.000 | PASS |
| T24 | Payout | profit 22.22 (seuil théorique strict avant arrondi), 11.11/11.11 | net exact 19.998; gate NON; paiement théorique N/A; surplus N/A | PASS |
| T25 | Payout | profit 22.24, 11.12/11.12 | net exact 20.016; gate OUI; paiement théorique 20.016; surplus 0.000 | PASS |
| T26 | Payout | profit 15 000, jours 7500/7500 (beta, journée sans payout précédent) | net exact 13500.000; gate OUI; paiement théorique 10000.000; surplus 3500.000 | PASS |
| T27 | Payout | profit 300, demande partielle | net exact 270.000; gate NON; paiement théorique N/A; surplus N/A | PASS |
| T28 | Payout | profit 300, jours 200/100 | net exact 270.000; gate NON; paiement théorique N/A; surplus N/A | PASS |
| T29 | Payout | profit 300, ordre restant | net exact 270.000; gate NON; paiement théorique N/A; surplus N/A | PASS |
| T30 | Frais | notionnel 10K stable, taker/taker | 6.000000 | PASS |
| T31 | Frais | notionnel 10K stable, maker/taker | 4.000000 | PASS |
| T32 | Frais | notionnel 10K stable, maker/maker | 2.000000 | PASS |
| T33 | Frais | notionnels 10K puis 9 950, taker/taker | 5.985000 | PASS |

## 14_HYPOTHESIS / 15_REMAINING_GAP — cas exclus de validation

| ID | Cas | Alternative ou limite | Traitement |
|---|---|---|---|
| A01 | Payout dans même jour, Bd=10 300, B0=10 000 | ancienne floor 9 991, marge après reset 9 ; nouvelle floor 9 700, marge 300 | Indéterminé : ne pas automatiser |
| A02 | Payout dans même jour, Bd=10 400, B0=10 000 | ancienne floor 10 088 > equity réinitialisée 10 000 ; nouvelle floor 9 700 | Indéterminé : pas d'inférence de breach réel |
| A03 | Profit net simulé 22,22 | récompense disponible exacte avant arrondi 19,998 ; un arrondi à 2 décimales pourrait afficher 20,00 | Moteur/arrondi à confirmer |
| A04 | Position ouverte 5 min avant heure UTC | documentation résumée ≥1 h vs position présente à l'heure | Appliquer coût conservateur en modèle, confirmer |
| A05 | Best day et frais/funding hors trades clôturés | définition de day positive sur PnL clôturé, détails attribution coûts à préciser | Ne pas attribuer rétroactivement sans preuve |
| A06 | Frais exacts 5,985 USD (T33) | 5,98 ou 5,99 selon convention et arrondi par fill/total ; calcul flottant naïf a donné 5,98 | Conserver montant exact et tester les règles d'arrondi, ne pas supposer celle d'OWNIT |

A01–A02 relèvent de G05 ; A03 de G05/G07 ; A04–A06 de G07 (A05 touche aussi G05). Exactitude, arrondi de récompense par transfert et de coûts par fill, référence mark/prix et granularité temporelle ne sont pas validés. Ne pas exploiter une ambiguïté ou chercher à approcher un breach. Les positions « flat » sont explicites dans les tests. Tous les montants de profit sont des entrées arbitraires et ne sont pas des résultats de trades.

## 16_TODO / 17_RESUME_POINT
- D01 : accusé réception reçu, attendre la réponse de fond et les pièces contractuelles; pas de texte privé ni d'identifiant de messagerie publié.
- D02 / G02 : consultation AMF non complète, reportée par instruction de l'utilisateur ; gate P0 maintenu.
- D03 / D04 : checkout expurgé et preuves audit/réserves restent à fournir, sans commande ni signature.
- Reprendre les tests lorsque les six ambiguïtés reçoivent une réponse écrite/datée ; corriger les fixtures si changement de règle. La suite indépendante décrite ici ne constitue pas une ouverture du Risk Playbook, ni un backtest, ni une décision de compte. **NO GO achat, HOLD playbook.**
