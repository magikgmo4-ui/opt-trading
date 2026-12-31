---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_DQ0_V9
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/12_HYPERLIQUID_DATA_RIGHTS_DQ0.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md
---

# V9 — DQ0 : qualification révisée et préparation de la demande officielle

> **État V16 prioritaire :** snapshot historique conservé ; ne pas exécuter les anciens points de reprise ni demander un nouvel envoi H01. H01_EMAIL/D01 ACK_VERIFIED, formulaire wallet non soumis, Student CLOSED_FINAL, DQ0 HOLD et attache HOLD. Reprendre [NEXT](NEXT.md), [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md).

31 décembre 2026 (Montréal). Reprise de V8 (commit 0cb1b68f82f45e3e3b8e0661e632d64a1ec85587). **OPEN_PARTIAL_DOC / HOLD**. Aucune licence explicite de données ni admissibilité territoriale établies. Aucun appel REST/WS marché, aucune acceptation de Terms, aucun achat, aucune soumission externe. Ce n'est pas un avis juridique.

## 13_ESTABLISHED — recontrôle primaire
- S39 [Historical data](https://hyperliquid.gitbook.io/hyperliquid-docs/historical-data), section Market Data, consultée le 31-12 : la documentation prévoit l'enregistrement par API d'autres historiques ; l'archive S3 est payante pour le demandeur, sans garantie de données complètes ni à jour. Indice favorable à l'usage prévu ; pas une licence générale ni un droit établi de redistribution.
- S38 [Rate limits](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits), recontrôlé : 1200 poids REST/min/IP agrégés, quotas WS et surcoûts de réponse ; limite fournisseur non assimilable à budget local ni à autorisation légale.
- S44 [Terms interface](https://app.hyperliquid.xyz/terms) : résultat page HTML sans lignes lisibles via recherche documentaire. Version, contrepartie, périmètre API directe et clauses non vérifiés. Les textes tiers/mirroirs ne sont pas retenus comme contrat officiel. Le site [Hyper Foundation](https://hyperfoundation.org/) (S51) annonce ses propres conditions ; aucun texte applicable à l'API directe identifié dans ce canal. Ne pas affirmer qu'une interdiction Ontario/US rapportée ailleurs couvre ou épargne le Québec ou l'API.
- S46 MIT concerne le SDK, non la licence des données. S48 modalités spécifiques du node ; aucune extrapolation.
- S49 [FAQ API](https://hyperliquid.gitbook.io/hyperliquid-docs/support/faq/building-on-hyperliquid/i-have-api-related-questions) : le fournisseur oriente les questions API techniques vers #api-traders sur Discord et déconseille l'ouverture de tickets pour celles-ci. S50 [guide support](https://hyperliquid.gitbook.io/hyperliquid-docs/support) confirme les canaux officiels, notamment [formulaire Zendesk](https://hyperliquid.zendesk.com/hc/en-us/requests/new), pas de pièces jointes. La page publique du formulaire est accessible comme page documentaire ; accès interactif au formulaire bloqué par une vérification humaine Cloudflare (checkbox). Aucun champ rempli, données transmises, CAPTCHA résolu, compte ou connexion créé ; éligibilité du motif juridique et modalités de soumission non vérifiées. Discord communautaire ne constitue pas une licence ou une réponse contractuelle.
- D01 recontrôlé dans le fil OWNIT par objet : accusé réception seul, pas de réponse substantielle ; D02 AMF NON COMPLET / REPORTÉ, D03/D04 sans preuve nouvelle, G01–G09 toujours ouverts. Aucune relance.

## Matrice de qualification séparée des Gxx
| ID | Périmètre et preuve nécessaire | État |
|---|---|---|
| DQ0-R01 | Texte actuel daté, entité qui autorise l'API publique directe et priorité licence/Terms | OPEN — S44 illisible |
| DQ0-R02 | Accès depuis Québec/Canada et territoire/IP réel du serveur, sans contournement | UNVERIFIED |
| DQ0-R03 | Lecture REST/WS public sans wallet, enregistrement d'historiques (S39), usage recherche privée/non exécutante | DOC_SUPPORTED_ONLY |
| DQ0-R04 | Projection/normalisation book, bbo, trades sans utilisateurs/hash, OHLCV, mark/oracle, funding ; précision/attribution et exclusion données personnelles | RIGHTS_UNVERIFIED |
| DQ0-R05 | Conservation privée détail 7j/agrégats 30j, compression, sauvegarde, purge et copies | RIGHTS_UNVERIFIED |
| DQ0-R06 | Analyse privée, création d'indicateurs et agrégats non identifiants ; usage pro vs privé | RIGHTS_UNVERIFIED |
| DQ0-R07 | Partage sur machines propres et droit consommateur Trading Lab ; pas d'export si non autorisé | RIGHTS_UNVERIFIED |
| DQ0-R08 | Restrictions publication/revente/GitHub, attribution, changement de licence/conditions et droit d'arrêt | OPEN — interdiction projet maintenue |
| DQ0-R09 | Quotas/limites techniques S38 et budget IP partagé réel ; service/best effort, pas de SLA inféré | DOC_SUPPORTED / CAPACITY_NOT_RUN |

Ne pas interpréter R03 comme R04–R08. L'absence de réponse ou de clause lisible ne donne pas de permission. Si des droits sont limités, réduire le périmètre (ex. sans transfert/sauvegarde ; durée plus courte) puis requalifier ; refus ou impossibilité d'établir accès/droits = STOP source. Ne pas changer automatiquement de fournisseur.

## 16_TODO — soumission préparée, étape H01
**État : AUTHORIZED_CONDITIONAL / BLOCKED_HUMAN_VERIFICATION / NOT_SUBMITTED.** La demande V8 est affinée en demande de droit/licence, non de dépannage API. Vérifier le canal approprié à cette demande auprès de la source officielle. Si le formulaire ne reçoit pas ce type de demande ou requiert un identifiant non autorisé, arrêter : demander à l'utilisateur une démarche manuelle ou un canal juridique approuvé. Ne pas poster la demande publiquement ou utiliser Discord/DM, email trouvé chez un tiers ou canal alternatif sans autorisation distincte. Aucun message ou formulaire soumis, aucun numéro de ticket.
- Le consentement OWNIT D01 est distinct et ne couvre pas H01. Préparer ne signifie pas soumettre. Autorisation spécifique reçue en V9 : soumettre uniquement si aucune donnée supplémentaire sensible n'est requise. Vérification humaine observée avant affichage des champs ; arrêter et faire reprendre cette étape par l'utilisateur, sans contournement. Aucun envoi, pas de ticket.
- Le formulaire peut exiger une adresse de réponse ; seule une adresse choisie/explicitement autorisée est admissible, plus localisation Québec/Canada sans adresse précise. Aucun identifiant de compte, wallet, seed, clé, IP exacte, nom de machine, KYC, données financières, capture, PJ ni détail des opérations privées. Pas de consentement à des conditions de trading, d'ouverture de compte ou de paiement. Si captcha, authentification ou acceptation juridique nécessaire : arrêt/handoff utilisateur.
- Soumettre au maximum une demande d'orientation juridique et de clarification, sans questions de dépannage technique. Si le canal officiel publie une procédure dédiée aux licences, la préférer après validation. Aucune relance automatique. Conserver dans Git seulement version expurgée, date, type de réponse et clauses/liens publics, pas adresse email ni ID privé de ticket.

### Brouillon prêt à transmettre au canal compétent, après autorisation

Subject: Routing request — public market data use and retention permissions

Hello,

Could you direct me to the entity or official channel responsible for licensing and legal permissions for direct read-only access to public Hyperliquid market data (REST/WebSocket)? This is a private research project, not a technical support question or trading activity. I am based in Quebec, Canada; the server location will be confirmed before any collection.

Please identify the current dated terms and applicable permissions, including:
1. Whether direct read-only public market-data access from Quebec, Canada, and a server in a confirmed permitted jurisdiction is allowed without a wallet or account.
2. Whether collection and normalization of public BTC, ETH and SOL perpetual market data (order book, best bid/ask, trades excluding user addresses and hashes, OHLCV, funding, mark/oracle) for private non-execution research is permitted.
3. Whether private local retention of observations for seven days and aggregated non-identifying statistics for thirty days, local compression, backup and deletion are permitted or subject to conditions.
4. Whether non-identifying derived statistics may be used internally and transferred between privately controlled machines; any private versus professional research requirements.
5. Attribution, limits, any prohibition on storage, derivatives, redistribution, and how changes to the applicable terms are announced.

No execution, wallet, personal/account data collection, public or commercial redistribution, or paid archives are planned. No API requests or collection will begin without the necessary permissions. If this is outside your support scope, please direct me to the appropriate official legal or licensing channel.

Thank you.

### Grille réception 
| Réponse | Traitement |
|---|---|
| Accusé de réception ou orientation | H01 RECEIVED/ROUTED, DQ0 inchangé |
| Docs actuels explicites + confirmation périmètre | Enregistrer clauses/version/contrepartie et évaluer R01–R09 séparément |
| Avis community/FAQ générique | Indice technique, pas droit acquis |
| Restrictions/droits partiels | Restreindre policy, obtenir décision opérateur ; pas d'activation implicite |
| Refus, droits incompatibles, silence persistant | STOP/HOLD ; alternative seulement sur nouveau choix explicite |

## 17_RESUME_POINT
V10 : reprise de la vérification humaine, vérifier le canal/motif juridique et les champs, soumettre dans le périmètre explicitement autorisé si possible (ou réponse si ultérieurement soumis), obtenir preuves datées, confirmer lieu d'accès, arbitrer portée/quotas/stockage. H01 est indépendant de D01–D04 et ne ferme aucun G01–G09. [Plan conditionnel V9](19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md). DQ0 HOLD ; DQ1–DQ5 HOLD/BLOCKED ; NO GO achat / HOLD playbook.
