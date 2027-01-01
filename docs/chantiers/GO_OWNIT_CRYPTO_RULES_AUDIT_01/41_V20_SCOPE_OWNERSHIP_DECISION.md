---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V20_SCOPE_OWNERSHIP_DECISION
doc_type: decision_record
repo: opt-trading
project: opt-trading
go_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01
status: open
lifecycle_stage: continuity
surface: chantier
source_kind: canonical
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/39_V19_GOVERNANCE_ARBITRATION.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/42_V20_DECISION_STATE.json
---

# V20 — décision documentaire sur le périmètre et les responsabilités

Date : 2026-12-31 (Montréal). Base Git distante : `2276afe6716227a1c4764d99478aeeb79a465512`. Décision opérateur exacte :

> GO V20 — J'approuve sur papier le périmètre evidence-only Trading Lab et Data Center comme steward du contrat. Maintenir les 18 gates, le parent OWNIT autonome et toutes les interdictions opérationnelles.

Statut : **SCOPE_AND_STEWARDSHIP_PAPER_APPROVED**. Cette approbation documentaire n'est pas une signature de propriétaires produit, une adoption de contrat, un rattachement, une licence de données ni une autorisation technique. B_DESIGN_ONLY_APPROVED (V18) reste valide. Les dossiers V18 et V19 sont des snapshots historiques préservés.

## 1/2/4 — référence intacte
[État parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md), [initial parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/00_INITIAL_PROJECT_DOC.md), [cadrage](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md), [initial child](00_INITIAL_PROJECT_DOC.md). Le parent couvre aussi la qualification du challenge, les phases privées et le funded/payout conditionnel. Aucune réduction du plan complet ni modification des références initiales.

## 9_SELECTED_SOLUTION / 11_KEY_DECISIONS
| Objet | Décision opérateur V20 | Limite explicite |
|---|---|---|
| Trading Lab | PF_PERF_ENGINE_TRADING_LAB / MT_PERF_ENGINE_TRADING_LAB / MPP_PERF_ENGINE_TRADING_LAB ; consommateur fonctionnel principal evidence-only, sur papier | Ni rattachement structurel ni changement MPP ; pas de trading, signal, replay de données réelles ou backtest. |
| Data Center | PF_DATA_CENTER / MT_DATA_CENTER_NORMALIZED_REGISTRY / MPP_DATA_CENTER_NORMALIZED_REGISTRY ; steward descriptif du contrat candidat, sur papier | Ni seconde attache ni mandat opérationnel ; aucun changement registry, ACL ou stockage. |
| Parent OWNIT | GO_PARENT autonome ; PF_ID, MASTER_TARGET_ID et MASTER_PROJECT_PLAN_ID restent null ; child GO_CHILD_ATTACHED_TO_PARENT, unique et sur branche héritée | NEXT_ATTACH_TARGET conserve la référence fonctionnelle evidence-only, HOLD ; aucune attache à Trading Lab, Data Center ou nouveau produit. L'autorisation structurelle est distincte et non demandée. |
| Contrat | market_cost_evidence.v0 reste candidat distinct ; vue 0.1, input 0.3 historiques | Nom/version définitifs, adoption et signoff formel des responsables non acquis ; pas de migration ni substitution vers market_metrics.v1. |
| Gouvernance globale | Rôles approuvés seulement dans la continuité locale OWNIT | Écart d'index V19 maintenu, batch global dédié et décision explicite, aucun nouveau GO. |

La séparation des responsabilités signifie : Data Center définit et contrôle, à terme et si autorisé, contrat, provenance et vue minimale ; Trading Lab consomme la preuve minimale à des fins de recherche/replay autorisés, jamais les données brutes ni score/order/trading sur ce seul contrat. Contrat, reçu authentifié, cutoff indépendant, droits, versions, rétention, ACL, révocation, approbation d'implémentation et acceptation technique demeurent les prérequis de V19. Aucun transfert technique ici.

## 13_ESTABLISHED — contrôle de non-escalade
- Rejoué hors ligne le code de [politique V19](40_V19_TRUST_TRANSITION_POLICY.md) avec les 22 fixtures historiques du [JSON V19](39_V19_GOVERNANCE_ARBITRATION.json) : 22/22 PASS (régression, pas de nouveaux scénarios V19).
- Unique changement dans les entrées de politique : scope_approved false → true (périmètre fonctionnel sur papier). governance_approved (adoption formelle), attachment_authorized, rights_verified, implementation_authorized, runtime_authorized et toutes les autres entrées inchangées.
- Sept décisions recalculées : 7/7 identiques à V19, REVIEW true ; ATTACH, IMPLEMENT, COLLECT, CONSUME, EXPORT, FINANCIAL false.
- 18/18 statuts des gates identiques au registre V17 ; 0 levé. Rôles et identifiants structurels null vérifiés contre les documents initiaux. Toutes les permissions opérationnelles false. [État V20](42_V20_DECISION_STATE.json).
- Ce test est un rejeu de règles synthétiques documentaires, ni ACL runtime ni validation de sécurité ou de droits. Pas de CI, aucune connexion marché ou réconciliation globale.

## 15_REMAINING_GAP — aucune levée de gate
DQ0 HOLD ; G01–G09 et DQ0-R01–DQ0-R09 restent non levés, dernier contrôle probant V17. H01_EMAIL/D01 ACK_VERIFIED au dernier contrôle V17 (aucune vérification externe ou de messagerie en V20), H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET/NOT_SUBMITTED ; D02 AMF NON COMPLET/REPORTÉ, D03/D04 sans preuve nouvelle. Student CLOSED_FINAL ; host UNASSIGNED ; capacité NOT_RUN. NO GO achat ; HOLD playbook ; aucun achat, wallet, collecte, stockage réel, export, backtest, déploiement, runtime, MPP/registry, attache, merge/PR ni relance.

## 17_RESUME_POINT
NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V20 décision documentaire enregistrée, aucun V21 automatique.

Le prochain travail utile est une preuve primaire nouvelle (réponse substantielle H01/D01 ou preuve indépendante autorisée). Un contrôle ciblé des réponses peut être demandé sans renvoyer les demandes. Ne pas créer une nouvelle version sur ACK/délai/GO générique seul. Une autorisation d'implémentation, adoption formelle ou réconciliation globale est distincte et n'est pas accordée. Conserver le scope approuvé, ne pas répéter l'arbitrage V19/V20.

TRANSPORT_MODE: none (commit documentaire direct, branche parent dédiée, pas de merge/PR). [Décision machine-readable](42_V20_DECISION_STATE.json) contient le FILE_SCOPE incrémental exact. [FILE_SCOPE](FILE_SCOPE.txt) contient le périmètre cumulatif.
