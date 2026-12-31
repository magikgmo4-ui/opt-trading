---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_EXECUTION_COST_QUALIFICATION
doc_type: audit_execution_qualification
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

# V7 — qualification documentaire des coûts et de l'exécution

Date : 2026-12-31 (Montréal). GO actif unique : GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED. Parent révision 9. NO GO achat ; HOLD playbook et backtest stratégique. V6 conservé. Aucun achat, compte, ordre, wallet, signature, connexion API privée, collecte live ou déploiement. D01 recontrôlé : seul accusé de réception ; D02 AMF NON COMPLET / REPORTÉ. Neuf gaps ouverts.

## 13_ESTABLISHED — sources et limites

Relecture de S17–S26 via les références précédentes (URLs directes initialement inaccessibles, contenu officiel finalement rouvert via références/liens). S35–S44 ajoutés au [registre](03_SOURCE_REGISTER.md). Les documents publics décrivent le produit, mais ne démontrent pas les paramètres effectifs d'un compte précis ni le moteur sous conditions réelles. Hyperliquid est la venue de référence publique : carnet externe utilisé pour observer le marché, **pas** ordre réel du compte OWNIT ni preuve du fill simulé. Aucune donnée de marché live mesurée dans V7. Les tiers qui annoncent encore des leviers inférieurs ne priment pas sur S23 officiel.

| ID | Contrôle | OWNIT — portée vérifiée publiquement | Statut / preuve manquante |
|---|---|---|---|
| X01 | Instruments | BTC, ETH, SOL, perpétuels sur liste Markets ; 10x max public chacun [S23] | DOC ; symbole exact dans UI, disponibilité/tier effectif à contrôler |
| X02 | Source | Hyperliquid actif, Phoenix/Lighter annoncés futurs [S26] ; enregistrement Solana ≠ exécution DEX | DOC ; identifiant de marché exact, agrégation, version du flux |
| X03 | Commissions crypto | 0,01 % maker, 0,03 % taker par fill sur valeur exécutée ; ouverture, ajout, réduction, clôture [S22] | DOC ; arrondis/précision de ledger et changement de tarif |
| X04 | Classification | limite qui repose maker ; limite traversante taker ; market/TP/SL usuels taker ; classification à l'instant de placement sur dernier carnet reçu [S22/S26] | DOC ; latence et classement effectifs, notamment déclencheurs et fills partiels |
| X05 | Market | exécution simulée par profondeur opposée, prix moyen pondéré, glissement possible [S26] | DOC ; limite de profondeur, rejet/partial réel, délai, écart au carnet public |
| X06 | Limit | passage du prix requis, toucher seul insuffisant ; prix limite ou meilleur, partial possible [S26] | DOC ; modèle de queue/priorité, quantité disponible, timing exact |
| X07 | Stop/TP | déclenchement mark ; Stop Market/Take Market exposés au glissement ; variantes limit suivent la règle limite [S26] | DOC ; intervalle de mark, ordre des événements si gap, non-fill stop-limit |
| X08 | Funding | débit/crédit horaire selon taux ; la section détaillée et FAQ ciblent les positions ouvertes à l'heure, la table Fees dit détenues au moins une heure [S21/S22/S19] | CONFLICT ; cas 10:59–11:01, à l'instant exact, base notionnelle, arrondi et simultanéité reset |
| X09 | PnL / equity | latent au mark ; frais sur balance et equity ; rP&L inclut déjà frais d'ouverture et funding réglé [S26] | DOC ; éviter double comptage, ordre intra-tick et précision de ledger |
| X10 | Prix admissibles | jusqu'à cinq chiffres significatifs, exemple BTC à 60 000 : dollar entier ; size arrondie au pas du marché [S35] | PARTIAL ; règle complète, pas de quantité chiffré BTC/ETH/SOL, sens d'arrondi exact |
| X11 | Minimum | pas de minimum chiffré retrouvé dans Order panel ou Markets consultés | NON VÉRIFIÉ ; min quantity / min notional exacts par symbole/tier, règles de réduction |
| X12 | Maximum notionnel | FAQ annonce cap par marché affiché écran/table, mais valeurs absentes de la table publique textuelle ouverte [S19/S23] | NON VÉRIFIÉ ; cap par ordre/position/idée, agrégé et compte, long/short |
| X13 | Marge / liquidation | cross et isolated selon marché ; initial ≈ N/L, maintenance nécessaire, floor equity dans les deux modes [S26/S23] | PARTIAL ; taux/paliers de maintenance, liquidation/floor priorité, marge réservée ordres, montant disponible |
| X14 | Prévisualisation | panel montre valeur d'ordre, marge requise, liquidation, estimation slippage, commission d'entrée [S35] | DOC ; à relever manuellement sans soumettre si UI accessible sans achat ; estimate ≠ fill |
| X15 | Restriction | pas d'API beta ; Terms §8.4.6 restreint collecte automatisée et §7.6 réserve plafonds/discrétion [S17/S19] | BLOQUÉ ; pas de scraping, bot, CDP, endpoint caché, exploitation d'écart ni contournement |
| X16 | FX/PnL | Terms §5.3.4 : ajustement 0,7 % du PnL réalisé si devise différente de celle du compte [S17], pas du notionnel | PARTIAL ; devise exacte du PnL crypto OWNIT; portée funded et règle d'arrondi |
| X17 | Coûts acquisition | frais d'évaluation et éventuels coûts prestataire/bridge/réseau distincts, pas de charges mensuelles/data annoncées [S22/S17] | NON VÉRIFIÉ checkout ; pas de paiement |
| X18 | Incident | Terms réserve mesures sur pratiques/règles, y compris risque idée, levier, volume ; §7.6 [S17] | BLOQUANT G06 ; seuils et recours non obtenus |

