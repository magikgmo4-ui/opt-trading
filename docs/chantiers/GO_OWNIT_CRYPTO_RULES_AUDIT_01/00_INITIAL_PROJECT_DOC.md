---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_INITIAL
doc_type: initial_project_doc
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
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/01_RULES_AUDIT_REPORT.md
GO_ID: GO_OWNIT_CRYPTO_RULES_AUDIT_01
GO_STRUCTURAL_ROLE: GO_CHILD_ATTACHED_TO_PARENT
PARENT_GO_ID: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01
PF_ID: null
MASTER_TARGET_ID: null
MASTER_PROJECT_PLAN_ID: null
NEXT_ATTACH_TARGET: null
"6_FINAL_TARGET": "Audit des conditions évaluation/funded, identité, admissibilité, risques et paiements ; décision de passage ou blocage."
BUNDLE_TARGET: null
TRANSPORT_MODE: none
CLOSE_GATE_MASTER_TARGET: pending
NEXT_GO: GO_OWNIT_CRYPTO_RULES_AUDIT_01
reference_canonique_principale: docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md
point_de_reprise: docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/NEXT.md
---

# GO_OWNIT_CRYPTO_RULES_AUDIT_01 — ouverture V1.0

Date : 2026-12-31 Montréal. Document initial du child, stable ; état évolutif dans le parent et NEXT.md.
Branche héritée : go/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01 ; base d’ouverture 332f716d58c7ecc9f4cf45029ec4ad5ba21f7334. Livraison directe documentaire, pas de patch/zip ni d'exécution machine.

## 1_MASTER_TARGET
Hériter du parent : qualifier une méthode de challenge OWNIT en simulation avant toute décision financière.

## 2_INITIAL_PROJECT_DOC
Le présent document fige le périmètre d’ouverture ; le [plan directeur parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md) et sa [fiche initiale](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/00_INITIAL_PROJECT_DOC.md) restent inchangés.

## 3_INITIAL_NEED
Reprendre le parent depuis GitHub, lire PARENT_STATE.md et ouvrir l'audit complet.

## 4_MASTER_PROJECT_PLAN / 5_GO_PLAN
Phase A du parent exclusivement : due diligence et règles. Les phases B–G restent conditionnelles.

## 6_FINAL_TARGET / 8_VALIDATED_PLAN
1. Vérifier identité et contrat, admissibilité locale.
2. Recouper règles et coûts de l’évaluation et du funded, marquer chaque niveau de preuve.
3. Vérifier paiements publiés sur Solana, programme et limites des preuves.
4. Documenter conflits et questions, établir une décision de poursuite.
5. Enregistrer l'état et NEXT_GO canonique.

## 12_INVARIANTS
Doc-only, monitor-only ; aucune transaction, achat, signature wallet, ordre, bot, données privées ni sollicitation du support au nom de l'utilisateur. Pas de changement du parent initial, pas d'index global, pas de merge/PR implicite. Un seul GO actif.

## GATE
Rapport sourcé, règles critiques contractuellement établies ou explicitement non vérifiées, éligibilité et politique de retrait confirmées pour ouvrir le playbook. Sans pièces critiques : NO GO achat, audit OPEN/BLOCKED. Une décision de ne pas poursuivre peut être documentée séparément, sans prétendre à une validation.
