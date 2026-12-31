---
doc_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01_DECISIONS
doc_type: decisions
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
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/index/inbox/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01.md
---

# DECISIONS

| Date | Décision | Statut |
|---|---|---|
| 2026-12-31 | Parent ouvert avec plan initial ; document initial figé. | ACCEPTÉ |
| 2026-12-31 | Import GitHub direct sur branche parent, doc-only ; pas de merge ni PR implicite. | ACCEPTÉ |
| 2026-12-31 | Sources privées retirées uniquement des liens et remplacées par des liens relatifs publics du repo. | APPLIQUÉ |
| 2026-12-31 | GO_PARENT avec NEXT_ATTACH_TARGET ; rattachement Perf Engine / Trading Lab candidat, non prouvé. | À QUALIFIER |
| 2026-12-31 | Audit puis simulation puis décision ; aucun achat sans autorisation. | ACCEPTÉ |
| 2026-12-31 | 5K/10K, BTC/ETH/SOL, 0,25 % de risque et limites proposées. | HYPOTHÈSES À TESTER |
| 2026-12-31 | Inbox locale ; aucune agrégation globale ni promotion de produit. | DIFFÉRÉ |
| 2026-12-31 | Child GO_OWNIT_CRYPTO_RULES_AUDIT_01 ouvert sur branche parent ; recherche publique V1 livrée, 32 règles/contrôles et neuf TX vérifiées. | APPLIQUÉ |
| 2026-12-31 | NO GO achat et HOLD passage playbook : contrat, éligibilité, formules et payout non établis. | GATE BLOQUÉ |
| 2026-12-31 | S16 E01–E06 intégrées : formules évaluation/app, best day et tarif affiché 10K ; ne pas les assimiler à un contrat ni à une sélection de compte. | APPLIQUÉ |
| 2026-12-31 | Gate réévalué : contrat/funded/payout, frais, checkout, Québec restant ; NO GO achat, HOLD playbook maintenus. | BLOQUÉ |
| 2026-12-31 | Lecture officielle V3 : 32 lignes réévaluées ; remplacer les anciens paramètres secondaires par les spécifications publiques ; conserver les divergences refund/activation et accord funded non obtenu. | APPLIQUÉ |
| 2026-12-31 | Gate V3 : aucun achat, HOLD playbook ; G01–G09 à traiter, audit seul actif. | BLOQUÉ |
| 2026-12-31 | V4 : demande écrite support expédiée avec accord explicite ; AMF préparée non soumise, aucune commande ni validation contractuelle. | APPLIQUÉ / GATE BLOQUÉ |
| 2026-12-31 | V5 : à la demande de l'utilisateur, D02 AMF NON COMPLET / REPORTÉ. D01 accusé réception confirmé ; tests arithmétiques indépendants V5 33/33 après correction de précision, six ambiguïtés. Aucun changement de gate. | APPLIQUÉ / GATE BLOQUÉ |

| 2026-12-31 | V6 : modéliser le risque et les coûts en simulation, 36/36 sizing et 27/27 contrôles ; aucun paramètre approuvé ni réponse support de fond. G01–G09 restent ouverts ; gate inchangé. | APPLIQUÉ / GATE BLOQUÉ |

| 2026-12-31 | V7 : examiner les contraintes publiques, séparer Hyperliquid proxy du simulateur OWNIT, 35 fixtures de mesure/qualité ; préparer protocole monitor-only non déployé. DQ0 rights/capacité avant collecte. Aucun gap clôturé ni nouveau GO. | APPLIQUÉ / GATE BLOQUÉ |

| 2026-12-31 | V8 : DQ0 PARTIAL_DOC, MIT logiciel ≠ licence données ; policy réseau false, 86/86 hors ligne ; PF/MT/MPP Trading Lab candidat vérifié, non approuvé, Student CLOSED_FINAL ; G01–G09 ouverts. | APPLIQUÉ DOCUMENTAIRE / GATE BLOQUÉ |

Invariants : ne pas confondre plan, hypothèses et performance prouvée ; aucune opération financière ; aucune clé/seed ; pas de martingale ou achat automatique ; ne pas modifier la fiche initiale.
