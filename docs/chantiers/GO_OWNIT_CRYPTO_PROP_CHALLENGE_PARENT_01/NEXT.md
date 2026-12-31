---
doc_id: GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01_NEXT
doc_type: next_go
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

# NEXT_GO

- NEXT_GO : `GO_OWNIT_CRYPTO_RULES_AUDIT_01` (OPEN/BLOCKED — continuation V10 → V11 ; AMF non complète/reportée, réponse support de fond en attente).
- cible : poursuivre les points indépendants de D02, attendre preuve de fond D01, D03 et D04 ; AMF reportée mais G02 P0. [Tests V5](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/08_RULES_ARITHMETIC_TESTS.md), [Simulation de sizing et stress V6](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/09_RISK_SIZING_STRESS_TESTS.md). [Qualification exécution/coûts V7](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/10_EXECUTION_COST_QUALIFICATION.md), [Protocole collecte V7](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/11_MARKET_DATA_COLLECTION_PROTOCOL.md) préparés. [Droits/DQ0 V8](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/12_HYPERLIQUID_DATA_RIGHTS_DQ0.md) ; [Préflight Student Lab](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/13_COLLECTOR_PREFLIGHT_STUDENT_LAB.md) ; [86 contrôles](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/17_PREFLIGHT_FIXTURE_REPORT.md). V11 : Obtenir l'autorisation spécifique d'envoyer une seule demande d'orientation au support publié ; si accord, effectuer l'envoi et vérifier la réponse par objet, sinon conserver HOLD sans envoi. Obtenir conditions datées/droits/territoire, qualifier R01–R09 avant la décision DQ0 ; arbitrer scope MPP, contrat consommateur, machine et capacité séparément. Maintenir Student CLOSED_FINAL, aucune allocation, réseau/stockage réels HOLD. D01–D04 indépendants ; G01–G09 inchangés. Aucun nouveau GO, déploiement, achat ou backtest. Poursuivre D01–D04 ([suivi](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/07_DUE_DILIGENCE_FOLLOWUP.md)) et G01–G09 : pacte funded / Risk Disclosure, réponses écrites aux divergences, admissibilité Québec, sécurité, checkout ; 32 points réévalués et docs publiques V3 intégrées.
- V9 : S49–S51, canal technique #api-traders distingué du droit/licence, Terms API courant non vérifié, DQ0 OPEN_PARTIAL_DOC/HOLD. H01 demande juridique préparée et soumission conditionnellement autorisée par l'utilisateur, vérification humaine Cloudflare devant le formulaire, non soumise ; aucun champ renseigné ni ticket. Trading Lab retenu fonctionnellement (scope MPP/contrat consommateur et attache structurelle en attente), Student CLOSED_FINAL exclu comme cible opérationnelle ; machine UNASSIGNED, capacité NOT_RUN. Plan L0–L5 et DQ5 préparé, aucune implémentation, réseau marché, stockage réel, nouveau GO, achat ni déploiement. D01 accusé uniquement recontrôlé, D02 non complète/reportée, G01–G09 ouverts. [DQ0/H01 V9](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/18_V9_DQ0_RIGHTS_SUBMISSION.md) ; [arbitrage et plan V9](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md).
- V10 : vérification humaine PASS, formulaire Zendesk exige Wallet address* ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED, aucun champ saisi, aucun wallet ni compte. S52–S54 : observation formulaire, fiche app officielle liée depuis S50 et contexte AMF/ACVM ; courriel support publié identifié pour orientation juridique, PREPARED_NOT_SENT / AUTORISATION_DISTINCTE_EN_ATTENTE. DQ0 OPEN_PARTIAL_DOC/HOLD, R01–R09 inchangés ; D01 recontrôlé (accusé seulement), D02 non complète/reportée, D03/D04 sans nouvelle preuve, G01–G09 ouverts. Trading Lab fonctionnel, attache structurelle HOLD, Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN ; aucun nouveau GO, collecte, code runtime, déploiement ni achat. [H01 V10](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/20_V10_DQ0_H01_CHANNEL_VERIFICATION.md).
- livrable : rapport d'audit daté, décision GO/NO GO, faits distincts des hypothèses et gaps.
- gate : contrat funded et points critiques vérifiés ; toute absence reste NON VÉRIFIÉE ; blocages critiques empêchent passage au playbook.
- rattachement : child ouvert sur branche héritée, [NEXT.md child](../GO_OWNIT_CRYPTO_RULES_AUDIT_01/NEXT.md) ; NO GO achat, HOLD playbook.
- reprendre : [PARENT_STATE.md](PARENT_STATE.md) → [01_cadrage_parent.md](01_cadrage_parent.md) → [00_INITIAL_PROJECT_DOC.md](00_INITIAL_PROJECT_DOC.md) → NEXT child → rapport et gaps.
- aucun achat, ordre, code runtime ou changement de taille sans décision explicite.

## Priorité de reprise V11 — 31-12-2026
H01_EMAIL SENT_VERIFIED : autorisation acquise, envoi vérifié à 19:47 UTC, aucune réponse correspondante retrouvée. Ne pas renvoyer ; attendre et qualifier la réponse. Cette instruction prévaut sur les demandes historiques d'autorisation/envoi. Formulaire wallet toujours bloqué ; DQ0 HOLD et G01–G09 maintenus.

## V12 — suivi des supports (31-12-2026)
Contrôle Gmail élargi par expéditeur : accusé Hyperliquid reçu à 19:47:20 UTC, demande prise en charge par Zendesk, aucune réponse de fond retrouvée. H01_EMAIL = ACK_VERIFIED ; formulaire toujours BLOCKED_REQUIRED_WALLET. D01 OWNIT : accusé à 18:54:48 UTC, réponse annoncée sous 12 h, aucune réponse de fond retrouvée. D02 reportée. DQ0 HOLD, R01–R09 et G01–G09 inchangés. Relecture documentaire des limites API officielles (https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits) : 1200 poids REST/min/IP, 10 connexions WS ; aucune licence de conservation établie. Aucun appel marché, achat, déploiement ni relance. Prochaine reprise : qualifier les réponses de fond, ne pas renvoyer les demandes.
