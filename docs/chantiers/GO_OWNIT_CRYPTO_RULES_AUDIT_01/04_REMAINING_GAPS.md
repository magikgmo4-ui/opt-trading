---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_GAPS
doc_type: gap_register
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

# 15_REMAINING_GAP / 16_TODO — pièces et gate

## Pièces reçues
- Six captures in-app S16 E01–E06 : [preuves et formules](05_APP_EVALUATION_EVIDENCE.md). Formules 3 %/8 %, cible 10 % sur balance, best day 50 % (gates funded et payout, non éliminatoire), 10K/47,50 $ affiché, refund 100 % au premier payout. Règles d'évaluation identiques par taille.

## Pièces requises, sans achat ni signature
- Checkout final (devise, prix total, taxes/frais, conditions remise/remboursement) ; tarif 10K 47,50 $ affiché dans S16, ne pas finaliser. 
- Terms / Terms of Service / FAQ pour évaluation ET funded ; version et date, annexes, accord du funded si distinct. Règles détaillées évaluation reçues ; écrans funded encore requis.
- Payouts : split effectif, délai, min brut/net, plafond, best-day et reset, règle après retrait, remboursement frais, traitement des refus ; KYC et restriction de résidence.
- Fees/Markets : contrats exacts, levier/marge, prix de référence, funding, spread, commissions, slippage/stop, horaires, liquidation, inactivité.
- Vérifier les captures expurgées : aucune seed, clé, adresse wallet personnelle, identité, UID ou preuve KYC dans GitHub.

## Questions au support (brouillon, non envoyé)
1. Un résident du Québec (Canada) peut-il légalement acheter l'évaluation, la réussir et recevoir des paiements USDC ? Entité contractante, juridiction, conditions et procédure de litige ? KYC requis et moment ?
2. Fournir les conditions officielles datées de l'évaluation ET du funded. Confirmer compte simulé, mécanisme de rémunération, éventuelles modifications rétroactives.
3. Daily loss 3 % : formule in-app 0,97 × balance à 00 UTC, comparée à equity ; confirmer applicabilité au funded, commissions/funding, position ouverte au reset, égalité/franchissement, arrondi, sanction. Confirmer les détails de calcul dans les termes.
4. Max loss 8 % : statique in-app en évaluation, confirmer périmètre funded, seuil égalité, exemple après gains et retrait ; formule après payout, marge et traitement gross/net.
5. Best-day 50 % des journées positives combinées, aucun breach, gate claiming funded et payout in-app : préciser fenêtres, PnL net/jour, timezone de journée, reset après retrait et conditions contractuelles.
6. Règles de retrait : montant minimum brut/net, profit split exact par compte, délai min/max, plafond beta, frais, fréquence, KYC, motif refus/recours, positions à fermer, mécanisme et montant du remboursement initial (dont offre Seeker), autres restrictions.
7. Marchés BTC/ETH/SOL, levier et calcul marge, commissions, funding, fill/stop/slippage, horaires, week-end/news/overnight, hedging, scalping, API/bots/copy, nombre de comptes, inactivité, résiliation.
8. Offre première évaluation : 10K 47,50 $ affiché ; confirmer attribution Seeker, autres tailles admissibles, prix final et devise, durée, conditions premier challenge/compte et remboursement après remise.
9. Programme Solana officiel et mint USDC, périmètre des audits sécurité, garde des fonds et rôle de l'autorité d'upgrade, procédure de paiement et contestation.
 
## GATE
| Contrôle | Statut |
|---|---|
| Identité de société repérée | PARTIEL — contrepartie non confirmée |
| Historique paiements vérifiés | PARTIEL — 9 TX, aucune garantie |
| Règles commerciales recoupées | PARTIEL — six preuves in-app, pas de contrat |
| Formules 3 %, 8 %, best-day | APP_CONFIRMED ÉVALUATION — détails techniques/funded à confirmer |
| Conditions funded, split et payout | BLOQUANT |
| Québec/Canada, KYC, recours | BLOQUANT |
| Tarifs checkout et sécurité | PARTIEL — prix 10K affiché ; total checkout, remboursement effectif et sécurité à vérifier avant achat |
| Décision | NO GO achat, HOLD playbook, audit OPEN/BLOCKED |

La phase publique est livrée, S16 règle les principales incertitudes d'évaluation, sans prétendre à la validation contractuelle. Après réception des pièces : dater/documenter en paraphrase avec preuve expurgée, corriger les lignes R01–R32, recalculer scénarios, soumettre une décision explicite. Le playbook n'est ouvert qu'après levée des points critiques ; l'achat demeure derrière les gates parent (validation en simulation et décision explicite). 
