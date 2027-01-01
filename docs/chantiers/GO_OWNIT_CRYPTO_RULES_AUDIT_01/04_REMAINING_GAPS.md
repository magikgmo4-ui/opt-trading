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

# 15_REMAINING_GAP / 16_TODO — V17 (registre Gxx historique conservé)

> **État V20 prioritaire :** scope Trading Lab evidence-only et Data Center steward approuvés sur papier, parent OWNIT autonome ; aucune adoption, attache, droit ni activation. 18 gates non levés, aucun recontrôle support/source externe en V20 (dernier contrôle V17), aucune relance. [V20](41_V20_SCOPE_OWNERSHIP_DECISION.md), [décision JSON](42_V20_DECISION_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V20 décision documentaire enregistrée, aucun V21 automatique.

> **État V19 historique :** revue de gouvernance sur papier livrée ; aucune adoption/attache/droit/activation, 18 gates non levés. Supports et sources externes non reconsultés en V19 (dernier contrôle V17), aucune relance. [V19](38_V19_FORMAL_GOVERNANCE_REVIEW.md), [arbitrage](39_V19_GOVERNANCE_ARBITRATION.json), [politique](40_V19_TRUST_TRANSITION_POLICY.md). NEXT_GO : WAIT_EVIDENCE_OR_EXPLICIT_GOVERNANCE_DECISION — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V19 livrée documentaire, aucun V20 automatique.

> **État V18 historique :** 18 gates non levés au dernier contrôle V17. V18 = option B conception seule approuvée, nouveau contrat formel non approuvé ; [V18](33_V18_EVIDENCE_CONTRACT_DESIGN.md). Aucune requalification juridique à V18.

> **État V17 historique :** 18 gates (9 Gxx, 9 DQ0-Rxx) non levés ; [registre V17](31_V17_GATE_REGISTER.json) et [rapport V17](30_V17_EVIDENCE_GATE_REVIEW.md). Pas de nouvelle demande ni traitement automatique ; [fiche décision](32_V17_CONTRACT_DECISION_CARD.md). État historique V1–V16 conservé.

> **État V16 historique :** V16 livrée documentaire : réconciliation canonique, intégrité synthétique 50/50, compatibilité 4/4 (rejets attendus), régression V8/V14/V15 160/160. DQ0 HOLD ; H01_EMAIL/D01 ACK_VERIFIED recontrôlés V16 sans réponse de fond, H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED ; D02 AMF NON COMPLET/REPORTÉ, D03/D04 sans preuve nouvelle ; DQ0-R01–DQ0-R09 et G01–G09 non levés. Trading Lab evidence-only sélection fonctionnelle ; Data Center candidat, contrat 0.3 non approuvé, attache formelle HOLD, GO_PARENT, Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN. NO GO achat, HOLD playbook, aucun réseau marché, stockage réel, runtime ni déploiement. Les G01–G09 de la matrice ci-dessous restent ouverts. Les DQ0-R01–DQ0-R09 de [V9](18_V9_DQ0_RIGHTS_SUBMISSION.md) sont distincts des R01–R32 OWNIT. Aucun envoi ni nouvelle autorisation à demander pour H01 ; [V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md). Les addenda V8–V10 conservent l'historique uniquement.

## Pièces acquises, portée limitée
S16 : six captures UI. S17–S28 : Terms publics 07-09-2026, Rulebook, payout, FAQ, Fees, Markets, Funding, admissibilité et exécution ; [lecture détaillée](06_OFFICIAL_DOCS_AUDIT.md). 32 lignes réévaluées, aucune prétention de clôture contractuelle. S27 recoupe le programme de neuf TX. S29 contexte réglementaire ; pas de qualification OWNIT. Aucun achat ni wallet. V4 : recontrôle ciblé S30–S34 ; demande support envoyée après autorisation explicite, AMF préparée non soumise. [Suivi D01–D04](07_DUE_DILIGENCE_FOLLOWUP.md). V5 : accusé de réception obtenu, réponse de fond en attente ; D02 marqué NON COMPLET / REPORTÉ par l'utilisateur. [33 cas arithmétiques et six ambiguïtés](08_RULES_ARITHMETIC_TESTS.md) ; aucun gap contractuel fermé. V6 : [Sizing/stress V6](09_RISK_SIZING_STRESS_TESTS.md) ; 36/36 sizing et 27/27 contrôles synthétiques, 18 tailles Base au-delà du budget sous stress au même lot. G06/G07 restent ouverts (lots/limites/coûts/marge et conditions discrétionnaires) ; aucun gap clôturé. D01 recontrôlé : seulement accusé réception, D02 inchangé. V7 : [Qualification exécution/coûts V7](10_EXECUTION_COST_QUALIFICATION.md) (18 points examinés) et [Protocole collecte V7](11_MARKET_DATA_COLLECTION_PROTOCOL.md) (35/35 fixtures). S35–S44 enregistrés. Minimum/pas/cap/maintenance OWNIT non chiffrés ; funding/FX/arrondi et discrétion ouverts ; données Hyperliquid ne sont pas données du simulateur. DQ0 qualification droits d'usage externe, périmètre et capacité avant collecte ; aucune mesure ni collecte lancée.

## Questions résiduelles par priorité — demande écrite envoyée à support@ownit.xyz le 31-12-2026 ; G01–G09 restent ouverts jusqu'aux preuves

| ID | Priorité | Pièce / question précise | Critère de validation |
|---|---|---|---|
| G01 | P0 | Fournir OWNIT Account Terms and Conditions funded et Risk Disclosure mentionnés au checkout, datés, avant achat. Conditions d'offre du pacte, durée, droit à récompense, refus, résiliation, recours et juridiction. | Textes exacts et cohérence avec Terms publics/Rulebook. |
| G02 | P0 | Éligibilité résident Québec/Canada pour achat, évaluation, funded et USDC. Contrôle KYC, restrictions et droits de recours ; vérifier qualification auprès de l'AMF. | Confirmation officielle et clarification réglementaire indépendante (pas seulement absence sur liste). |
| G03 | P0 | FAQ/Payouts/Fees/app annoncent premier payout refund ; Rulebook Refunds ne décrit que rétractation. Confirmer existence, base réelle payée (ex. 47,50), conditions first-time, remise Seeker, transfert séparé et preuve contractuelle ; rétractation 14 jours, ordre placé ou rempli, email obligatoire et nombre de refunds. | Clause et procédure datées sans contradiction. |
| G04 | P0 | 30j activation (§5.7.3) vs 90j inactivité (§12.2.3, Rulebook), exception position ouverte sans fills, définition de trade/fill, réactivation ; perte 8–10 % prolongée vs breach à 8 %. Paramètres figés vs modifications §14 et discrétion §7. | Règles uniformes, convention effective et date de version ; pas de présomption de tolérance. |
| G05 | P0 | Conditions funded de retrait/net : min 20 disponible, historique 18,04, arrondi, plafond net 10K/jour beta durant vie du compte, fuseau, surplus perdu, retrait intégral, traitement en cours, contrôle et recalcul floor après payout dans une même journée UTC. | Exemple de compte chiffré et réponse contractuelle, motif historique si connu ; pas de droit inféré des TX. |
| G06 | P0 | Détails des pratiques interdites et seuils de risque par idée corrélée, notionnel, levier, comportements irréalistes, sanctions, voie de revue d'erreur technique/breach/refus, résiliation §12. | Exemples et limites actionnables ; déterminer si compatible avec le plan avant playbook. |
| G07 | P1 | V7 X01–X18 : précision générale du panel documentée, mais valeurs minimum/step/max/maintenance effectives requises ; confirmer les règles de données et preuve de rapprochement OWNIT/externe. Confirmation exactitude fees/funding à l'heure (position ouverte <1 h), arrondi, FX 0,7 % sur PnL non USD (et portée funded), détail limites notionnelles BTC/ETH/SOL et modes, symboles et règles fill ; aucune API beta et limites extraction/monitoring. | Pages/écrans datés, coûts et données reproductibles ; aucun nouveau bot. |
| G08 | P1 | Checkout 10K montré à 47,50 USD : prix final, taxes/frais prestataire, éligibilité/expiration de l'offre et autres tailles, sans confirmer achat ni signer. | Récapitulatif expurgé, tarif exact, contrat applicable. |
| G09 | P0 | Audit programme Solana, gouvernance et autorité d'upgrade, garde et flux trésorerie, preuve de solvabilité et conditions du paiement. | Preuves indépendantes ou risque résiduel explicitement non démontré soumis à décision ; aucune seed/clé/signature. |

Aucune réponse de fond n'est validée à ce checkpoint. D02/G02 reste un P0 non complet ; l'utilisateur a demandé de poursuivre les points indépendants, sans lever le gate. P0 bloque gate formel ; P1 nécessaire avant décision achat et simulation qualifiée selon portée. Aucune obligation de répondre par prise de risque ; absence de réponse = NON VÉRIFIÉ. Ne pas publier de données personnelles, d'UID, wallet, clé, seed ou KYC. Voir [registre](03_SOURCE_REGISTER.md).

## Addendum V8 — DQ0 séparé des neuf gaps contractuels

V8 : droits Hyperliquid partiellement documentés (DQ0 OPEN_PARTIAL_DOC, accès géographique et droits de conservation/redistribution non qualifiés) ; préflight documentaire, 86/86 contrôles synthétiques (38 observations, 24 formes/budget, 24 HOLD réseau). Rattachement PF/MT/MPP_PERF_ENGINE_TRADING_LAB candidat vérifié, non approuvé ; Student/Ollama CLOSED_FINAL, aucune allocation, connexion, collecte, déploiement ou achat. D01 accusé uniquement, D02 non complète/reportée ; G01–G09 ouverts. [Droits](12_HYPERLIQUID_DATA_RIGHTS_DQ0.md) ; [préflight](13_COLLECTOR_PREFLIGHT_STUDENT_LAB.md). DQ0 ne ferme aucun Gxx, pas de mesure OWNIT. V11 : Obtenir l'autorisation spécifique d'envoyer une seule demande d'orientation au support publié ; si accord, effectuer l'envoi et vérifier la réponse par objet, sinon conserver HOLD sans envoi. Obtenir conditions datées/droits/territoire, qualifier R01–R09 avant la décision DQ0 ; arbitrer scope MPP, contrat consommateur, machine et capacité séparément. Maintenir Student CLOSED_FINAL, aucune allocation, réseau/stockage réels HOLD. D01–D04 indépendants ; G01–G09 inchangés. Aucun nouveau GO, déploiement, achat ou backtest.

## Addendum V9 — DQ0 séparé

V9 : S49–S51, canal technique #api-traders distingué du droit/licence, Terms API courant non vérifié, DQ0 OPEN_PARTIAL_DOC/HOLD. H01 demande juridique préparée et soumission conditionnellement autorisée par l'utilisateur, vérification humaine Cloudflare devant le formulaire, non soumise ; aucun champ renseigné ni ticket. Trading Lab retenu fonctionnellement (scope MPP/contrat consommateur et attache structurelle en attente), Student CLOSED_FINAL exclu comme cible opérationnelle ; machine UNASSIGNED, capacité NOT_RUN. Plan L0–L5 et DQ5 préparé, aucune implémentation, réseau marché, stockage réel, nouveau GO, achat ni déploiement. D01 accusé uniquement recontrôlé, D02 non complète/reportée, G01–G09 ouverts. [DQ0/H01 V9](18_V9_DQ0_RIGHTS_SUBMISSION.md) ; [arbitrage et plan V9](19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md). DQ0 ne ferme aucun Gxx.

## Addendum V10 — canal H01

V10 : vérification humaine PASS, formulaire Zendesk exige Wallet address* ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED, aucun champ saisi, aucun wallet ni compte. S52–S54 : observation formulaire, fiche app officielle liée depuis S50 et contexte AMF/ACVM ; courriel support publié identifié pour orientation juridique, PREPARED_NOT_SENT / AUTORISATION_DISTINCTE_EN_ATTENTE. DQ0 OPEN_PARTIAL_DOC/HOLD, R01–R09 inchangés ; D01 recontrôlé (accusé seulement), D02 non complète/reportée, D03/D04 sans nouvelle preuve, G01–G09 ouverts. Trading Lab fonctionnel, attache structurelle HOLD, Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN ; aucun nouveau GO, collecte, code runtime, déploiement ni achat. [H01 V10](20_V10_DQ0_H01_CHANNEL_VERIFICATION.md). DQ0 ne ferme aucun Gxx.

## Gate actualisé
| Contrôle | Statut |
|---|---|
| Identité | Terms évaluation nomment contrepartie, aucun contrat accepted ; pas de garantie FTMO |
| Paiements historiques | 9 TX confirmées et programme recoupé ; réserves non démontrées |
| Règles mécaniques évaluation/funded | OFFICIAL_DOC ; précision same-day, arrondi et funding restante |
| Terms évaluation | PUBLIC, divergence activations/refund, non acceptés |
| Accord funded/Risk Disclosure | BLOQUANT, non trouvés publiquement |
| Payout/droit/conditions discrétionnaires | PARTIEL, gate critique |
| Québec et sécurité | BLOQUANT, AMF non complète/reportée et preuves indépendantes insuffisantes |
| Prix final | PARTIEL, 10K affiché seulement |
| Décision | NO GO achat, HOLD playbook, OPEN/BLOCKED |

Reprise : [NEXT](NEXT.md) — WAIT_EVIDENCE_OR_EXPLICIT_FORMAL_GOVERNANCE_REVIEW — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V18 livrée, aucun V19 automatique. Registre V17 conservé, 18 gates non levés.
