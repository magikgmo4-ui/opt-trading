---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_REPORT
doc_type: audit_report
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
updated_at: 2027-01-01
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/00_INITIAL_PROJECT_DOC.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/01_RULES_AUDIT_REPORT.md
---

# Audit OWNIT — rapport V3.0 (lecture officielle détaillée)

> **État V24 prioritaire :** D03 PARTIAL_CHECKOUT_TERMS_CORROBORATED_NO_CLOSURE ; S71/E11 5K checkout 24,50 $ après remise, S72–S73 Terms/Rulebook/Choose/Claim relus ; G01/G03/G04/G08 OPEN, 18 non levés, G09 V22, DQ0 HOLD, D02 reportée ; aucun achat, relance ni runtime. [V24](49_V24_D03_CHECKOUT_TERMS_RECONCILIATION.md), [état JSON](50_V24_D03_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V24 D03 checkout 5K et Terms documentés, attendre clauses funded/Risk Disclosure, réconciliation refund/activation et conditions/frais de paiement ; D04 partiel, D02 reportée ; aucun V25 automatique.

> **État V23 historique (supplanté par V24) :** D03 partiel, S70 quatre captures opérateur : 5K nouveau prix affiché 24,50/49 $, 10K/règles corroborés ; G01/G03/G04/G08 ouverts, 18 non levés. D04 V22 partiel G09 P0, DQ0 HOLD, D02 reportée ; aucun achat, relance ni runtime. [V23](47_V23_D03_PRE_PURCHASE_AUDIT.md), [état JSON](48_V23_D03_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V23 D03 preuves UI partielles enregistrées, attendre checkout préconfirmation expurgé et conditions, D04 partiel, D02 reportée ; aucun V24 automatique.

> **État V22 historique :** D04 partiellement établi, S60–S69 : programme/autorité/rotation et statut non vérifié, registre primaire et actes ; audit indépendant, garde et solvabilité non démontrés, G09 P0 OPEN, 18 non levés. DQ0 HOLD, D02 reportée, D03 en attente ; pas de relance/runtime. [V22](45_V22_D04_INDEPENDENT_SECURITY_AUDIT.md), [état JSON](46_V22_D04_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V22 D04 preuves spécifiques partielles enregistrées, G09 P0 maintenu, D03 capture expurgée préconfirmation recommandée, D02 reste reportée ; aucun V23 automatique.

> **État V21 historique :** 9/9 gates OWNIT revus, 0 levé, 18 non levés ; S55 CNB contexte étranger, prix final et audit/solvabilité non qualifiés. DQ0 HOLD ; D01/H01 dernier contrôle post-V20, pas de nouvel accès boîte. D02 reportée, D03 capture préconfirmation recommandée, D04 preuves insuffisantes. [V21](43_V21_INDEPENDENT_OWNIT_GATE_REVIEW.md), [registre JSON](44_V21_INDEPENDENT_GATE_REVIEW.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V21 revue documentaire livrée, D03 capture expurgée préconfirmation recommandée (fournie par l'opérateur), D02 reste reportée ; aucun V22 automatique.

> **État V20 historique :** scope Trading Lab evidence-only et Data Center steward approuvés sur papier, parent OWNIT autonome ; aucune adoption, attache, droit ni activation. 18 gates non levés, aucun recontrôle support/source externe en V20 (dernier contrôle V17), aucune relance. [V20](41_V20_SCOPE_OWNERSHIP_DECISION.md), [décision JSON](42_V20_DECISION_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V20 décision documentaire enregistrée, aucun V21 automatique.

> **État V19 historique :** revue de gouvernance sur papier livrée ; aucune adoption/attache/droit/activation, 18 gates non levés. Supports et sources externes non reconsultés en V19 (dernier contrôle V17), aucune relance. [V19](38_V19_FORMAL_GOVERNANCE_REVIEW.md), [arbitrage](39_V19_GOVERNANCE_ARBITRATION.json), [politique](40_V19_TRUST_TRANSITION_POLICY.md). NEXT_GO : WAIT_EVIDENCE_OR_EXPLICIT_GOVERNANCE_DECISION — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V19 livrée documentaire, aucun V20 automatique.

> **État V18 historique :** V18 : option B conception approuvée ; vue candidate et reçu synthétique qualifiés (45/45 + 7/7, 50/50 régression), aucun droit ou gate changé. [V18](33_V18_EVIDENCE_CONTRACT_DESIGN.md), [état décision](37_V18_DECISION_STATE.json).

> **État V17 historique :** V17 revue documentaire livrée, 18 gates non levés, [rapport](30_V17_EVIDENCE_GATE_REVIEW.md), [registre](31_V17_GATE_REGISTER.json), [fiche décision](32_V17_CONTRACT_DECISION_CARD.md). Le recontrôle public S17/S18/S30 n'a pas rétabli l'accès OWNIT ; S44 illisible, S38/S39 techniques relues ; H01/D01 accusés seuls.

> **État V16 historique :** V16 livrée documentaire : réconciliation canonique, intégrité synthétique 50/50, compatibilité 4/4 (rejets attendus), régression V8/V14/V15 160/160. DQ0 HOLD ; H01_EMAIL/D01 ACK_VERIFIED recontrôlés V16 sans réponse de fond, H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED ; D02 AMF NON COMPLET/REPORTÉ, D03/D04 sans preuve nouvelle ; DQ0-R01–DQ0-R09 et G01–G09 non levés. Trading Lab evidence-only sélection fonctionnelle ; Data Center candidat, contrat 0.3 non approuvé, attache formelle HOLD, GO_PARENT, Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN. NO GO achat, HOLD playbook, aucun réseau marché, stockage réel, runtime ni déploiement. [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md). Les entrées historiques V1–V15 ne constituent pas des instructions courantes.

31 décembre 2026 (Montréal). **32/32 lignes réévaluées ; conditions d'évaluation publiques trouvées, règles opérationnelles deux phases documentées. Contrat funded distinct, divergences et admissibilité Québec non résolus. NO GO achat, HOLD playbook.**
[Lecture détaillée](06_OFFICIAL_DOCS_AUDIT.md) · [sources](03_SOURCE_REGISTER.md) · [preuves in-app V2](05_APP_EVALUATION_EVIDENCE.md) · [preuves Solana V1](02_PAYOUT_EVIDENCE.md) · [gaps et gate](04_REMAINING_GAPS.md). Aucun achat, connexion wallet, ordre ou acceptation de contrat. V4 : contrôle des preuves disponibles et demande support envoyée le 31-12-2026 ; voir [suivi](07_DUE_DILIGENCE_FOLLOWUP.md). Les lignes R01–R32 restent à l'état V3 tant qu'aucune réponse ou pièce n'est reçue et validée.

## 13_ESTABLISHED — portée de la preuve
- OWNIT.XYZ s.r.o., IČO 29804892, immatriculée juillet 2026 à Prague ; capital statutaire 10 000 CZK, FTMO Invest s.r.o. associé à 100 % à la constitution [S01–S02]. Terms publics S17 nomment OWNIT.XYZ s.r.o. comme contrepartie de l'évaluation. Ni garantie FTMO, ni solvabilité, ni conclusion réglementaire indépendante.
- Neuf transferts attribués vérifiés finalisés, total 6 634,07 USDC, cinq destinataires rapportés, 7–24 décembre [S07–S09]. Adresse du programme commune désormais recoupée dans S27 ; pas d'audit de code ou réserves.
- S16 : 6 captures fournies, compte 10K one-step 47,50 au lieu de 95, mêmes règles pour toutes tailles, 10/3/8, best day 50 %, refund affiché. Aucun contrat signé, checkout final ni sélection de compte.
- Documents publics officiels S17–S28 ouverts et comparés le 31 décembre. Terms datés 7 septembre 2026. §19.4 : priorité contractuelle des Terms ; l'accord funded et le Risk Disclosure mentionnés mais non capturés.

## Matrice évaluation / funded — 32 points
OFFICIAL_DOC = documentation opérationnelle publique, non garantie contractuelle ; PARTIAL = détail manquant ; CONFLICT = divergence à arbitrer ; CONFIRMED = fait vérifié de portée limitée. S16 = preuve UI ; S17 = Terms publics non acceptés. Ne pas assimiler une règle documentée à une garantie de payout. Toutes les lignes réévaluées, pas toutes clôturées.

| ID | Règle | Évaluation | Funded | Preuve | Critique / contrôle |
|---|---|---|---|---|---|
| R01 | Nature | simulation, aucun profit payable | simulation, récompense sous contrat distinct | S17–S20 OFFICIAL_DOC | contrat funded |
| R02 | Objectif | balance +10 % réalisée | aucune cible | S16,S18 OFFICIAL_DOC | claim all flat + ratio |
| R03 | Durée max | pas de deadline, activation/inactivité distinctes | pas de deadline opérationnelle, durée contractuelle possible | S17–S19 PARTIAL | pacte funded + activation |
| R04 | Jours minimum | aucun minimum annoncé, best day impose diversité | aucun minimum annoncé ; ratio payout | S18–S19 OFFICIAL_DOC | pas de trade forcé |
| R05 | Daily loss | 3 % du solde début jour, equity | idem | S16,S18 OFFICIAL_DOC | reset après payout |
| R06 | Reset journalier | 00 UTC | 00 UTC | S16,S18 OFFICIAL_DOC | 19h EST / 20h EDT |
| R07 | PnL latent | équité au mark | idem | S18,S26 OFFICIAL_DOC | gaps/slippage |
| R08 | Daily floor | 0,97 × balance à 00 UTC | idem | S18 OFFICIAL_DOC | arrondi/instant après reset payout |
| R09 | Frais/funding | commissions, funding et PnL latent comptent | idem | S18,S21–S22 PARTIAL | heure funding / arrondi |
| R10 | Max loss | 8 % initial, equity | idem | S16,S18 OFFICIAL_DOC | §12.2.3 contradictoire |
| R11 | Max loss type | 0,92 × B0 fixe | idem : reset du compte à payout | S18,S20 OFFICIAL_DOC | gouvernance règles / reset jour |
| R12 | Seuil exact | E au seuil ou dessous = breach | idem | S18 OFFICIAL_DOC | arrondi, incidents |
| R13 | Best day | M / somme jours positifs UTC <=50 %, gate funded, non breach | gate payout, reset funded et payout | S16,S18 OFFICIAL_DOC | traitement exact frais/arrondi |
| R14 | Profit split | aucune rémunération | 90 % net admissible | S17–S20 OFFICIAL_DOC | droit contractuel |
| R15 | Minimum payout | N/A | 20 USD récompense disponible nette ; brut théorique 22,23 | S18,S20 PARTIAL | historique 18,04 / arrondi |
| R16 | Délai payout | N/A | environ 1 h indicatif, revue/refus possibles | S20 PARTIAL | pas de SLA garanti |
| R17 | Plafond payout | N/A | 10K net/jour beta, vie du compte beta ; surplus perdu | S18,S20 OFFICIAL_DOC | jour du plafond et pacte |
| R18 | Remboursement | 100 % premier payout annoncé ; Rulebook autre refund | incohérence documentaire | S16–S20,S22,S28 CONFLICT | base remisée, conditions, rétractation |
| R19 | Positions claim/retrait | positions closes et ordres en attente annulés | idem ; retrait intégral, reset sans report du surplus | S17–S20 OFFICIAL_DOC | same-day daily floor |
| R20 | Comptes | une évaluation active beta ; max agrégé 100K OWNIT | limite agrégée ; 400K groupe mentionné, non acquis | S17–S19 PARTIAL | interprétation plafond groupe |
| R21 | News/nuit/weekend | permis selon horaires | idem | S19,S25 OFFICIAL_DOC | risque réel des gaps |
| R22 | Copy/hedge | coordination, contournement et abus interdits | idem | S17,S25 PARTIAL | sanctions discrétionnaires, seuils |
| R23 | Bots/API | bots principe, aucune API beta ; ordres app | idem | S17,S19,S25 OFFICIAL_DOC | aucun scraping/intégration |
| R24 | Marchés | BTC/ETH/SOL et autres perps, liste dynamique | idem | S23 OFFICIAL_DOC | disponibilité/limite notionnelle compte |
| R25 | Levier | BTC/ETH/SOL 10x max public ; selon marché | idem | S23,S26 OFFICIAL_DOC | notionnel/marge/liquidation |
| R26 | Commissions | crypto/actions maker 0,01 %, taker 0,03 % ; FX/commodités/indices 0,001/0,007 % | idem | S21–S22 OFFICIAL_DOC | spread/slippage, conversion |
| R27 | Exécution | mark, carnet Hyperliquid décrit ; fills simulés | idem | S26 OFFICIAL_DOC | stop mark puis market ; limit traverse |
| R28 | KYC/AML | non systématique FAQ, contrôle possible | idem | S17,S19,S24 PARTIAL | pacte et politique locale |
| R29 | Québec/Canada | non exclus publiquement, droit local exigé | non confirmé | S11–S13,S24,S29 PARTIAL | confirmation écrite + qualification |
| R30 | Contrat/recours | Terms 07-09-2026 publics ; contrepartie nommée, conditions non acceptées | contrat funded distinct non trouvé | S17,S28 PARTIAL | pacte, Risk Disclosure, préavis, juridiction |
| R31 | Inactivité/résiliation | 30j activation, 90j inactivité, formulations divergentes | 90j Rulebook ; résiliation et durée contractuelle à vérifier | S17–S19 CONFLICT | 8–10 % prolongés, règles figées |
| R32 | Paiements | N/A | 9 transferts Solana finalisés, 6 634,07 USDC ; adresse officielle confirmée | S07–S09,S27 CONFIRMED | pas de solvabilité ni garantie |

## Modèles déterministes pour simulation hors ligne
B0 = initial, Bd = balance au reset 00 UTC, E = balance + latent au mark (coûts comptabilisés). F = max(0,97×Bd ; 0,92×B0). Breach E <= F. À 10K : cible balance 11 000, max floor 9 200, day floor initial 9 700. Bd=10 400 donne 10 088 ; Bd=9 400 donne F=9 200. E=9 700 à Bd=10 000 entraîne breach à égalité. Le latent ouvert au reset réduit la marge effective.
Best day M/P <= 50 % sur jours UTC positifs clôturés ; aucune soustraction des jours perdants ; reset claim funded et payout. +600/+200/+200 : 60 %, ajout +200 un nouveau jour : 50 % (exemple, pas un objectif quotidien). Voir les cas supplémentaires et les coûts dans [06_OFFICIAL_DOCS_AUDIT.md](06_OFFICIAL_DOCS_AUDIT.md).

## Tarifs et offre première évaluation — prix publics FAQ S19, offre observée S16 [S06,S14 historiques]
| Taille simulée | Frais publics FAQ / app | Offre 50 % théorique sauf 10K | Objectif 10 % | Daily 3 % nominal | Max 8 % nominal |
|---:|---:|---:|---:|---:|---:|
| 5 000 | 49 | 24,50 | 500 | 150 | 400 |
| 10 000 | 95 (FAQ/app) | 47,50 (app) | 1 000 | 300 | 800 |
| 25 000 | 239 | 119,50 | 2 500 | 750 | 2 000 |
| 50 000 | 449 | 224,50 | 5 000 | 1 500 | 4 000 |
| 100 000 | 749 | 374,50 | 10 000 | 3 000 | 8 000 |

Promotion première évaluation Seeker annoncée les 28–30 décembre ; S16 E01 confirme l'affichage du 10K one-step à 47,50 $ au lieu de 95 $ (50 % première évaluation). Attribution exclusive Seeker, expiration, autres tailles éligibles, devise exacte et total à vérifier au checkout. Les prix de référence des cinq tailles sont recoupés dans la FAQ (S19), mais susceptibles de changer. Les règles affichées sont identiques pour toutes les tailles, pas nécessairement les tarifs ou remises. Pas de renouvellement implicite, Terms publics : USD ; total checkout, taxes applicables, conversion et frais prestataire à vérifier. Frais potentiellement perdus intégralement. Aucun choix 5K/10K arrêté.

## 14_HYPOTHESIS
Les paramètres de risque, le compte 5K/10K et les setups initiaux ne sont pas validés. Simuler toute position ouverte au passage de l'heure funding, traiter les frais et buffers de slippage avant sizing. Ne pas présumer de l'éligibilité Québec, du refund, du reset intraday funded, du droit au payout, de la solvabilité ni de la stabilité des conditions. Les points contradictoires et limites sont détaillés dans [06](06_OFFICIAL_DOCS_AUDIT.md).

## 11_KEY_DECISIONS / 15_REMAINING_GAP
**NO GO achat ; HOLD passage playbook ; enfant OPEN/BLOCKED.** La lecture publique a levé l'essentiel des inconnues mécaniques ; preuves contractuelles funded, Risk Disclosure, confirmation Québec et arbitrage refund/activation/résiliation restent critiques. Vérifier checkout, limites de marché, sécurité et conditions discrétionnaires. Aucun autre GO ouvert ou achat autorisé. Reprendre [gaps et questions ciblées](04_REMAINING_GAPS.md).


> Addendum V5 (31-12-2026) : accusé de réception du support vérifié, aucune réponse de fond validée. D02 AMF non complet/reporté (G02 P0). [Tests arithmétiques hors ligne](08_RULES_ARITHMETIC_TESTS.md) : 33/33 après correction de précision, six ambiguïtés restantes ; pas de test du moteur réel, ni de backtest, ni de validation du risque. Matrice V3 inchangée sur le fond ; NO GO achat/HOLD playbook.

> Addendum V6 (31-12-2026) : [Sizing/stress V6](09_RISK_SIZING_STRESS_TESTS.md) ; 36/36 cas de sizing sous profils synthétiques, 27/27 contrôles de risque, tous les lots Base dépassent R sous Stress. Ni test de marché, ni paramètres approuvés. Recontrôle du support : seul accusé réception ; D02 AMF non complète/reportée, G01–G09 ouverts. Matrice V3 inchangée, NO GO achat / HOLD playbook.

> Addendum V7 (31-12-2026) : [Qualification exécution/coûts V7](10_EXECUTION_COST_QUALIFICATION.md) (18 contrôles documentaires examinés) et [Protocole collecte V7](11_MARKET_DATA_COLLECTION_PROTOCOL.md) (35/35 fixtures de calcul/qualité). S35–S44 documentent le panel OWNIT et l'API publique externe. Les valeurs min/qty/caps et maintenance, funding/FX, latence et règles discrétionnaires OWNIT restent partiellement inconnues ; Hyperliquid n'est qu'un proxy candidat. Aucun coût mesuré, collecteur, backtest stratégique ni achat. D01 accusé uniquement, D02 non complète/reportée ; G01–G09 ouverts. Matrice V3 préservée, NO GO achat/HOLD playbook.

> Addendum V8 (31-12-2026) : V8 : droits Hyperliquid partiellement documentés (DQ0 OPEN_PARTIAL_DOC, accès géographique et droits de conservation/redistribution non qualifiés) ; préflight documentaire, 86/86 contrôles synthétiques (38 observations, 24 formes/budget, 24 HOLD réseau). Rattachement PF/MT/MPP_PERF_ENGINE_TRADING_LAB candidat vérifié, non approuvé ; Student/Ollama CLOSED_FINAL, aucune allocation, connexion, collecte, déploiement ou achat. D01 accusé uniquement, D02 non complète/reportée ; G01–G09 ouverts. [Droits/DQ0](12_HYPERLIQUID_DATA_RIGHTS_DQ0.md), [préflight](13_COLLECTOR_PREFLIGHT_STUDENT_LAB.md), [preuve hors ligne](17_PREFLIGHT_FIXTURE_REPORT.md). Matrice V3 conservée ; NO GO achat/HOLD playbook.

> Addendum V9 (31-12-2026) : V9 : S49–S51, canal technique #api-traders distingué du droit/licence, Terms API courant non vérifié, DQ0 OPEN_PARTIAL_DOC/HOLD. H01 demande juridique préparée et soumission conditionnellement autorisée par l'utilisateur, vérification humaine Cloudflare devant le formulaire, non soumise ; aucun champ renseigné ni ticket. Trading Lab retenu fonctionnellement (scope MPP/contrat consommateur et attache structurelle en attente), Student CLOSED_FINAL exclu comme cible opérationnelle ; machine UNASSIGNED, capacité NOT_RUN. Plan L0–L5 et DQ5 préparé, aucune implémentation, réseau marché, stockage réel, nouveau GO, achat ni déploiement. D01 accusé uniquement recontrôlé, D02 non complète/reportée, G01–G09 ouverts. [DQ0/H01 V9](18_V9_DQ0_RIGHTS_SUBMISSION.md) ; [arbitrage et plan V9](19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md). Matrice V3 préservée, NO GO achat/HOLD playbook.

> Addendum V10 (31-12-2026) : V10 : vérification humaine PASS, formulaire Zendesk exige Wallet address* ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED, aucun champ saisi, aucun wallet ni compte. S52–S54 : observation formulaire, fiche app officielle liée depuis S50 et contexte AMF/ACVM ; courriel support publié identifié pour orientation juridique, PREPARED_NOT_SENT / AUTORISATION_DISTINCTE_EN_ATTENTE. DQ0 OPEN_PARTIAL_DOC/HOLD, R01–R09 inchangés ; D01 recontrôlé (accusé seulement), D02 non complète/reportée, D03/D04 sans nouvelle preuve, G01–G09 ouverts. Trading Lab fonctionnel, attache structurelle HOLD, Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN ; aucun nouveau GO, collecte, code runtime, déploiement ni achat. [H01 V10](20_V10_DQ0_H01_CHANNEL_VERIFICATION.md). Matrice V3 préservée, NO GO achat/HOLD playbook.

> Actualisation V15 sync : V15_SYNC_GIT_CANONICAL_01 — V13–V15 consolidés ; V14 32/32 et V15 42/42 fixtures rejouées hors ligne ; DQ0 HOLD, H01_EMAIL et D01 ACK_VERIFIED (dernier contrôle V12, aucune réponse de fond alors validée), H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED, D02 AMF non complète/reportée, R01–R09 et G01–G09 ouverts. Trading Lab evidence-only sélection fonctionnelle, contrat/attache structurelle HOLD ; Data Center candidat, Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN. NO GO achat, HOLD playbook, aucun réseau marché/stockage réel/déploiement/runtime. [Consolidation V13–V15](25_V13_V15_CANONICAL_SYNC.md). La matrice V3 reste inchangée ; NEXT_GO V16, vérification de contrats consommateurs et de l'intégrité synthétique seulement.

## Actualisation V16
Revue des sources internes dépôt au HEAD V15, notamment registry producers/consumers, market_metrics.v1 et replay_context_reader ; preuves et chemins dans [V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md). H01/D01 accusés seuls recontrôlés sans relance. Aucune nouvelle licence/autorisation ni règle OWNIT établie ; la matrice R01–R32 n'est pas modifiée. DQ0-R01–DQ0-R09 séparés. V16 50/50 nouvelles fixtures, 4/4 contrôles incompatibilité et 160/160 régression documentaires. NEXT_GO : GO_OWNIT_CRYPTO_RULES_AUDIT_01 — V17 (revue documentaire des preuves et qualification des gates ; OPEN/BLOCKED).

## Actualisation V17
S38/S39 reconsultées : documentation technique uniquement ; S44 sans texte lisible. S17/S18/S30 n'ont pas été accessibles au recontrôle, preuves historiques conservées sans prétendre les avoir nouvellement vérifiées. H01/D01 accusés seuls au dernier contrôle. Aucun nouveau droit ni règle contractuelle établi. 18 gates non levés ; [registre V17](31_V17_GATE_REGISTER.json). Option B de conception proposée, A attente effective ; NEXT_GO : WAIT_EVIDENCE_OR_EXPLICIT_DESIGN_DECISION — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V17 livrée, aucun V18 automatique.

## Actualisation V18
Option B approuvée uniquement en conception ; contrat producteur/consommateur candidat, preuves V18 synthétiques, aucun passage à un contrat réel, MPP, collecte ou playbook. Gates dernier contrôle V17. NEXT_GO : WAIT_EVIDENCE_OR_EXPLICIT_FORMAL_GOVERNANCE_REVIEW — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V18 livrée, aucun V19 automatique.

## Actualisation V21
V21 revue indépendante G01–G09 livrée : S55 avis CNB RS2023-18 (note 3, rémunération liée aux résultats simulés à examiner sous le droit tchèque des dérivés ; aucune qualification OWNIT/Québec), listes AMF reconsultées, checkout non vérifié, audit/solvabilité non établis. 9/9 Gxx examinés, 0 levé ; DQ0-R01–R09 non réexaminés en V21, 18 gates non levés, DQ0 HOLD. Décision V20 SCOPE_AND_STEWARDSHIP_PAPER_APPROVED et B_DESIGN_ONLY_APPROVED maintenues : Trading Lab evidence-only consommateur principal fonctionnel, Data Center steward descriptif, market_cost_evidence.v0 candidat ; pas d'adoption produit, attache ni autorité opérationnelle. Parent autonome GO_PARENT, child unique hérite branche, attache HOLD ; Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN ; index global divergence à batch distinct. D01/H01_EMAIL ACK_VERIFIED au dernier contrôle CHECK_POST_V20_SUPPORT_01, boîte non recontrôlée en V21, aucune relance ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET/NOT_SUBMITTED ; D02 NON COMPLET/REPORTÉ, D03 preuves checkout manquantes, D04 contexte seul. NO GO achat, HOLD playbook ; aucun réseau marché, stockage réel, export, runtime ni déploiement. [V21](43_V21_INDEPENDENT_OWNIT_GATE_REVIEW.md), [registre JSON](44_V21_INDEPENDENT_GATE_REVIEW.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V21 revue documentaire livrée, D03 capture expurgée préconfirmation recommandée (fournie par l'opérateur), D02 reste reportée ; aucun V22 automatique.

## Actualisation V22 D04
V22 D04 audit documentaire ciblé G09 livré sur mandat explicite et nouvelles preuves spécifiques S60–S69 : Solscan Program/ProgramData/autorité et upgrade/rotation historiques recoupés, statut build non vérifié (Solscan/OtterSec), Security.txt non publié dans l'explorateur ; ARES et extrait actuel du registre tchèque confirment société, FTMO Invest 100 %, capital 10 000 CZK libéré, deux gérants représentant conjointement ; collection officielle un seul acte constitutif, aucun état financier listé. G09 reste P0 OPEN : aucun audit indépendant du code/version déployée, garde/multisig/contrôle de la clé et réserves/engagements/garantie non démontrés. 18 gates non levés (1 G09 réexaminé V22, 8 autres Gxx repris V21, DQ0-Rxx repris V17), DQ0 HOLD. Décision V20 SCOPE_AND_STEWARDSHIP_PAPER_APPROVED et B_DESIGN_ONLY_APPROVED maintenues : Trading Lab evidence-only consommateur principal fonctionnel, Data Center steward descriptif, market_cost_evidence.v0 candidat ; pas d'adoption produit, attache ni autorité opérationnelle. Parent autonome GO_PARENT, child unique hérite branche, attache HOLD ; Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN ; divergence index global à batch distinct. D01/H01_EMAIL ACK_VERIFIED dernier contrôle enregistré CHECK_POST_V20_SUPPORT_01, boîte non recontrôlée V22, aucune relance ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET/NOT_SUBMITTED ; D02 NON COMPLET/REPORTÉ, D03 preuves checkout manquantes, D04 PARTIAL_SUBSTANTIVE_EVIDENCE_NO_CLOSURE. NO GO achat, HOLD playbook ; aucun réseau marché, stockage réel, export, runtime ni déploiement. [V22](45_V22_D04_INDEPENDENT_SECURITY_AUDIT.md), [état JSON](46_V22_D04_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V22 D04 preuves spécifiques partielles enregistrées, G09 P0 maintenu, D03 capture expurgée préconfirmation recommandée, D02 reste reportée ; aucun V23 automatique.

## Actualisation V23 D03
V23 D03 audit préachat partiel sur quatre captures opérateur S70/E07–E10 (quatre fichiers, trois vues informatives distinctes : sélection 5K, sélection 10K, règles répétées). Nouveau prix affiché 5K 24,50 $ contre 49 $ ; 10K 47,50 $ contre 95 $ reconfirmé ; remise 50 % première évaluation, fee unique décrite remboursable, règles évaluation 10/3/8 %, délai de réussite illimité, best day 50 %, refund 100 % conditionné au premier payout. Aucun checkout final, devise/taxes/frais/expiration, texte funded/Risk Disclosure, clause refund/rétractation ou activation/inactivité obtenus ; D03 PARTIAL_APP_EVIDENCE_NO_CHECKOUT, G01/G03/G04/G08 réévalués et maintenus OPEN ; G09 P0 maintenu sur V22 D04 preuves spécifiques partielles (programme/ProgramData/autorité/rotation, build non vérifié, registre primaire, aucun audit/garde/solvabilité suffisants). 18 gates non levés (4 Gxx V23, G09 V22, autres Gxx V21, DQ0-Rxx V17), DQ0 HOLD. Décisions V20 SCOPE_AND_STEWARDSHIP_PAPER_APPROVED et B_DESIGN_ONLY_APPROVED intactes : Trading Lab evidence-only consommateur principal fonctionnel, Data Center steward descriptif, market_cost_evidence.v0 candidat ; adoption/attache/autorité opérationnelle non approuvées. Parent autonome GO_PARENT, child unique hérite branche, attache HOLD ; Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN ; divergence index global à batch distinct. D01/H01_EMAIL ACK_VERIFIED dernier contrôle enregistré CHECK_POST_V20_SUPPORT_01, boîte non recontrôlée V23, aucune relance ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET/NOT_SUBMITTED ; D02 NON COMPLET/REPORTÉ. NO GO achat, HOLD playbook ; aucun réseau marché, stockage réel, export, runtime ni déploiement. [V23](47_V23_D03_PRE_PURCHASE_AUDIT.md), [état JSON](48_V23_D03_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V23 D03 preuves UI partielles enregistrées, attendre checkout préconfirmation expurgé et conditions, D04 partiel, D02 reportée ; aucun V24 automatique.

## Actualisation V24 — 01-01-2027
V24 D03 suite à S71/E11 (capture opérateur 4985.png de préconfirmation 5K) et S72–S73 (Terms S17 datés 07-09-2026 relus avec Rulebook, Choose et Claim funded). Checkout affiché 49,00 $ moins 24,50 $ (50 %) = total 24,50 $ ; USD selon §3.7, taxes dues par OWNIT incluses selon §3.9, frais de transaction/conversion possibles selon §§3.7–3.8 ; mode de paiement wallet/transfert manuel USDC non choisi, deux cases non cochées, aucun paiement observé. Rétractation 14 jours pour Consumer avant premier trade (§11), démarrage du service au paiement annoncé ; refund premier payout distinct, exception et base de remboursement après remise non établies (§3.12, Rulebook vs Choose). Activation 30j, suspension puis demande de renouvellement sous 6 mois, inactivité 90j ; divergences et droit de résiliation/modification maintenus. §6 accord funded séparé et admission non garantie ; pacte funded/Risk Disclosure absents des éléments obtenus. D03 PARTIAL_CHECKOUT_TERMS_CORROBORATED_NO_CLOSURE ; G01/G03/G04/G08 réévalués OPEN, 18 gates non levés (4 Gxx V24, G09 V22, autres Gxx V21, DQ0-Rxx V17), DQ0 HOLD. G09 P0 D04 V22 partiel (programme/ProgramData/autorité/rotation, build non vérifié, registre primaire, audit/garde/solvabilité insuffisants). Décisions V20 SCOPE_AND_STEWARDSHIP_PAPER_APPROVED et B_DESIGN_ONLY_APPROVED intactes : Trading Lab evidence-only consommateur principal fonctionnel, Data Center steward descriptif, market_cost_evidence.v0 candidat ; adoption/attache/autorité opérationnelle non approuvées. Parent autonome GO_PARENT, child unique hérite branche, attache HOLD ; Student CLOSED_FINAL, host UNASSIGNED, capacité NOT_RUN ; divergence index global à batch distinct. D01/H01_EMAIL ACK_VERIFIED dernier contrôle enregistré CHECK_POST_V20_SUPPORT_01, boîte non recontrôlée V24, aucune relance ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET/NOT_SUBMITTED ; D02 NON COMPLET/REPORTÉ. NO GO achat, HOLD playbook ; aucun réseau marché, stockage réel, export, runtime ni déploiement.
[V24](49_V24_D03_CHECKOUT_TERMS_RECONCILIATION.md), [état JSON](50_V24_D03_EVIDENCE_STATE.json).
