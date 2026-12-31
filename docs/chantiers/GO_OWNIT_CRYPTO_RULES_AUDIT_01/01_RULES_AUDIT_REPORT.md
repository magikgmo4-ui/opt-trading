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
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/00_INITIAL_PROJECT_DOC.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/01_RULES_AUDIT_REPORT.md
---

# Audit OWNIT — rapport V2.0 (audit public + preuves in-app)

31 décembre 2026 (Montréal). **Audit public exécuté ; règles d'évaluation principales confirmées dans l'app (S16) ; validation contractuelle et funded encore bloquées. NO GO achat.**
Lire [preuves in-app](05_APP_EVALUATION_EVIDENCE.md), [registre des sources](03_SOURCE_REGISTER.md), [preuves Solana](02_PAYOUT_EVIDENCE.md), [gaps et gate](04_REMAINING_GAPS.md). La source de vérité pour le contrat sera la version acceptée lors de l’achat, datée, avec les règles applicables aux deux phases.

## 13_ESTABLISHED — identité et fiabilité
- Publication d'immatriculation tchèque : OWNIT.XYZ s.r.o., IČO 29804892, immatriculée le 20 juillet 2026 à Prague ; capital statutaire 10 000 CZK ; FTMO Invest s.r.o. associé à 100 % à la constitution. Copie du registre consultée en décembre cohérente. [S01–S02] Cela ne prouve ni la contrepartie du contrat app, ni une garantie FTMO, ni la solvabilité, ni la réglementation applicable.
- La capture app fournie annonce une évaluation simulée, un objectif 10 %, limites 3 %/8 %, absence de délai et de jours minimum, frais dès 49 USD, jusqu'à 90 % de partage et remboursement au premier payout. Il s'agit d'annonces, pas d'un contrat vérifié. [S03]
- Neuf transactions de paiement publiées par Fundedlytics retrouvées sur Solscan : réussies/finalisées et programme OWNIT commun, 6 634,07 USDC nets des transferts attribués, cinq destinataires selon le relevé, 7–24 décembre. Aucun paiement futur garanti. [S07–S09]
- Le programme est exécutable et upgradable : identifier et vérifier code/audit, autorité d'upgrade et flux de garde avant de conclure à une sécurité. [S09]

- Six nouvelles captures utilisateur : règles détaillées d'évaluation (cible sur balance, limite journalière calculée sur balance au reset et contrôlée sur equity, limite globale statique, consistance 50 % et effet non éliminatoire) ; offre 10K one-step à 47,50 $ au lieu de 95 $, 50 % sur première évaluation, règles identiques sur les tailles. [S16] Montant final, contrat et refund effectif non confirmés.

## Matrice évaluation / funded
Légende : APP_CONFIRMED = règle lue directement dans les écrans fournis, sans assimilation à un contrat signé ; ANNOUNCED = publicité ou compte social, non contractuel ; SECONDARY = tiers, à confirmer ; CONFLICT = divergence ; UNKNOWN = absence de preuve ; CONFIRMED = fait vérifié de portée limitée. Aucun paramètre de compte n'est qualifié de contractuellement confirmé.