L'examen X01–X18 qualifie la documentation (pas 18 validations positives). G06 P0, G07 P1 restent ouverts ; G07 est aussi un prérequis de qualité pour la simulation qualifiée. Aucun substitut de venue ne clôture ces gaps.

### Fiche instrument — à renseigner, ne pas inférer

| OWNIT symbole doc | Candidat Hyperliquid premier dex (mainnet perp) | Lmax doc OWNIT | Maker/Taker | Pas qty OWNIT | Min ordre OWNIT | Max notionnel OWNIT | Maintenance OWNIT |
|---|---|---:|---|---|---|---|---|
| BTC | BTC | 10x | 1/3 bps | INCONNU | INCONNU | INCONNU | INCONNU |
| ETH | ETH | 10x | 1/3 bps | INCONNU | INCONNU | INCONNU | INCONNU |
| SOL | SOL | 10x | 1/3 bps | INCONNU | INCONNU | INCONNU | INCONNU |

Les symboles externes sont candidats à résoudre dans meta, pas des métadonnées API récupérées en live. Hyperliquid publie sa propre règle de chiffres significatifs / szDecimals, un minimum d'ordre perp de 10 USD (message de rejet) et des paramètres de marges [S36/S40/S41]. Certaines marges, limites de venue, commissions et unités peuvent différer chez OWNIT. **Ne pas transposer** le minimum 10 USD, un pas de quantité, les paliers/levier de Hyperliquid, les frais réels de Hyperliquid ou sa formule de liquidation au simulateur. Les trois incréments fictifs V6 restent fictifs. Lmax est un plafond annoncé, pas une recommandation.

### Modèle des coûts hors ligne

Pour chaque fill i, fee_i = abs(q_i) × prix_i × taux_i ; additionner les fills, ne jamais calculer en % du PnL. Si notionnel entrée/sortie identique, les cas maker/maker = 2 bp, maker/taker = 4 bp, taker/taker = 6 bp (1 bp = 0,01 %). Exemple synthétique à notionnel constant de 5 000 USD : 1 / 2 / 3 USD respectivement, hors coûts de marché et funding ; 10 000 USD : 2 / 4 / 6 USD. Ne pas supposer qu'un ordre limite sera rempli maker ; pour un stop marché, budget taker. Lorsque les notionnels changent, recalculer chaque membre.

