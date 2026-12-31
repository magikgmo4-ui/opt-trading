---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_MARKET_DATA_COLLECTION_PROTOCOL
doc_type: audit_data_collection_protocol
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

# V7 — protocole de collecte de données BTC / ETH / SOL (monitor-only)

Date 2026-12-31 (Montréal). Préparation documentaire, non déployée. **35/35 contrôles synthétiques** (résultats ci-dessous), aucune donnée live ou historique récupérée, aucun coût observé, aucune validation d'exécution OWNIT. Référence [qualification V7](10_EXECUTION_COST_QUALIFICATION.md). Gate NO GO achat / HOLD playbook et backtest stratégique. Les cadences, seuils, volumes et durées ci-dessous sont des propositions non validées ; aucune réservation de machine, tâche planifiée, dépense AWS ni droits acquis.

## 1_MASTER_TARGET / 6_FINAL_TARGET

Constituer une base de mesure indépendante du carnet, des coûts, des régimes de marché et des données manquantes ; ensuite permettre de qualifier la compatibilité du simulateur OWNIT, après preuves, sans produire de signal ou trade. Les deux setups du plan initial restent inchangés.

## 11_KEY_DECISIONS — séparation des sources et sécurité

- Primaire candidat marché : API publique documentée Hyperliquid mainnet premier dex (sans wallet, signature ni identifiant). Mapping BTC/ETH/SOL validé **à terme** par meta, pas spot ni HIP-3 par défaut. Hyperliquid est un proxy de marché, OWNIT un moteur de simulation séparé, et Solana l'enregistrement décrit. Pas de rapprochement de fill sans preuve datée autorisée. Pas de flux caché ni bot OWNIT, Terms §8.4.6 et FAQ absence d'API beta.
- Avant collecte, confirmer conditions d'accès/usage local, conservation, licence/attribution et droits de redistribution de la source externe. Documentation technique API ouverte [S36–S43] ≠ licence générale de redistribution ; page des Terms Hyperliquid vue mais contenu non lisible [S44]. Aucune activation tant que droit d'usage applicable non qualifié. Respect de rate limit et pas de contournement géographique, aucun VPN de contournement.
- Candidature infrastructure existante : student pour pilote isolé, admin-trading canoniquement dépôt et architecture, db-layer stockage possible ultérieur, Desk Pro jamais exécution. Rattachement à qualifier selon le parent, contrôle anti-conflit et capacité disque/réseau ; aucune modification système ni allocation maintenant.
- Données personnelles et wallets hors périmètre. Pour les messages trades L2 publics ne garder que champs marché nécessaires ; retirer adresses des parties et hash non nécessaire avant persistance (raw implique enveloppe filtrée avec version sanitizer ; pas d'archivage de payload d'adresses). Git contient manifestes/documentation/contrôles et agrégats autorisés seulement ; pas de dump brut ni secret. Conserver source, unit/quote, réseau, version schema, provenance, timestamp, checksum données filtrées.

## 8_VALIDATED_PLAN (plan documentaire proposé, pas autorisation de collecte)

| Flux externe documenté | Requête / canal candidat | Fréquence de collecte / utilisation proposée |
|---|---|---|
| Métadonnées | POST /info type meta, premier dex ; metaAndAssetCtxs | début de session + contrôle 6h ; mapping par nom et index cohérents, szDecimals, maxLeverage, tiers si présents ; versionner changement |
| Carnet L2 | WS l2Book BTC/ETH/SOL ; POST /info l2Book fallback snapshot (non flux continu) | événement ou snapshot filtré si droit d'usage ; resample grille 2s, 20 niveaux max par côté REST, rejeter book stale, pas de reconstruction fictive |
| Trades publics | WS trades BTC/ETH/SOL | événement ; prix/volume/time/side/tid ; pas d'adresse, VWAP réel calculé sur trades, contrôler dédup |
| Best bid/ask | WS bbo ou dérivé du L2 cohérent | 2s grille ; BBO si indépendant, pas substitution au carnet multi-niveaux |
| Mark / oracle / OI / funding courant | WS activeAssetCtx par symbole + metaAndAssetCtxs de contrôle | observation 2s grille, mais publication indépendante, timestamp source si fourni sinon received-only ; OI unité source |
| Funding réglé marché | POST /info fundingHistory (coin + start/endTime) | après chaque heure UTC + rattrapage quotidien ; taux réalisé ≠ taux prévisionnel, pagination |
| Bougies | POST /info candleSnapshot et/ou trades | clôtures 1m, dériver M5/M15/H1/H4 par UTC ; comparer aux bougies natives ; session VWAP définie, pas de volume d'un autre exchange |
| Horloge / état | timestamps receive UTC + horloge monotone locale | continu, sync NTP à vérifier, mesurer retards observables et trous |