| ID | Règle | Évaluation | Funded | Preuve | Critique / contrôle |
|---|---|---|---|---|---|
| R01 | Nature | simulée | financé simulé rapporté | ANNOUNCED / SECONDARY S03,S05,S06 | contrat et droit à récompense |
| R02 | Objectif | +10 % du solde initial, balance (trades clôturés) | pas d'objectif rapporté | APP_CONFIRMED S16 E03 / SECONDARY S06 | autres gates dont best day ; frais précis à vérifier |
| R03 | Durée max | aucune date limite | inconnue | APP_CONFIRMED S16 E02–03 / UNKNOWN | inactivité/expiration distinctes |
| R04 | Jours minimum | aucun annoncé | inconnu | ANNOUNCED / UNKNOWN S03 | distinction jours et payout |
| R05 | Daily loss plafond | 3 % de la balance début jour, contrôle equity | 3 % rapporté | APP_CONFIRMED S16 E04 / SECONDARY S06 | périmètre funded et détails d'exécution |
| R06 | Daily reset | 00:00 UTC ; balance au reset | à confirmer | APP_CONFIRMED S16 E04 / UNKNOWN | équivalent 19 h EST/20 h EDT Montréal |
| R07 | PnL latent | contrôle des pertes sur equity ; latent inclus (conflit secondaire résolu pour évaluation) | inconnu | APP_CONFIRMED S16 E02,E04 / UNKNOWN | frais/funding et traitement funded à confirmer |
| R08 | Daily loss référence | floor 0,97 × balance à 00:00 UTC, vérifié sur equity jusqu'au reset suivant | inconnu | APP_CONFIRMED S16 E04 / UNKNOWN | position ouverte au reset, frais, arrondis, seuil exact |
| R09 | Frais/funding dans DD | inconnu | inconnu | UNKNOWN | traiter comme pertes en simulation |
| R10 | Max loss plafond | 8 % du solde initial, contrôle equity | 8 % rapporté | APP_CONFIRMED S16 E02,E05 / SECONDARY S06 | règle funded à confirmer |
| R11 | Max loss type | statique : 0,92 × balance initiale, fixé à l'achat, jamais trailing | statique rapporté ; après retrait inconnu | APP_CONFIRMED S16 E05 / SECONDARY S05,S06 | ajustements après payout inconnus |
| R12 | Seuil exact | égalité vs franchissement, liquidation inconnus | inconnu | UNKNOWN | ne jamais approcher seuil |
| R13 | Best day | meilleur jour / somme des jours positifs ≤ 50 %, gate claiming funded, jamais breach | gate payout affiché ; fenêtre et reset inconnus | APP_CONFIRMED S16 E06 (portée explicite) | période et définition du PnL quotidien, reset après payout |
| R14 | Profit split | pas de paiement des gains d'évaluation rapporté | jusqu'à 90 % | ANNOUNCED / SECONDARY S03,S06 | taux exact et base nette |
| R15 | Retrait minimum | N/A | 20 USD rapporté | SECONDARY S06 | gross/net ; un transfert net 18,04 observé |
| R16 | Délai payout | N/A | rapide annoncé ; aucun SLA vérifié | SECONDARY S06 | contrôle, refus, litige |
| R17 | Plafond payout | N/A | 10K beta rapporté | SECONDARY S05 | par retrait/compte/période |
| R18 | Remboursement challenge | 100 % au premier payout affiché | conditions exactes et base remisée à vérifier | APP_CONFIRMED S16 E01–02 / SECONDARY S06 | frais effectivement remboursés, exceptions, paiement réel |
| R19 | Positions au retrait | N/A | positions closes rapporté | SECONDARY S06 | ajustement balance/DD |
| R20 | Nombre comptes | un compte actif beta rapporté | inconnu | SECONDARY S05 | limites, hedging intercomptes |
| R21 | News / overnight / weekend | autorisés selon tiers | confirmation requise | SECONDARY S06 | marché, gap, reset |
| R22 | Copy/hedge | restrictions rapportées | confirmation requise | SECONDARY S06 | stratégies interdites, comptes corrélés |
| R23 | Bots / API | autorisation rapportée | confirmation requise | SECONDARY S06 | pas d'automatisation dans le parent |
| R24 | Marchés | 98 perps rapportés, dont BTC/ETH/SOL | confirmation requise | SECONDARY S06 | symboles actifs et disponibilité |
| R25 | Levier | BTC/ETH 5x ; autres crypto 2x rapportés | confirmation requise | SECONDARY S06 | levier par marché / marge / liquidation |
| R26 | Commission | BTC/ETH 0,03 % par côté rapportés | confirmation requise | SECONDARY S06 | coût spread, funding, slippage, arrondis |
| R27 | Flux d'exécution | carnet Hyperliquid rapporté ; simulation | confirmation requise | SECONDARY S06 | prix mark/index, stops, latence, liquidité |
| R28 | KYC/AML | modalités inconnues | modalités inconnues | UNKNOWN | identité, résidence, refus |
| R29 | Québec/Canada | non vérifié | non vérifié | UNKNOWN S11–S13 | confirmation écrite et qualification réglementaire |
| R30 | Contrat/recours | inaccessible lors de l'audit | inaccessible | UNKNOWN S10 | contrepartie, juridiction, modification, plainte |
| R31 | Inactivité et résiliation | inconnu | inconnu | UNKNOWN | délai, fermeture, confiscation de récompense |
| R32 | Paiements | N/A | neuf transferts attribués vérifiés sur chaîne | CONFIRMED S07–S09 | ne prouve pas contrat, solvabilité ou fonds disponibles |

