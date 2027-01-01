---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_PAYOUT_EVIDENCE
doc_type: evidence_register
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

# Paiements — vérification sur Solana

Date de consultation : 31 décembre 2026. Univers : neuf transferts référencés par [Fundedlytics](https://fundedlytics.com/firms/ownit/payouts), tiers avec liens affiliés. Vérification unitaire sur Solscan : statut réussi/finalisé, USDC, programme marqué OWNIT. Ce n'est pas une exploration exhaustive des flux du protocole ni un audit comptable.

| Date UTC | USDC attribués | Preuve publique | Statut |
|---|---:|---|---|
| 2026-12-24 | 181.51 | [TX01](https://solscan.io/tx/Fz55VQdmAeWsKdqqzM8pSjfPgZuGAhkDhCeQgpRKRiSgfqSev7fjvccP5JLDamekZ2KBgD5EZNPDKHbWxjf4Awu) | Succès / finalized |
| 2026-12-23 | 399.69 | [TX02](https://solscan.io/tx/4nSBT6SzrL9QrnxhyXvw87Mfo3qdag3W3J6fxrbU36yXP3k7MPXrVNauXuDj1Hz83VxUbHHzLAZn6TCXRfFebzhR) | Succès / finalized |
| 2026-12-22 | 2017.79 | [TX03](https://solscan.io/tx/3CLWJuMi2bxe7mAHBhcD9A6Vt3xmjQW8mSD8y5wr6TPzSD4mQZRqV1VUMtkgVWshToLgNKMjevbk35rCX9cbqaq8) | Succès / finalized |
| 2026-12-21 | 140.59 | [TX04](https://solscan.io/tx/64SdeRnPZ98CBke88T5XnEZtiy11mSnXLq6eKnSwX8uuuTB2HgTFuF8RnYLuJcaAuXridhye9pK4Z3bHZtdTs7RH) | Succès / finalized |
| 2026-12-21 | 762.88 | [TX05](https://solscan.io/tx/5AFAarAz2H1iSSxwtiEZSm2szuTtbCrjN2vdmWBsHBGBNBr45JQMGTwVVcUG8PhKokNLUmDzcG5CSNE5qRrKvAfb) | Succès / finalized |
| 2026-12-20 | 18.04 | [TX06](https://solscan.io/tx/5LCabFejo6ARMb2ijjcvEg3nVWHABbC8qQRnbE65VRze4q6voDRjGJsE7fBBGM5HwaabrHpnNm2Lgnt5PNetfvAF) | Succès / finalized |
| 2026-12-20 | 2753.89 | [TX07](https://solscan.io/tx/mRZkNWgddPXbUQ9tXTYtaUsU3DJqYXJqhCWLP934vE7hntBVdj9e5YULxBv5Li8EzqgLEJMcuu25iT1Qg3jqCXF) | Succès / finalized |
| 2026-12-10 | 102.36 | [TX08](https://solscan.io/tx/QZ8aw1aiTgMsosD9UTgtvPcY2c8PPgnTymzvV7D4z6P2LQdDJUHAQUGc8AVcr3YXuw8yXVGAoDxnnB6LGWrFZki) | Succès / finalized |
| 2026-12-07 | 257.32 | [TX09](https://solscan.io/tx/3MAURSKbQuM8jyu5H2YSrbZgMD5aBFYqjvS6Bx6pesN9KrNZXgXm9jzeN73XAXpAgu7iE4axXwUr9LuuPc72RfZR) | Succès / finalized |
| Total | 6634.07 | 9 transactions | Vérifié dans cet échantillon |

- Les deux transferts du 21 décembre attribués à TX05 (691,63 + 71,25) sont agrégés selon le solde net ; ne pas sommer les instructions intermédiaires. Le transfert TX07 de 2 753,89 est vérifié par variation nette de solde. 
- Programme commun [OWNIT](https://solscan.io/account/ownitRR2j8bSNAXdgsMFSzjCe2g1V5ECDHg6ZmkYY2E), exécutable et upgradable. L'étiquette Solscan ne garantit pas l'identité juridique de l'opérateur, ni code audité, ni réserves.
- Le relevé tiers indique 5 destinataires, dont un concentre environ 71,9 % ; montant max 2 753,89 ; historique très court du 7 au 24 décembre. Aucun identifiant de portefeuille individuel copié.
- Un montant net de 18,04 USDC est observé alors qu'un minimum de 20 USD est rapporté par le tiers. Il est possible que le minimum se réfère au brut, mais aucune preuve contractuelle de cette interprétation.
- [Health](https://fundedlytics.com/firms/ownit/health) : couverture partielle et échantillons insuffisants pour certaines notes ; ne pas utiliser comme note de solvabilité. Pas d'audit de financement des transferts ou des entrées de frais, trésorerie, réserves, dettes, remboursements, refus, KYC, demande de paiement originale et contrat applicable. Les transactions prouvent des transferts, non leur motif économique ni les droits ou la probabilité de paiement de futurs traders.

## Actualisation documentaire V22 D04
S07 reconsultée : même échantillon, aucun nouveau payout affiché ; aucune nouvelle vérification unitaire des neuf TX historiques. S60–S65 : programme, ProgramData, autorité, deux transactions historiques d'upgrade et de rotation, build non vérifié. Ces deux TX ne sont pas des payouts et ne modifient pas l'échantillon. S66–S68 registre primaire/actes ; aucune preuve de réserves ou engagements. G09 P0 OPEN. [V22](45_V22_D04_INDEPENDENT_SECURITY_AUDIT.md), [état JSON](46_V22_D04_EVIDENCE_STATE.json).
