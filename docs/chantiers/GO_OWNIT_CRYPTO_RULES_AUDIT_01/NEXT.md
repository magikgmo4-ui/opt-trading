---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_NEXT
doc_type: next_go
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

# 17_RESUME_POINT

- NEXT_GO : GO_OWNIT_CRYPTO_RULES_AUDIT_01 — V16 (continuation documentaire hors ligne, OPEN/BLOCKED).
- État : V15_SYNC_GIT_CANONICAL_01 — V13–V15 consolidés ; V14 32/32 et V15 42/42 fixtures rejouées hors ligne ; DQ0 HOLD, H01_EMAIL et D01 ACK_VERIFIED (dernier contrôle V12, aucune réponse de fond alors validée), H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED, D02 AMF non complète/reportée, R01–R09 et G01–G09 ouverts. Trading Lab evidence-only sélection fonctionnelle, contrat/attache structurelle HOLD ; Data Center candidat, Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN. NO GO achat, HOLD playbook, aucun réseau marché/stockage réel/déploiement/runtime.
- Reprise : [PARENT_STATE](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md) → [cadrage parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/01_cadrage_parent.md) → [initial parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/00_INITIAL_PROJECT_DOC.md) → [initial child](00_INITIAL_PROJECT_DOC.md) → [rapport](01_RULES_AUDIT_REPORT.md) → [gaps](04_REMAINING_GAPS.md) → [Consolidation V13–V15](25_V13_V15_CANONICAL_SYNC.md).

## 16_TODO
1. Reprendre le parent, les initial docs et le rapport V13–V15 ; vérifier les réponses de fond H01/D01 sans relance, qualifier droits/territoire et R01–R09, G01–G09 sans présumer de licence. D02 reste reportée.
2. Examiner les contrats existants Trading Lab et Data Center, documenter l'écart de scope producteur/consommateur et vérifier compatibilité/versioning sans modifier les MPP ni attacher le GO.
3. Préparer des fixtures de vérification effective du SHA-256 d'un dataset synthétique (octets, sérialisation, provenance, intégrité, corruption), cohérence manifeste/agrégat, unicité et temps as-of ; aucun dataset réel, aucun flux, aucun seuil nouveau approuvé.
4. Réévaluer uniquement sur preuves ; conserver DQ0 HOLD, GO_PARENT, host UNASSIGNED, NO GO achat et HOLD playbook tant que gates non levés ; aucun merge, déploiement ou runtime.

## Historique V11–V12 (dernier contrôle des supports)
## Priorité de reprise V11 — 31-12-2026
H01_EMAIL SENT_VERIFIED : autorisation acquise, envoi vérifié à 19:47 UTC, aucune réponse correspondante retrouvée. Ne pas renvoyer ; attendre et qualifier la réponse. Cette instruction prévaut sur les demandes historiques d'autorisation/envoi. Formulaire wallet toujours bloqué ; DQ0 HOLD et G01–G09 maintenus.

## V12 — suivi des supports (31-12-2026)
Contrôle Gmail élargi par expéditeur : accusé Hyperliquid reçu à 19:47:20 UTC, demande prise en charge par Zendesk, aucune réponse de fond retrouvée. H01_EMAIL = ACK_VERIFIED ; formulaire toujours BLOCKED_REQUIRED_WALLET. D01 OWNIT : accusé à 18:54:48 UTC, réponse annoncée sous 12 h, aucune réponse de fond retrouvée. D02 reportée. DQ0 HOLD, R01–R09 et G01–G09 inchangés. Relecture documentaire des limites API officielles (https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits) : 1200 poids REST/min/IP, 10 connexions WS ; aucune licence de conservation établie. Aucun appel marché, achat, déploiement ni relance. Prochaine reprise : qualifier les réponses de fond, ne pas renvoyer les demandes.
