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

## Pièces requises, sans achat ni signature
- Écrans compte et checkout (taille, devise, prix, remise Seeker, taxes/frais, remboursement) ; sans finaliser. 
- Rules / Terms / Terms of Service / FAQ pour évaluation ET funded ; version et date, annexes, accord du funded si distinct.
- Payouts : split effectif, délai, min brut/net, plafond, best-day et reset, règle après retrait, remboursement frais, traitement des refus ; KYC et restriction de résidence.
- Fees/Markets : contrats exacts, levier/marge, prix de référence, funding, spread, commissions, slippage/stop, horaires, liquidation, inactivité.
- Vérifier les captures expurgées : aucune seed, clé, adresse wallet personnelle, identité, UID ou preuve KYC dans GitHub.

## Questions au support (brouillon, non envoyé)
1. Un résident du Québec (Canada) peut-il légalement acheter l'évaluation, la réussir et recevoir des paiements USDC ? Entité contractante, juridiction, conditions et procédure de litige ? KYC requis et moment ?
2. Fournir les conditions officielles datées de l'évaluation ET du funded. Confirmer compte simulé, mécanisme de rémunération, éventuelles modifications rétroactives.
3. Daily loss 3 % : formule exacte et deux exemples (capital initial 10K, ouverture jour 10 400, perte fermée et perte latente), référence balance/equity, inclusion commissions/funding, reset UTC, position ouverte au reset, égalité ou franchissement, sanction. 
4. Max loss 8 % : statique ou trailing ? Exemple après gains puis retrait ; formule après payout, marge et traitement du gross/net.
5. Best-day 50 % : dénominateur, fenêtres, jours négatifs, seuil exact, phase concernée, effet d'excès (report ou échec), réinitialisation.
6. Règles de retrait : montant minimum brut/net, profit split exact par compte, délai min/max, plafond beta, frais, fréquence, KYC, motif refus/recours, positions à fermer, mécanisme et montant du remboursement initial (dont offre Seeker), autres restrictions.
7. Marchés BTC/ETH/SOL, levier et calcul marge, commissions, funding, fill/stop/slippage, horaires, week-end/news/overnight, hedging, scalping, API/bots/copy, nombre de comptes, inactivité, résiliation.
8. Offre Seeker : tailles admissibles, prix exact et durée, condition premier challenge/compte, remise et remboursement.
9. Programme Solana officiel et mint USDC, périmètre des audits sécurité, garde des fonds et rôle de l'autorité d'upgrade, procédure de paiement et contestation.
 
## GATE
| Contrôle | Statut |
|---|---|
| Identité de société repérée | PARTIEL — contrepartie non confirmée |
| Historique paiements vérifiés | PARTIEL — 9 TX, aucune garantie |
| Règles commerciales recoupées | PARTIEL — pas de contrat |
| Formules 3 %, 8 %, best-day | BLOQUANT |
| Conditions funded, split et payout | BLOQUANT |
| Québec/Canada, KYC, recours | BLOQUANT |
| Tarifs checkout et sécurité | BLOQUANT avant achat |
| Décision | NO GO achat, HOLD playbook, audit OPEN/BLOCKED |

La phase publique est livrée sans prétendre à la validation. Après réception des pièces : dater/documenter en paraphrase avec preuve expurgée, corriger les lignes R01–R32, recalculer scénarios, soumettre une décision explicite. Le playbook n'est ouvert qu'après levée des points critiques ; l'achat demeure derrière les gates parent (validation en simulation et décision explicite). 
