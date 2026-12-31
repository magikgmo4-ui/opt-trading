---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_DQ0_V10_CHANNEL_VERIFICATION
doc_type: audit_data_rights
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/18_V9_DQ0_RIGHTS_SUBMISSION.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md
---

# V10 — H01 : vérification du formulaire et orientation juridique

> **État V16 prioritaire :** snapshot historique conservé ; ne pas exécuter les anciens points de reprise ni demander un nouvel envoi H01. H01_EMAIL/D01 ACK_VERIFIED, formulaire wallet non soumis, Student CLOSED_FINAL, DQ0 HOLD et attache HOLD. Reprendre [NEXT](NEXT.md), [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md).

31 décembre 2026 (Montréal). Reprise du commit b739682fa9d3c20c1a119518c9410687e7cce805, parent révision 11. **DQ0 OPEN_PARTIAL_DOC / HOLD**. Aucun appel API de marché, collecte, stockage réel, déploiement, création de compte, wallet, achat ni signature. GO audit seul actif.

## 13_ESTABLISHED — observation directe
Le formulaire [Hyperliquid Zendesk](https://hyperliquid.zendesk.com/hc/en-us/requests/new) a été ouvert lors de la reprise interactive, la vérification humaine Cloudflare franchie (PASS). Le formulaire affiché le 31-12-2026 indique les champs obligatoires par astérisque : Your email address*, Wallet address*, Description*. Discord username et Subject sont affichés sans astérisque. Ce constat visuel est S52 ; aucun champ saisi, aucun identifiant de portefeuille transmis, aucune soumission via formulaire, aucun ticket créé via ce formulaire. Le champ wallet est incompatible avec le périmètre H01 et l'autorisation conditionnelle V9. **H01_ZENDESK_FORM = BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED**. Ne pas injecter d'adresse fictive, créer de portefeuille, réutiliser un portefeuille personnel ni chercher à contourner ce champ. La résolution du CAPTCHA n'est pas un droit d'accès au flux de marché.

## 11_KEY_DECISIONS — canal alternatif
- S50 [guide officiel](https://hyperliquid.gitbook.io/hyperliquid-docs/support), relu le 31-12-2026, oriente vers le formulaire ou ticket Discord et lie l'application Google Play officielle. S49 sépare les questions techniques API (Discord #api-traders).
- S53 [fiche officielle Google Play](https://play.google.com/store/apps/details?id=xyz.hyperliquid.app) recoupée depuis S50 (même identifiant application xyz.hyperliquid.app) publie l'adresse de support **support@hyperliquid.zendesk.com** sous App support. L'adresse développeur distincte support@hl.xyz n'est pas retenue. Cette fiche n'établit ni compétence juridique, ni réception des demandes sans wallet, ni licence, ni entité contractante de l'API.
- Option choisie : une demande d'orientation juridique privée auprès de l'adresse de support publiquement listée, sans wallet, sans compte, sans détails privés hors Québec/Canada et métadonnées normales du courriel. Ne pas poser de question de dépannage API, ni demander dérogation/contournement. Si le destinataire demande un wallet, un compte, KYC, paiement, acceptation de Terms ou renvoie au formulaire obligatoire, arrêter ; demander un canal légal documenté. Aucun message Discord ou DM. L'accord du formulaire V9 ne couvre pas automatiquement un courriel ; autorisation distincte demandée.
- S54 [AMF — Acheter ou vendre des cryptos](https://lautorite.qc.ca/grand-public/investissements/les-cryptos/acheter-ou-vendre-des-cryptos) et [ACVM — autoréglementation des plateformes](https://www.securities-administrators.ca/crypto-platforms-regulation-and-enforcement-actions/) : contexte de prudence et inscription pour la négociation. Aucun avis spécifique à l'usage lecture seule Hyperliquid établi par cette recherche. Ne pas inférer statut autorisé ou interdit du projet de recherche. D02 OWNIT reste séparé et reporté.

## H01 — demande alternative (courriel direct, pas formulaire)
**PREPARED_NOT_SENT / AUTHORIZATION_REQUIRED** — La demande adaptée est préparée et l'autorisation spécifique pour le courriel a été sollicitée ; aucun courriel envoyé ni preuve de réception. L'accord V9 concernait le formulaire seulement.

Destinataire public : support@hyperliquid.zendesk.com
Objet : Routing request — public market data use and retention permissions

Hello,

I am contacting this publicly listed support email because the request form asks for a wallet address. My question concerns a private, read-only research project, not a trading account or technical support issue. I am based in Quebec, Canada, and do not use a wallet or an account for this project.

Could you please direct me to the official entity or channel responsible for legal permissions and licensing of direct read-only public REST/WebSocket market data?

I would like to identify the current dated terms applicable to:
- access from Quebec, Canada, and a server in a confirmed permitted jurisdiction;
- collection and normalization of public BTC, ETH and SOL perpetual market data, excluding user addresses and hashes;
- private local retention of observations for seven days and non-identifying aggregated statistics for thirty days, including any backup and deletion conditions;
- internal research use and transfer of derived non-identifying statistics among privately controlled machines;
- attribution, limitations, redistribution restrictions, and changes to applicable terms.

No order execution, account or wallet access, personal/account data collection, commercial or public redistribution, or paid archive access is planned. No API collection will begin until the relevant permissions have been verified.

If this is outside your support scope, please point me to the appropriate official legal or licensing channel. I am not requesting any exception to territorial or contractual restrictions.

Thank you.

Aucun identifiant de message/expéditeur, email privé, adresse personnelle, données financières, secret ou fichier joint conservé dans Git. Aucun achat ni engagement financier. Pas de relance automatique ; consulter le fil par objet. Une acceptation d'envoi ou un accusé de réception ne valide pas les droits. Le statut du formulaire reste BLOCKED_REQUIRED_WALLET, même si la demande par email est envoyée.

## 15_REMAINING_GAP
Les neuf points DQ0-R01–R09 de V9 sont inchangés ; aucune clause/version/contrepartie nouvelle ni confirmation de conservation, transfert, territoire, normalisation ou dérivés. DQ0 ne ferme aucun G01–G09. D01 recontrôlé via fil support OWNIT : accusé uniquement, pas de réponse de fond. D02 AMF non complète/reportée ; D03/D04 sans preuve nouvelle. Trading Lab sélection fonctionnelle, MPP/attache structurelle/contrat consommateur HOLD ; Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN. Aucune implémentation L1–L5. Pas de playbook ni backtest.

## 17_RESUME_POINT
Obtenir l'autorisation spécifique d'envoyer une seule demande d'orientation au support publié ; si accord, effectuer l'envoi et vérifier la réponse par objet, sinon conserver HOLD sans envoi. Obtenir conditions actuelles datées et applicables, qualifier droits/territoire et périmètre, conserver disposition fail closed. Réévaluer R01–R09 seulement sur preuve. Poursuivre audit D01–D04/G01–G09 ; NO GO achat / HOLD playbook. Aucun nouveau GO.