URLs candidates : https://api.hyperliquid.xyz/info (POST info est lecture seule pour types allowlist ci-dessus) ; wss://api.hyperliquid.xyz/ws pour abonnements marché uniquement [S36–S39]. Aucun endpoint de transaction, wallet, adresse d'utilisateur, ordre, clé privée, signature, API d'exécution. Une connexion WS proposée, 4 canaux/actif (l2Book, trades, bbo, activeAssetCtx) = 12 abonnements ; contrôler quota courant, heartbeat ~30s, reconnexion backoff exponentiel avec jitter, 429 et quota global partagé par IP. Budget interne proposé max 120 unités REST/min (10 % du plafond public 1 200/min/IP, coûts supplémentaires par items pour certaines requêtes), diminuer si IP partagée, vérifier doc à lancement. Pas de contournement ni burst multi-IP.

Limites historiques [S36/S39] : candleSnapshot ne conserve que les dernières 5 000 bougies par série/intervalle ; 1m ≈ 3,47 j, 5m ≈ 17,36 j, 15m ≈ 52,08 j, 1h ≈ 208,33 j, 4h ≈ 833,33 j si série complète. Les time ranges en général paginent par 500 résultats ; respecter règles propres à chaque endpoint, dédupliquer frontière inclusive, arrêter sur absence de progrès et journaliser trous. Ne pas inférer 1m depuis 4h. L2 et contextes archivés par Hyperliquid à cadence approximativement mensuelle, couverture non garantie, S3 requester-pays ; aucune récupération S3 ni frais autorisés. Si besoin d'historique plus long, demander séparément budget/droits/couverture avant accès. Protocole ne démarre pas à partir de vieux échantillons docs comme cotations.

## 10_SELECTED_SETUP — schéma de données proposé

Stockage séparé par jour UTC/symbole/type (fichiers Parquet ou JSONL filtrés compressés, format à valider), partition source/venue/instrument type, immutable append/revisions ; manifest checksum SHA256, versions et qualité, rétention proposée 7 j données détaillées puis 30 j agrégats sous réserve de capacité/droits. Pas de noms d'utilisateur ni données de compte. Horaires de trading à étudier : 08:30–11:30 America/Toronto selon cadrage ; DST via TZ IANA ; garder 24/7, analyser séparément séance locale, reste du jour, week-end et frontières horaires / 00:00 UTC (19h EST, 20h EDT).

| Table proposée | Champs minimaux (décimaux, IDs/units explicites) | Clé et règle |
|---|---|---|
| instrument_metadata | source, network, dex, symbol, kind, quote_unit, collateral_unit si connue, szDecimals, maxLeverage, margin_table_id, observed_at_utc, version | effective-from + hash ; conserver historique, unknown non zéro |
| book_snapshot | coin, source_ts_ms, receive_ts_ms, monotonic_ns, bid/ask levels (px, qty, n), clock_quality, session, valid | source/coin/ts + hash ; dédupliquer, ordre strict, bid < ask, qty >0 |
| trade_print | coin, event_ts_ms, receive_ts_ms, tid, side, px, qty | réseau/dex/coin/event_ts/tid ; dédup unique ; side documenté |
| market_context | coin, mark_px, oracle_px, mid_px, open_interest_base si confirmé, funding_rate, source_ts_ms nullable, receive_ts_ms, quality | source_ts null si non fourni, labeling observed/receive-only ; jamais inventer timestamp exchange |
| funding_rate_hist | coin, event_ts_ms UTC, rate_signed, premium si fourni | coin/time, version ; pas taux prévu à la place |
| ohlcv | coin, interval, open_ts_ms, close_ts_ms, O,H,L,C,volume_base, trade_count, final, origin | coin/interval/open_ts + source ; pas mélange, bougie non clôturée exclue |
| cost_observation | sample_ts, coin, direction, notional_target, qty_proxy, bbo, mid, vwap_proxy, spread_bps, cost_vs_mid_bps, impact_bps, mark_mid_bps, funding_window_id, freshness, status, flags | source/coin/time/direction/size/profile ; aucun fill OWNIT prétendu |
| data_quality_manifest | range, rows, expected_slots, valid_slots, duplicates, gaps_ms, nulls, stale, reconnects, schema_version, hash, bytes, license_status | jour/coin/ch/révision ; indiquer précision et limites |

Les unités contractuelles Hyperliquid sont à vérifier via S41 et meta ; ne pas considérer USDC, USDT, USD et la devise du compte comme interchangeables sans documenter. Utiliser Decimal/fixed-point en implémentation ; pas de float pour les décisions sensibles, pas de forward fill du L2/funding/mark. Tri et as-of strict: à instant t, uniquement données observées au plus tard t ; captures retardées peuvent exclure le calcul, jamais look-ahead.

## 14_HYPOTHESIS — observation et mesures