## Modèles de contrôle fondés sur les preuves in-app S16
Sur un compte 10 000 : cible balance 11 000, plancher total fixe 9 200, day floor 0,97 × balance au reset UTC. Pour une ouverture journée à 10 400, plancher journalier 10 088 (et non 10 100) ; à 9 400, daily 9 118 mais max loss fixe 9 200 reste contraignant. La formule de référence a été confirmée in-app. Le contrôle des pertes utilise equity, l'objectif utilise balance. Ces modèles ne tranchent pas frais, funding, arrondis, égalité ni règles funded. Exemple : à 10K, PnL fermé -150 et latent -160 donne equity 9 690, en dessous du plancher de 9 700, avant autres coûts.
Best day : meilleur jour / somme des jours positifs ≤ 50 %. Gains +600/+200/+200 : 60 % ; obtenir 1 200 de jours positifs avec meilleur jour inchangé donne 50 %. Dépasser le ratio n'élimine pas le compte, mais empêche de réclamer funded ou payout. Jours négatifs exclus du dénominateur. Le périmètre temporel, les frais et le reset du ratio funded restent à confirmer.
Voir [cas chiffrés et preuves](05_APP_EVALUATION_EVIDENCE.md).

## 14_HYPOTHESIS — détails non vérifiés
Si 10K, profit gross 1K et retrait 300 : vérifier si compte débité brut, net, ou autre ; recalcul de marge avant tout retrait. Aucune déduction contractuelle sans preuve. Paramètres de risque internes du parent restent à tester ; pas de décision choix compte, trading ni achat.

## Tarifs et offre première évaluation — prix indicatifs [S06,S14,S16]
| Taille simulée | Frais rapportés ou affichés | Offre 50 % théorique sauf 10K | Objectif 10 % | Daily 3 % nominal | Max 8 % nominal |
|---:|---:|---:|---:|---:|---:|
| 5 000 | 49 | 24,50 | 500 | 150 | 400 |
| 10 000 | 95 (app) | 47,50 (app) | 1 000 | 300 | 800 |
| 25 000 | 239 | 119,50 | 2 500 | 750 | 2 000 |
| 50 000 | 449 | 224,50 | 5 000 | 1 500 | 4 000 |
| 100 000 | 749 | 374,50 | 10 000 | 3 000 | 8 000 |

Promotion première évaluation Seeker annoncée les 28–30 décembre ; S16 E01 confirme l'affichage du 10K one-step à 47,50 $ au lieu de 95 $ (50 % première évaluation). Attribution exclusive Seeker, expiration, autres tailles éligibles, devise exacte et total à vérifier au checkout. Les règles affichées sont identiques pour toutes les tailles, pas nécessairement les tarifs ou remises. Pas de renouvellement implicite, prix en USD non garanti, fiscalité/FX/frais à vérifier. Frais potentiellement perdus intégralement. Aucun choix 5K/10K arrêté.

## Marchés et exécution
Crypto 24/7 rapporté, non-crypto selon horaires ; autres produits rapportés (indices, actions, FX, XAU, pétrole). Levier 5x BTC/ETH et or/pétrole, 2x autres cryptos dont SOL ; frais XAU/EURUSD 0,007 % par côté rapportés. Ces valeurs sont des indications secondaires, non des spécifications de compte. Hyperliquid serait source de prix, pas preuve d'un ordre réel transmis au DEX. Les données du backtest devront reproduire symboles, prix, frais, funding, glissement et conditions spécifiques à OWNIT.

## Admissibilité et sécurité
Le registre public AMF des plateformes crypto consulté ne montre pas OWNIT ; cela ne tranche pas l'applicabilité au service simulé. Autorisation Québec, entité contractante, droits sur récompense, KYC et recours à établir. Canada non listé dans certaines restrictions rapportées ne prouve pas admissibilité. Demander confirmation écrite et se référer à l'AMF/CIRO sur qualification du service. [S11–S13]
Portefeuille dédié à faible solde si autorisé plus tard, vérifier domaine officiel, mint USDC, destinataire, montant, instructions et permissions ; refuser signature opaque et ne jamais partager seed/clé, ne pas connecter le portefeuille principal. Vérifier audit du programme, garde, pouvoir de mise à jour et retrait. [S09,S15] Aucune signature dans cet audit.

## 11_KEY_DECISIONS / 15_REMAINING_GAP
Signal positif : trace d'existence et paiements réels sur chaîne attribués. Risque majeur : contrat primaire inaccessible et statut applicable, détails funded/payout, seuils d'exécution et frais inconnus. Les formules d'évaluation et le mécanisme best day sont désormais établis in-app. Historique très récent et concentré, sans preuve de réserves.
**NO GO achat ; HOLD passage playbook ; audit ouvert, recherche publique V1 et preuves in-app V2 intégrées, validation contractuelle non acquise.** Aucun achat, trade, transfert, connexion wallet, automatisation, ni approbation du risque.
Prochaine action : [obtenir pièces et réponse support](04_REMAINING_GAPS.md), actualiser preuves, puis délibérer sur gate. Ne pas confondre preuves des transactions et garantie de rémunération.
