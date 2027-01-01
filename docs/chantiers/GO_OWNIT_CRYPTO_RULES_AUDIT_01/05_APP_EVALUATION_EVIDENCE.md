---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_APP_EVALUATION_EVIDENCE
doc_type: evidence_register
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
  - app_evidence
surface: chantier
source_kind: canonical
updated_at: 2027-01-01
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/01_RULES_AUDIT_REPORT.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/03_SOURCE_REGISTER.md
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
---

# S16 — preuves in-app OWNIT, révision V2

> **État V24 prioritaire :** D03 PARTIAL_CHECKOUT_TERMS_CORROBORATED_NO_CLOSURE ; S71/E11 5K checkout 24,50 $ après remise, S72–S73 Terms/Rulebook/Choose/Claim relus ; G01/G03/G04/G08 OPEN, 18 non levés, G09 V22, DQ0 HOLD, D02 reportée ; aucun achat, relance ni runtime. [V24](49_V24_D03_CHECKOUT_TERMS_RECONCILIATION.md), [état JSON](50_V24_D03_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V24 D03 checkout 5K et Terms documentés, attendre clauses funded/Risk Disclosure, réconciliation refund/activation et conditions/frais de paiement ; D04 partiel, D02 reportée ; aucun V25 automatique.

Six captures fournies par l'utilisateur lors de la continuation du chantier. Date de réception : 2026-12-31 (Montréal) ; date/version de production de l'app inconnue. Les captures originales restent hors du dépôt public. Ce document en restitue les faits utiles, sans identifiants privés, images, ni lien privé. APP_CONFIRMED = information directement observée dans ces écrans, pas validation du contrat signé, éligibilité, disponibilité future ou paiement effectif.

| Réf. | Écran observé | Constat et portée |
|---|---|---|
| E01 | Choose evaluation size | One-step 10 000 $, 95 $ initial, 47,50 $ affichés, remise première évaluation 50 %, frais ponctuels décrits comme remboursables. Toutes tailles : mêmes règles d'évaluation. Pas de checkout final, taxes/FX, expiration, paiement effectué ou montant remboursé exact déduit. |
| E02 | Evaluation rules | Objectif 10 %, daily loss 3 %, max loss 8 %, durée illimitée, best day 50 %, refund 100 % au premier payout. |
| E03 | Profit target | Objectif 10 % du solde initial ; mesure sur balance, donc résultat des trades clôturés, et aucune date limite. |
| E04 | Max daily loss | Plancher = 97 % du solde (balance) à 00:00 UTC, contrôle sur equity pour le reste de la journée. Le PnL latent est donc pris en compte dans le contrôle, indépendamment du calcul de l'objectif. |
| E05 | Max loss | Plancher global = 92 % du solde initial ; fixé à l'achat pendant toute l'évaluation, sans hausse après gains ; contrôle equity, selon E02. |
| E06 | Best day rule | Meilleure journée positive / somme des journées positives ≤ 50 % ; jours négatifs exclus par définition. Condition de réclamation funded et payouts ; aucun breach du seul fait de dépasser 50 %. Exemple app : 2 500 / 10 000 = 25 %, conforme ; 1 200 / 2 000 = 60 %, non conforme, +400 d'autres gains positifs (si meilleur jour inchangé) permet d'atteindre 50 %. |

## Formules pour modèles de simulation seulement

B0 = balance initiale ; Bd = balance observée à minuit UTC ; B = balance (trades clôturés) ; E = equity (incluant PnL latent).
- T = 1,10 × B0 ; cible atteinte lorsque B ≥ T, sous réserve des autres gates.
- Fdaily = 0,97 × Bd ; Ftotal = 0,92 × B0 ; Fcontraignant = max(Fdaily, Ftotal). Le plancher daily reste fixe jusqu'au reset ; recalculer au reset à partir de la balance et non de l'equity. Contrôle des pertes sur E.
- Pour simulation prudente seulement : bloquer si E ≤ Fcontraignant ; le traitement exact de l'égalité et l'arrondi par la firme ne sont pas explicités sur ces captures. Ne pas tenter une violation réelle.
- Best day : pour P = somme des PnL journaliers strictement positifs et M = max de ces PnL, condition P > 0 et M/P ≤ 0,50. Si P = 0, ratio non défini et condition non satisfaite dans le modèle. À tout instant, si M reste inchangé, gains positifs supplémentaires minimum = max(0,2M − P). Deux jours gagnants égaux suffisent mathématiquement au ratio ; la politique de minimum de jours et la définition du PnL quotidien doivent être distinguées. Aucun minimum contractuel déduit de l'écran durée illimitée.
- Fenêtre funded, reset de la consistance après retrait, intra-journée, traitement fees/funding, positions ouvertes au reset, sanctions précises autres que best day, seuil d'égalité et règle funded après payout restent non vérifiés.
- Remboursement affiché 100 % : conditionné au premier payout, montant de la base après remise, exclusions et traitement du remboursement encore à établir. Ne pas assimiler une promesse à une garantie.

## Cas de contrôle B0 = 10 000 (unités $ affichées ; USD supposé selon rapport antérieur)

| Bd | Floor daily | Floor total | Floor contraignant | Marge si E = Bd |
|---:|---:|---:|---:|---:|
| 9 400 | 9 118 | 9 200 | 9 200 | 200 |
| 10 000 | 9 700 | 9 200 | 9 700 | 300 |
| 10 400 | 10 088 | 9 200 | 10 088 | 312 |
| 10 800 | 10 476 | 9 200 | 10 476 | 324 |
| 11 000 | 10 670 | 9 200 | 10 670 | 330 |

- Bd = 10 000 ; pertes réalisées -150 et latentes -160, E = 9 690, sous plancher 9 700 avant éventuels coûts : le modèle signale une violation.
- B = 10 950, E = 11 050 : la cible n'est pas acquise car B est sous 11 000.
- B = 11 000, best day 600, autres jours positifs 400 : cible atteinte, consistance non satisfaite (60 %) ; +200 de gains d'autres journées, meilleur jour inchangé, conduiraient au ratio 50 % (tout autre gate restant applicable).
- Journées +300, +250, +200, +150, +100 : total +1 000, ratio 30 %, illustration mathématique et non projection.
- Journées +600, +400, -100 : P = 1 000, profit net +900, ratio 60 %. Les pertes ne réduisent pas le dénominateur best day.
- Le budget de risque interne plus conservateur du parent reste hypothétique et non modifié.

## 15_REMAINING_GAP
S16 résout les formules d'évaluation (base, reset, type de drawdown et equity, cible sur balance) et confirme le mécanisme best day. Ne couvre pas le contrat, le détail des règles funded et des retraits, l'éligibilité, les frais de trading, ni le checkout final. Compte 10K observé et candidat de simulation, pas acheté ni sélection définitive. Maintenir NO GO achat et HOLD playbook jusqu'au gate.

## S70 — complément V23 D03
Date de réception : 2026-12-31 (Montréal) ; production/version inconnues. Original hors Git. Quatre captures :

| Réf. | Écran | Constat | Limite |
|---|---|---|---|
| E07 | Choose evaluation size | EVAL / ONE STEP, 5 000 $, prix de référence 49 $, prix affiché 24,50 $, remise première évaluation 50 %, fee unique indiquée remboursable ; règles identiques toutes tailles. | Sélection, pas checkout ; devise non explicitée, pas taxes/frais, expiration ni preuve d'achat. |
| E08 | Evaluation rules | 10 % profit target, 3 % max daily loss, 8 % max loss (equity sous le départ), durée illimitée pour passer, best day 50 %, refund 100 % au premier payout. | Résumé évaluation, aucun texte funded/Risk Disclosure, aucune clause de rétractation ou reset détaillée. |
| E09 | Choose evaluation size | EVAL / ONE STEP, 10 000 $, prix de référence 95 $, prix affiché 47,50 $, remise première évaluation 50 %, fee unique indiquée remboursable ; règles identiques toutes tailles. | Confirme l'affichage déjà vu E01 ; pas prix final, devise/frais/taxes/expiration non visibles. |
| E10 | Evaluation rules | Même résumé visible qu'E08 : 10/3/8, unlimited, best day 50 %, refund 100 % au premier payout. | Corroboration visuelle, pas quatrième jeu de règles distinct, pas d'égalité binaire présumée. |

5K candidat d'affichage, non choisi ; 10K reconfirmé. Les valeurs de départ calculées par S16 (pas un nouveau recalcul contractuel) : cible 5500/11000, floor daily initial 4850/9700, floor global 4600/9200. Formules précédentes inchangées. Voir [V23](47_V23_D03_PRE_PURCHASE_AUDIT.md), [état JSON](48_V23_D03_EVIDENCE_STATE.json). Aucun checkout ni achat, 18 gates non levés.

## Actualisation V24 — 01-01-2027
S71/E11 — 4985.png, Confirm order 5K : prix 49,00 $, remise 50 % -24,50 $, total dû 24,50 $, fee annoncée 100 % remboursable, wallet ou transfert manuel USDC sans choix ; deux consentements non cochés (Terms/Privacy et début prestation au paiement/perte rétractation au trading). Date/version image non visibles. Terms S72 §3.7 USD, §3.8 frais possibles, §3.9 taxes dues à OWNIT incluses. Aucune transaction ni droit au refund prouvés, 10K checkout non observé. Aucune diffusion image originale.
[V24](49_V24_D03_CHECKOUT_TERMS_RECONCILIATION.md), [état JSON](50_V24_D03_EVIDENCE_STATE.json).
