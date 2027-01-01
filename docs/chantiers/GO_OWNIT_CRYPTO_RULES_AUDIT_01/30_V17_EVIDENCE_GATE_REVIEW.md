---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V17_EVIDENCE_GATE_REVIEW
doc_type: audit_report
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/NEXT.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/31_V17_GATE_REGISTER.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/32_V17_CONTRACT_DECISION_CARD.md
---

# V17 — revue de preuves, décision proposée et pause conditionnelle

> **État V18 prioritaire :** snapshot historique V17 ; déclencheur décision explicite B reçu, conception livrée dans [V18](33_V18_EVIDENCE_CONTRACT_DESIGN.md). Le registre V17 reste la photo des gates au point de revue V17 ; aucune preuve nouvelle de droit ou changement de statut de gate en V18.

Date : 2026-12-31, Montréal. HEAD d'entrée : `3e47e53b8e863876a1586db013e7fc34afe2802a` (V16). L'autorisation « Next go » ouvre la continuation documentaire V17 du même enfant, pas une autorisation de collecte, achat, relance, contrat formel ou réorganisation structurelle.

## 7_CANONICAL_STATE / 13_ESTABLISHED
- V16 récupérée directement sur la branche, 19 commits en avance et aucun retard sur sot/mainline ; 44 fichiers cumulés. Reprise par parent puis 1/2/4 et 5/6, document initial et plan inchangés.
- Les trois artefacts V16 (27/28/29) ont les mêmes SHA-256 que le rapport V16 ; exécution indépendante du bloc Python depuis le texte et les fichiers distants : **50/50 cas PASS**, résultat JSON identique au rapport stocké. Ce sont des régressions déjà comptabilisées, pas 50 nouveaux cas V17. Les 4 tests compatibilité et 160 régressions de V16 restent des preuves historiques, non rejouées ici.
- Consultation Gmail ciblée par expéditeur et objet des deux demandes, lecture des fils correspondants. H01_EMAIL envoyé V11, ACK à 19:47:20 UTC ; D01 ACK à 18:54:48 UTC ; mêmes messages déjà connus, **aucune réponse de fond retrouvée à V17**. Pas de relance ni nouvelle action mail ; aucune copie de message/identifiant privé conservée. D02 AMF reportée/non complète, D03/D04 sans nouvelle preuve.
- Relecture publique hors marché : S39 Hyperliquid Historical data (documentation technique, possibilité d'enregistrer soi-même des historiques et archive partielle/frais de transfert) ; S38 Rate limits (REST 1200 poids/min/IP, max 10 connexions WS). S44 page Terms sans texte lisible, aucun nouveau texte de licence qualifié. Aucun appel à l'API de marché ni téléchargement d'archive. Les références officielles OWNIT S17, S18 et S30 (Terms, Rulebook et transition/index funded ; variantes Markdown testées) n'ont pas été accessibles lors de ce recontrôle. Cela n'invalide pas l'historique V3–V15 et ne démontre ni retrait ni absence de documents. Aucun résultat secondaire promu au rang de preuve contractuelle.
- Revue des **18 contrôles** (9 Gxx et 9 DQ0-Rxx) : 0 levé, aucune preuve nouvelle de droit ou habilitation. Le registre V17 est [machine-readable](31_V17_GATE_REGISTER.json), en complément des matrices historiques (pas un outil de levée automatique).
- Contrat evidence-only distinct soumis comme proposition : [fiche de décision](32_V17_CONTRACT_DECISION_CARD.md). Décision explicite de conception en attente, pas de registry, MPP, attache ou machine modifiés.

## Contrôles de cohérence documentaire V17
10/10 assertions structurelles : identifiants exacts des 18 gates, zéro levée, preuve et critère présents pour chaque ligne, permissions toutes false, aucun nouveau GO, DQ0/achat/playbook HOLD, scope cumulatif exact 47 fichiers, liens relatifs résolus sur les fichiers modifiés (126 liens), initial docs et artefacts V16 préservés, périmètre OWNIT uniquement. Ce contrôle ne constitue ni une qualification juridique ni un test de runtime.

## Revue des gates OWNIT
| Gate | Priorité | État V17 | Élément restant |
|---|---|---|---|
| G01 | P0 | OPEN | Pacte funded et Risk Disclosure — Texte daté des deux documents applicables au checkout, clauses droit/refus de récompense, recours, durée, résiliation, juridiction et cohérence avec Terms/Rulebook. |
| G02 | P0 | OPEN | Québec/Canada, AML/KYC, recours — Confirmation écrite officielle de l'éligibilité aux quatre étapes et clarification indépendante applicable au modèle simulé. Aucune conclusion juridique déduite d'une liste. |
| G03 | P0 | OPEN | Refund et rétractation — Clause datée réconciliant refund premier payout (base réellement payée, remise et éligibilité) et rétractation, conditions ordre/fill, procédure et montant. |
| G04 | P0 | OPEN | Activation, inactivité, résiliation, modifications — Règles versionnées et exemples conciliant 30/90 jours, 8 % et autres formulations, événement qualifiant, réactivation, pouvoirs discrétionnaires et modifications. |
| G05 | P0 | OPEN | Payout et recalcul intraday — Contrat et exemples de payout net, seuil, plafonds, fuseau, surplus, arrondi, retrait intégral et recalcul du floor le jour même. |
| G06 | P0 | OPEN | Pratiques interdites, limites et sanctions — Seuils/exemples opposables du risque corrélé, notionnel, levier, conduite, sanctions et procédure de revue d'erreur/breach/refus. |
| G07 | P1 | OPEN | Coûts, fills, données et précision OWNIT — Pages/écrans datés, tailles minimum/step/max, maintenance, règles fill et coût/funding/FX/arrondi, règles de données puis rapprochement OWNIT/externe autorisé. |
| G08 | P1 | OPEN | Checkout et prix final — Récapitulatif expurgé sans achat ni signature, devise, frais, taxes, éligibilité et expiration de l'offre, conditions applicables. |
| G09 | P0 | OPEN | Sécurité et solvabilité — Audit indépendant, gouvernance/upgrade/garde/flux et preuves de capacité de paiement, ou risque résiduel soumis explicitement à décision ; pas de preuve inférée des TX. |

## Revue DQ0 — droits Hyperliquid
| Gate | État V17 | Preuve et limite |
|---|---|---|
| DQ0-R01 | OPEN | Texte actuel et autorité de licence — S44 V17 page sans texte lisible ; H01 accusé seul |
| DQ0-R02 | UNVERIFIED | Territoire Québec/Canada et lieu/IP réel d'accès — H01 accusé seul ; host UNASSIGNED |
| DQ0-R03 | DOC_SUPPORTED_ONLY | Lecture seule historique et recherche — S39 reconsultée V17 : possibilité technique d'enregistrer des historiques via API ; aucune licence explicite portée privée |
| DQ0-R04 | RIGHTS_UNVERIFIED | Projection et normalisation — S39 technique ; H01 accusé ; V16 synthétique |
| DQ0-R05 | RIGHTS_UNVERIFIED | Conservation, compression, sauvegarde et purge — S39 accès historique ne définit pas la durée de stockage ni les droits ; 7j/30j seulement hypothèses |
| DQ0-R06 | RIGHTS_UNVERIFIED | Dérivés statistiques et usage privé/pro — H01 accusé ; V16 moyenne synthétique illustrative |
| DQ0-R07 | RIGHTS_UNVERIFIED | Transfert entre hôtes et consommation Trading Lab — H01 accusé ; contrat candidat ; export_allowed=false |
| DQ0-R08 | OPEN | Publication, redistribution, termes évolutifs — S44 illisible ; H01 accusé ; interdiction projet maintenue |
| DQ0-R09 | DOC_SUPPORTED_CAPACITY_NOT_RUN | Quotas, capacité et horloge — S38 reconsultée V17 : REST 1200 poids/min/IP, maximal 10 connexions WS ; pas de test marché |

R01–R32 est la matrice mécanique OWNIT ; DQ0-R01–DQ0-R09 concerne les droits source. Voir [gaps](04_REMAINING_GAPS.md), [V9](18_V9_DQ0_RIGHTS_SUBMISSION.md) et [suivi](07_DUE_DILIGENCE_FOLLOWUP.md). Les 18 lignes sont ouvertes mais plusieurs ont de la documentation technique partielle. Priorités P0/P1 historiques préservées.

## Sources de recontrôle public
- [S39 — Historical data](https://hyperliquid.gitbook.io/hyperliquid-docs/historical-data), accessible V17 : possibilité technique documentée, pas de portée de licence/rétention qualifiée.
- [S38 — Rate limits](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits), accessible V17 : limites publiées, aucune mesure de capacité.
- [S44 — Terms](https://app.hyperliquid.xyz/terms), page sans contenu textuel lisible dans la consultation V17.
- [S17 Terms](https://docs.ownit.xyz/appendix/terms-of-use), [S18 Rulebook](https://docs.ownit.xyz/resources/rulebook), [S30 index](https://docs.ownit.xyz/llms.txt), [transition funded](https://docs.ownit.xyz/trading/funding) : accès non rétabli via recontrôle documentaire V17 ; ne pas présenter ces textes comme nouvellement relus.
- Supports : vérification privée ciblée, seuls états et heures déjà documentés, sans données personnelles.

## 14_HYPOTHESIS / 15_REMAINING_GAP
- Le nom de contrat candidat `market_cost_evidence.v0` est une proposition d'identifiant, pas un contrat inscrit. Le 0.3 V16 reste une enveloppe documentaire synthétique non approuvée. Les règles d'authenticité, de migration, de cutoff indépendant et de journalisation sont proposées dans la fiche, pas testées en production.
- DQ0 ne signifie pas licence ; H01/D01 accusés ne valent pas accord. Les permissions, conditions locales, contrat funded, payout/sécurité, coûts et checkout restent à qualifier.
- Choix de compte, stratégie, paramètres de risque, machine, capacité, rétention réelle, attache, endpoints et seuils qualité non validés. 99 %/99,5 % restent des hypothèses distinctes ; ne pas choisir un seuil par défaut en V17.

## 16_TODO / 17_RESUME_POINT — STOP itérations sans preuve
Décision V17 documentaire terminée ; **child OPEN/BLOCKED, pause WAIT_EVIDENCE_OR_EXPLICIT_DESIGN_DECISION**. Pas de V18 lancée automatiquement. Même enfant et branche parent.
1. Une réponse de fond H01/D01, une pièce primaire indépendante autorisée ou une décision explicite de conception déclenche reprise ciblée, après relecture parent. Un accusé, le temps écoulé ou une demande générique de répétition sans nouvelle preuve/décision ne lève aucun gate.
2. En cas de décision de conception seule, enregistrer OUI/NON sur la fiche ; ne pas activer, attacher ni écrire dans Data Center. Les droits, la machine, les tests réels et la validation de gouvernance restent des gates séparés.
3. Si nouvelle preuve contractuelle : vérifier date/version/entité/portée, mapper par gate, documenter la contradiction ou limite, puis reclasser pour décision explicite. D02 demeure reportée sauf instruction distincte. Refus/droit incompatible : STOP_SOURCE ; pas de fournisseur alternatif sans choix explicite.
4. Aucune relance automatique, tâche planifiée, achat, signature, stockage réel, export, réseau marché, backtest, déploiement, runtime, PR, merge, nouveau GO ou modification MPP/registry/index global.

## 18_TO_DOCUMENT / 19_TO_REMEMBER
État V17 et registre 18 gates, décision en attente, provenance V16 et mécanisme de pause/reprise. Aucune autorisation juridique, financière ou runtime accordée.
