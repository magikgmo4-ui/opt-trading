---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V17_CONTRACT_DECISION_CARD
doc_type: decision_card
repo: opt-trading
project: opt-trading
go_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01
status: closed
lifecycle_stage: continuity
surface: chantier
source_kind: canonical
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/30_V17_EVIDENCE_GATE_REVIEW.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/31_V17_GATE_REGISTER.json
---

# Fiche de décision V17 — concevoir un contrat evidence-only séparé

> **État V18 prioritaire :** Décision opérateur « Option b » reçue et consignée V18 : B_DESIGN_ONLY_APPROVED. Ce document est la fiche historique de soumission ; aucune approbation du contrat formel, de l'identifiant définitif, de l'attache, des droits ou du runtime. Voir [V18](33_V18_EVIDENCE_CONTRACT_DESIGN.md) et [décision](37_V18_DECISION_STATE.json).

## 3_INITIAL_NEED / 6_FINAL_TARGET
Permettre ultérieurement à Trading Lab d'étudier coûts et qualité d'un proxy marché, sans données OWNIT reconstruites, sans simuler un prix absent, et sans coupler le laboratoire à un producteur. V16 a montré l'incompatibilité de ses summaries avec market_metrics.v1 et le rejet des anciens schémas. Cette fiche soumet un **choix de conception sur papier uniquement** ; aucune activation.

## 13_ESTABLISHED
- Data Center possède un registre statique producteur/consommateur et une architecture de vues neutres. Trading Lab consomme déjà le contrat market_metrics.v1 full_history via perf_engine__replay_context ; ce contrat demande notamment metrics.price et providers spécifiques, incompatibles avec les summaries de preuve. Voir [V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md), référence de sources du dépôt épinglée.
- Aucun contrat OWNIT/Hyperliquid evidence-only ni autorisation de conservation établi dans le périmètre relu. V16 0.3 est synthétique (HOLD, export_allowed=false). Contrat réel non approuvé, DQ0 HOLD, aucun host.
- Les 18 gates Gxx/DQ0-Rxx sont non levés.

## 9_SELECTED_SOLUTION — proposition, non validée
| Option | Description | Avis |
|---|---|---|
| A | Conserver le chantier en recherche documentaire isolée, sans contrat cible approuvé. | Sûr ; attente de preuves, aucune dette produit. |
| B | **Préparer une classe séparée `market_cost_evidence.v0`** (identifiant de travail), Data Center steward du contrat producteur/consommateur, Trading Lab consommateur read-only evidence-only ; 0.3 uniquement référence synthétique. | **Recommandée pour conception seulement** ; inscription/migration/attache à approuver séparément après droits. |
| C | Changer market_metrics.v1 ou envoyer directement les summaries vers perf.db. | Rejetée : rupture de sémantique/compatibilité et couplage non autorisé. |

L'option B ne constitue ni un choix de fournisseur irréversible ni une autorisation de collecte. Le nom final et sa version seront arbitrés en gouvernance, sous réserve des droits et d'un GO explicitement ouvert. En absence de réponse : A reste l'état effectif.

## 10_SELECTED_SETUP — architecture cible conditionnelle
```text
source externe autorisée (pas OWNIT)
   -> projection non personnelle -> validation intégrité / provenance / cutoff
   -> Data Center : contrat evidence-only distinct + vue neutre (candidat)
   -> Trading Lab : lecture seule, recherche de coûts/qualité, sans trading
```
Aucun chemin de production créé. Aucun passage direct au reader market_metrics.v1, aucun prix substitué à un spread, aucun write perf.db. Aucune donnée brute/privée, export public, stockage ou transfert tant que DQ0 et décisions distinctes non validés.

### Répartition des rôles (proposition)
| Rôle | Responsabilité proposée | Gate séparé |
|---|---|---|
| Parent OWNIT / opérateur | Arbitrer conception, périmètre, risque, licence, achats et reprise | Approbation opérateur explicite |
| Steward Data Center | Nommage, schema contract, normalisation, vues neutres, migration, politique de rétention/ACL | Contrat et governance approuvés, DQ0, tests, allocation |
| Producteur futur | Projection minimale, horloge/cutoff, qualité, provenance, preuve brute autorisée | Source/territoire/collecte/stockage autorisés |
| Trading Lab | Lire exclusivement la vue evidence-only, refuser absence de preuves/versions, réutiliser uniquement spreads et qualité si autorisés | Contrat consumer, read-only et compatibilité prouvés |
| Opérations | Attribution machine, capacité, quotas, egress, isolation et contrôle de rétention | Host UNASSIGNED ; capacité NOT_RUN |
| Revue conformité/gates | Vérifier termes, droits, limitations, conditions funded ; conserver preuves expurgées | DQ0-Rxx et Gxx |