- Pilote technique envisagé 24h après préflight autorisé ; puis fenêtre 7 jours calendaires avec week-end. Une extension à 30 jours et stockage long exige revue capacité/usage. Ce n'est pas le forward test stratégique de 20 séances du plan. À grille 2s : 43 200 slots par actif/jour, 129 600 pour 3 actifs/jour ; 907 200 slots sur 7 jours, environ 0,91 Go si 1 000 octets/slot, hors raw filtré, trades et overhead. Rotation et limite de disque à définir après mesure ; suspendre avant dépassement, pas de dépenses automatiques.
- Mesurer par actif, côté, créneau, volatilité/régime, week-end, proximité annonces et frontières funding (sans trader) une grille notionnelle fictive 1 000 / 2 000 / 4 000 / 7 000 USD de référence, couvrant une partie/haut de plage V6. Q=N/mid, non arrondie pour observation de profondeur ; option grille de quantité arrondie vers le bas UNIQUEMENT après métadonnées vérifiées de la source, sans prétendre que ce sont lots OWNIT. Ni ordre réel ni signal.
- Sorties : P50/P90/P95/P99/max par strate, n effectif et ratio de couverture, insuffisance de profondeur comptée pour tous les slots demandés, écart mark/mid et coûts de latence proxy à 250/500/1000/2000ms seulement si timestamp et observations disponibles ; comparer référence à l'instant du modèle au premier snapshot observable à/au-delà du retard (avec tolérance explicite, sinon missing). Pas de prétendue mesure latency OWNIT ; pas de coût négatif réduit par un décalage exploitable. Séparer percentiles entrée/sortie et scénario joint mesuré, ne pas additionner aveuglément percentiles pour une probabilité.
- Exemples d'agrégats : spread, réalisation de profondeur pour chaque taille, quote-to-book gap, écart mark/mid, taux funding payé long/short dans scénario d'un passage, frais aller-retour fixes OWNIT, combinaison de coûts pour stress. Données de régime : volatilité réalisée à partir de closes, volume, VWAP UTC et local comme conventions distinctes, OI, aucune notation de setup ni signal.
- Critères pilote purement proposés : 99 % de slots L2 frais et valides/actif/jour, budget de fraîcheur L2 <= 2s, contexte <= 10s de réception si source time absent (qualité moindre, ne pas prétendre mesurer latence source), écart d'horloge <= 250ms si mesurable, bougies clôturées 1m >=99 % sur fenêtre, funding historique complet des heures attendues ou flag missing, 0 doublons dans normalisé, aucune violation source/rate/stockage. Les 2s de grille ne garantissent pas présence d'événement chaque slot. Report P95/P99 avec n par strate (proposer n >= 1000 observations valides pour P95, n >= 10000 pour P99 indicatif ; autocorrélation, pas de confiance statistique implicite). Échantillon sous seuil => INSUFFICIENT_SAMPLE, pas d'extrapolation ; taux d'échec visible. Toute erreur de conformité, provenance, mapping ou data loss majeure => HOLD, pas de « PASS » artificiel.
- Analyse de coût disponible seulement après droits + collecte + qualité + rapprochement manuel des paramètres OWNIT accessibles sans achat. Les quantiles sont descriptifs, les tails peuvent dépasser max observé. Nouvelles provisions V6 restent hypothèses jusqu'à validation distincte.

## Tests synthétiques de logique (exécutés hors ligne V7)

Petit carnet fictif bid 99,90 ×2 ; 99,80 ×3 ; ask 100,10 ×2 ; 100,20 ×3 ; mid 100. Pour 4 unités, VWAP buy 100,15 et sell 99,85 ; coût de carnet de 15 bps par côté (demi-spread 10 + impact 5). Aller-retour instantané même carnet, frais taker/taker 0,24 USD (400,60 et 399,40 USD ×0,03 %), coût de carnet 1,20 USD, total 1,44 USD. Cela n'est ni cotation ni fill. Taux funding fictifs ; tests arithmétiques et contrôles simples JS dans la session, arrondis d'affichage 9 décimales ; pas de service runtime ni validation de source. Q16–Q18 seuil fraîcheur hypothétique 2 000ms. Q33–Q35 test classification temporelle, pas résultat du moteur OWNIT ; aux frontières exactes ordre des événements non déterminé.