Distinguer :
- spread = (ask−bid) / mid × 10 000 bps ;
- pour une quantité Q, VWAP ask-side (achat), bid-side (vente) par consommation ordonnée des niveaux visibles. Si profondeur insuffisante, marquer NON MESURABLE et ne pas extrapoler ;
- coût de carnet à l'achat = (VWAP_buy−mid) / mid × 10 000 ; coût vente = (mid−VWAP_sell) / mid × 10 000. Ces coûts incluent demi-spread et impact ; ne pas rajouter le spread entier une seconde fois ;
- impact au-delà du premier prix = achat (VWAP_buy−ask)/mid ou vente (bid−VWAP_sell)/mid, en bps. Le glissement supplémentaire lié à la latence est séparé : comparer exécution proxy à un instant connu et scénario de retard, sans prétendre observer le délai OWNIT ;
- écart mark/mid = (mark−mid)/mid × 10 000 signé, avec timestamps et source. Le mark sert aux déclencheurs et à l'équité ; ne jamais traiter mid/last/OHLC comme mark. Ne jamais exploiter un décalage de prix entre services ;
- funding horaire signé : source Hyperliquid documente Q signé × oracle × rate (cash flow = −Q × oracle × rate). OWNIT décrit notionnel de position × taux horaire sans préciser ici toute la base/horodatage. Conserver oracle, mark, taux signé et timestamp; distinguer flux payé/reçu théorique HL du funding OWNIT non établi. Aucune donnée funding absente imputée à zéro. Pour budget de risque, provisionner débits, ne pas compter crédits espérés ; traiter tout franchissement d'heure et ex æquo prudemment, isoler incertitude.
- Coût FX si applicable : 0,007 × abs(PnL réalisé), pas du notionnel. Devise applicable/funded inconnus. Ne pas ajouter par défaut ni supposer nul. Frais d'évaluation ne sont pas des frais par trade.

Utiliser soit les prix réels/simulés de fills pour PnL brut, soit une référence mid avec coûts du carnet, pas les deux pour le même mouvement. Calcul de risque V6 : remplacer s/h arbitraires seulement après données validées, et garder marge d'erreur résiduelle OWNIT distincte ; ne jamais utiliser les percentiles comme garantie ou limite dure.

## 15_REMAINING_GAP / 16_TODO

1. Attendre réponse D01; pas de relance, D02 reportée. Les questions X08, X10–X13, X15–X18 complètent G06/G07, pas de nouveau gap indépendant ni clôture.
2. Obtenir des captures manuelles autorisées/contractuelles sans frais ni soumission (si écran non accessible, NOT AVAILABLE, ne pas acheter pour le voir). Chaque relevé de panel : date UTC, source version, symbole exact, devise/contrat, tier, taille/step/min/max, mode/levier, prix mark/mid, valeur notionnelle, marge initiale/disponible/maintenance, liquidation, estimation slippage, fee affiché, aucune identité/clé/wallet. Ne pas entrer d'ordre exécutable ou cliquer sur submit ; ne conserver que les faits expurgés et permis, pas de copie en masse du service.
3. Exécution de la collecte externe **conditionnelle** au droit d'usage des données et au périmètre technique autorisé ; [protocole V7](11_MARKET_DATA_COLLECTION_PROTOCOL.md), aucun backtest ni stratégie.
4. Réévaluer G06/G07 après pièces réelles ; réponse fournisseur n'est pas preuve indépendante, 9 gaps et gate restent.

## Sources / reprise
[S17–S26, S35–S44](03_SOURCE_REGISTER.md) · [V6](09_RISK_SIZING_STRESS_TESTS.md) · [NEXT](NEXT.md).