### Migration / versioning et provenance
| Matériel d'entrée | Décision proposée |
|---|---|
| 0.1 V14 | ARCHIVE_ONLY : aucune migration automatique. Dataset bytes, provenance, identités/observations et cutoff indépendant absents. |
| 0.2 V15 | ARCHIVE_ONLY : présence d'un digest syntaxique et de compteurs ne démontre pas leurs valeurs, ni un cutoff indépendant. Reconstituer uniquement à partir de pièces d'origine autorisées ; sinon NON_MIGRATABLE. |
| 0.3 V16 | SYNTHETIC_REFERENCE_ONLY : peut servir de fixture, jamais de donnée réelle ni preuve externe. |
| Futur format réel | NEW_CONTRACT_REQUIRED : après droits/autorisation ; format/version explicitement acceptés et testés, record id stable, source et mode d'acquisition, fenêtre et timestamps, cutoff externe à l'ensemble, digest sur octets et identité de preuve, transformations dérivées versionnées. |

Règles fail-closed proposées : refuser version inconnue, ID/empreinte absents, incohérence des métadonnées, doublon, observation future, données non autorisées, absence de provenance ou perte de la chaîne d'acquisition ; pas de fabrication de données. Un SHA-256 seul ne prouve pas l'authenticité de la source. La preuve doit documenter origine, instant de réception/horloge, règle de sérialisation, identifiant de la preuve, transformations et responsable de revue ; ne pas présumer que le fournisseur signe les datasets. La durée de conservation et le cutoff opérationnel restent à qualifier et ne sont pas fixés ici. Ne pas promouvoir une fixture en production en changeant synthetic ou rights/export flags. Versions historiques originales restent figées.

### Contrôle et conditions de passage (non exécutés)
1. Validation écrite du principe de conception B ou décision A, sans promotion de produit.
2. DQ0 : vérifier autorité, territoire, collecte, conservation, dérivés, transfert et restrictions ; si refus ou droits incompatibles, STOP_SOURCE et arbitrage opérateur. Pas de contournement ni changement automatique de source.
3. Data Center / Trading Lab : identifier classe et propriétaire définitifs, ADR formel, mapping/versioning, validation par revue, preuve de compatibilité producer/consumer, autorisation structurelle et mise à jour distincte des MPP/registry si nécessaire.
4. GO d'implémentation, machine distincte, capacité/quotas/horloge/egress, politique de purge et tests hors ligne approuvés. Lancement réseau/stockage seulement si gates et autorisation opérationnelle explicites.
5. Autorisation distincte du backtest/playbook en fonction des G01–G09 ; achat reste NO GO sans validation financière, contractuelle et de risque.

## 11_KEY_DECISIONS — décision reçue V18
```yaml
design_decision: B_DESIGN_ONLY_APPROVED
recommended: B_DESIGN_ONLY
effective_design: B_DESIGN_ONLY
operational_state: HOLD
candidate_contract: market_cost_evidence.v0
candidate_schema_reference: "0.3 (synthetic only)"
structural_role: GO_PARENT
attachment: HOLD
producer_consumer_registry: UNCHANGED
host: UNASSIGNED
dq0: HOLD
purchase: NO_GO
```

**Décision :** B choisie par l'opérateur (conception documentaire seulement). Aucun gate levé ni contrat MPP réel approuvé.

## 17_RESUME_POINT
Décision enregistrée dans [V18](33_V18_EVIDENCE_CONTRACT_DESIGN.md). NEXT_GO : WAIT_EVIDENCE_OR_EXPLICIT_FORMAL_GOVERNANCE_REVIEW — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V18 livrée, aucun V19 automatique. Direction B uniquement ; aucune mise en œuvre opérationnelle.