| ID | Fixture | Attendu | Observé | Résultat |
|---|---|---|---|---|
| Q01 | Carnet valide, tri et positivité | true | true | PASS |
| Q02 | Mid bid 99.90 / ask 100.10 | 100 | 100 | PASS |
| Q03 | Spread bps | 20 | 20 | PASS |
| Q04 | VWAP achat 4 unités, deux niveaux | 100.15 | 100.15 | PASS |
| Q05 | VWAP vente 4 unités, deux niveaux | 99.85 | 99.85 | PASS |
| Q06 | Coût achat vs mid en bps | 15 | 15 | PASS |
| Q07 | Coût vente vs mid en bps | 15 | 15 | PASS |
| Q08 | Impact additionnel achat vs meilleur ask en bps sur mid | 5 | 5 | PASS |
| Q09 | Impact additionnel vente vs meilleur bid en bps sur mid | 5 | 5 | PASS |
| Q10 | Coût aller-retour même carnet, taker/taker, USD (pas de funding) | 1.44 | 1.44 | PASS |
| Q11 | 6 unités demandées, seulement 5 disponibles | "INSUFFICIENT_DEPTH" | "INSUFFICIENT_DEPTH" | PASS |
| Q12 | Carnet croisé | false | false | PASS |
| Q13 | Niveau de volume nul | false | false | PASS |
| Q14 | Carnet vide | false | false | PASS |
| Q15 | Carnet hors ordre | false | false | PASS |
| Q16 | Échantillon carnet âgé de 2 001 ms | "STALE" | "STALE" | PASS |
| Q17 | Échantillon après instant d'évaluation | "FUTURE" | "FUTURE" | PASS |
| Q18 | Échantillon âgé de 2 000 ms | "OK" | "OK" | PASS |
| Q19 | Funding positif +0,01 %, long 4, oracle 100 | -0.04 | -0.04 | PASS |
| Q20 | Funding positif +0,01 %, short −4, oracle 100 | 0.04 | 0.04 | PASS |
| Q21 | Funding négatif −0,01 %, long 4, oracle 100 | 0.04 | 0.04 | PASS |
| Q22 | Funding négatif −0,01 %, short −4, oracle 100 | -0.04 | -0.04 | PASS |
| Q23 | Fenêtre 5000 bougies 1m en jours | 3.472222222 | 3.472222222 | PASS |
| Q24 | Fenêtre 5000 bougies 5m en jours | 17.361111111 | 17.361111111 | PASS |
| Q25 | Déduplication même coin/id/heure, autre coin conservé | 2 | 2 | PASS |
| Q26 | Détection bougie 1m absente à t=120000 | 1 | 1 | PASS |
| Q27 | Notionnel sur 5 000 constant, 1+3 bps, USD | 2 | 2 | PASS |
| Q28 | Notionnel sur 5 000 constant, 3+3 bps, USD | 3 | 3 | PASS |
| Q29 | Écart mark 100.3 / mid 100 bps | 30 | 30 | PASS |
| Q30 | Funding non observé ne devient pas zéro | null | null | PASS |
| Q31 | Funding observé nul = valeur valide | 0 | 0 | PASS |
| Q32 | Oracle absent = coût inconnu | null | null | PASS |
| Q33 | Position t0=10:59, t1=11:01 : 11:00 à l'intérieur | "INTERIOR" | "INTERIOR" | PASS |
| Q34 | Position ouverte exactement à l'heure : ordre des événements inconnu | "BOUNDARY_UNKNOWN" | "BOUNDARY_UNKNOWN" | PASS |
| Q35 | Position fermée avant l'heure : pas de passage | "OUTSIDE" | "OUTSIDE" | PASS |

## 16_TODO — préflight et étapes

| ID | Étape | État/condition |
|---|---|---|
| DQ0 | Qualification juridique/technique accès et droits de données source, capacité, machine split, budget, préflight réseau read-only | EN ATTENTE ; pas de démarrage, S44 non lisible |
| DQ1 | Résoudre meta BTC/ETH/SOL, vérification des unités et versions, test lecture et parser sanitaire sur 3 marchés | À FAIRE conditionnellement à DQ0 ; aucun ordre |
| DQ2 | Pilote 24h, contrôles temps/qualité/disque/rate | À FAIRE après DQ1 et accord sur exécution/stockage ; périmètre monitor-only |
| DQ3 | 7j d'observations, rapport distributions coût/risque et manques | À FAIRE après DQ2 ; aucune mesure actuelle |
| DQ4 | Comparer cases X01–X18 et résultats autorisés, compléter G06/G07, vérifier pièces D01–D04 | BLOQUÉ preuves / priorité contractuelle |
| DQ5 | Réévaluer autorisation playbook + backtest selon parent | HOLD jusqu'à gate complet, jamais déclenché par données marché seules |

## 17_RESUME_POINT
V8 possible : compléter DQ0 (droits usage Hyperliquid et périmètre/capacité du collecteur), documenter préflight non exécutable puis préparer fixtures de parser/qualité si besoin. Revoir réponse support, D02 reportée et G01–G09; ne pas déployer un collecteur ou ouvrir un nouveau GO implicitement. [Qualification V7](10_EXECUTION_COST_QUALIFICATION.md) · [NEXT](NEXT.md) · [Parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md).
