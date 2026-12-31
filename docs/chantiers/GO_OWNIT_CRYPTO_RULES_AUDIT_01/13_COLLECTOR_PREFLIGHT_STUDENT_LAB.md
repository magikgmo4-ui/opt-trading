---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_COLLECTOR_PREFLIGHT
doc_type: audit_preflight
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/11_MARKET_DATA_COLLECTION_PROTOCOL.md
---

# V8 — Market Data Collector BTC / ETH / SOL : préflight et rattachement Student Lab

> **État V16 prioritaire :** snapshot historique conservé ; ne pas exécuter les anciens points de reprise ni demander un nouvel envoi H01. H01_EMAIL/D01 ACK_VERIFIED, formulaire wallet non soumis, Student CLOSED_FINAL, DQ0 HOLD et attache HOLD. Reprendre [NEXT](NEXT.md), [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md).

31 décembre 2026. **DOCUMENT_ONLY_HOLD** ; aucun lancement ni allocation machine. Le collecteur serait indépendant d'OWNIT et incapable de trader. Ce préflight est une spécification candidate, non un service, ni un GO d'implémentation. Référence [V7](11_MARKET_DATA_COLLECTION_PROTOCOL.md), [DQ0](12_HYPERLIQUID_DATA_RIGHTS_DQ0.md).

## 1_MASTER_TARGET / 6_FINAL_TARGET
Mesurer ultérieurement la qualité du flux externe et les distributions de coût pour recherche, sans prétendre reconstruire le fill OWNIT. V8 : définir frontière de sécurité, schéma d'observation, cases synthétiques, rattachement potentiel et gates d'exécution.

## 13_ESTABLISHED — gouvernance
| Référence lue sur branche parent | Constat |
|---|---|
| `docs/governance/MATRICE_DOC_OPS_MASTER_MATRIX_01.md` et règles master plan, bundle, session patch, global index | Continuité via parent, inventaire atomique ; pas de promotion/agrégation globale implicite. |
| `docs/governance/PRODUCT_FINAL_SURFACE_REGISTRY_01.md` | PF_PERF_ENGINE_TRADING_LAB (P1), MT_PERF_ENGINE_TRADING_LAB existent. |
| `docs/chantiers/GO_OPT_TRADING_PERF_ENGINE_TRADING_LAB_PARENT_OPEN_01/00_INITIAL_PROJECT_DOC.md` et `99_PARENT_ACCEPTANCE_STATUS.md` | MPP_PERF_ENGINE_TRADING_LAB ; parent structurel ouvert, NOT_YET_ACCEPTED. Certaines entrées index plus anciennes mentionnent parent absent ; ne pas réécrire les index. |
| `docs/index/MACHINE_WORK_SPLIT_ANTI_CONFLICT_01.md` | Student/Ollama CLOSED_FINAL, zéro GO actif, NEXT_STUDENT_GO NONE, runtime CLOSED, prochain mouvement autre surface. Le parent machine Student reste une référence, pas une allocation. |
| `docs/openclaw/student_lab/INDEX.md` | Preuves historiques d'isolation et essai E2E ; pas une garantie du runtime actuel (état modèle/lab). |
| `config/machine_runtime_map.yml` | Student sandbox_learning, non critique ; exécution live/broker et services production interdits ; accès read-only à /opt/trading. |
| `docs/chantiers/GO_OPT_TRADING_DATA_CENTER_CHILD_CONSUMER_CONTRACTS_01/10_CONSUMER_CONTRACTS_SPEC.md` | Contrat consommateur perf existant, ne pas y injecter des observations marché non qualifiées. |

**Candidat structurel** : PF_PERF_ENGINE_TRADING_LAB → MT_PERF_ENGINE_TRADING_LAB / MPP_PERF_ENGINE_TRADING_LAB → parent Trading Lab → futur rattachement à arbitrer. OWNIT garde GO_PARENT, child d'audit unique, NEXT_ATTACH_TARGET candidat vérifié, NON APPROUVÉ. Student Lab est une hypothèse de localisation isolée, distincte du rattachement produit. Pas de changement d'état Student/Ollama, pas d'ouverture de child, pas de réactivation, aucune réservation CPU/disque/ports, aucun agent OpenClaw/Ollama requis.

## 10_SELECTED_SETUP — candidat, pas autorisé
Chaîne : API publique HL → allowlist transport → projection en mémoire champs autorisés → validation schéma + sémantique → échantillonnage/qualité → agrégats privés isolés → rapport monitor-only. Pas de routes écriture marché ni wallet, pas de secrets, pas de client d'ordre. Encapsulation sans dépendance SDK trading. Stockage futur exclusivement local privé hors repo, hors /shared, hors production perf.db et hors /opt/trading ; chemin et propriétaire à définir après allocation. Aucun chemin créé. Pas de transfert réseau ou d'export inter-machine avant droits et contrat consommateur. Agrégats éventuels après validation séparée ; jamais de données live dans Git.

| Flux candidat | Cadence / traitement |
|---|---|
| REST meta / metaAndAssetCtxs | Métadonnées/perp default, changement de version et unités ; recevoir et vérifier avant mesure. |
| WS l2Book (snapshot, pas l2 incrémental), bbo | BTC/ETH/SOL ; grille 2 s, dernier snapshot valide pas futur et âge ≤ 2 s ; marque manque autrement, pas de fallback prix dernier trade. |
| WS trades | Projection stricte coin, time, tid, side, px, sz ; supprimer users/hash et tout champ hors allowlist avant log/persistance ; évènement ou agrégat à définir, dédupliquer coin/id/time. |
| WS activeAssetCtx | Contexte mark/oracle, mid nullable, OI, funding nullable, séparation source_ts et receive_ts ; horloge de réception si champ source absent. |
| REST fundingHistory / candleSnapshot | Pagination bornée, prélever les fenêtres autorisées après DQ0 ; ne garder que bougies closes et horodatage funding exact source. Si trou : explicite, jamais imputer. |

Schéma normalisé strict Draft 2020-12 [15](15_MARKET_DATA_OBSERVATION.schema.json), policy [14](14_MARKET_DATA_PREFLIGHT_POLICY.json), [fixtures synthétiques 16](16_MARKET_DATA_PREFLIGHT_FIXTURES.json), [preuve 17](17_PREFLIGHT_FIXTURE_REPORT.md). Decimal strings : pas de float financier ; pas d'unités supposées (UNKNOWN bloque calcul), source_ts_ms et receive_ts_ms UTC distincts, horloge source_event ou receive_only. Pour OHLCV source_ts=close_ts, non instant de réception. Funding timestamp brut, pas d'alignement forcé. Unité volume et précision selon métadonnées contrôlées ; aucune donnée non conforme écrite. Parser brut, projection et déduplication de production non implémentés ni testés contre flux réel.

### Budget candidat et limites S38/S36
REST provider 1200 poids/min/IP ; plafond interne proposé 120 poids par fenêtre glissante 60 s, 1 requête en vol, budget IP partagé confirmé requis. Meta/metaAndAssetCtxs =20, l2Book=2 ; fundingHistory réserve plafond documenté 500 réponses → 20+ceil(500/20)=45 ; candleSnapshot plafond 5000 → 20+ceil(5000/60)=104. Réserve avant appel au max documenté, jamais quantité auto-déclarée inférieure, pas de sous-estimation ; revue si documentation change. Deux funding max 90, un candle max 104, pas de burst. WS provider jusqu'à 10 connexions, 30 nouvelles/min, 1000 abonnements, 2000 messages/min, 100 requêtes inflight selon S38 ; candidat 1 connexion, 12 abonnements maximum, 3 nouvelles/min, ping 30 s, pas de fanout/reconnect agressif, 429 → pause/backoff et Retry-After. Pas de /exchange, endpoints user, abonnement privé, URL alternate, redirection, VPN/proxy contournement, S3 ni autre venue auto. Policy fail closed : réseau false même si forme valide.

### Capacité et contrôle qualité — hypothèses
Grille 3×86400/2=129 600 slots marché/jour (hors évènements trades, bbo, contextes et manifests). Un slot de 1 KiB hypothétique ≈ 132,7 MB/j brut, sans garantie de taille, hors overhead et autres flux ; volumes trades potentiellement beaucoup plus élevés. Pilote 24h puis 7j seulement après toutes les portes ; seuil candidat 2 GB max espace total, 5 GB libres avant démarrage, détail 7j et agrégats 30j si autorisés ; aucun budget/capacité réel mesuré. Manifeste par jour UTC (version schéma/source, couverture, compte valides/rejets/duplicats/manquants, latence, déconnexions, taille, sha256), JSONL.gz candidat, pas de payload brut. Échantillons incomplets marqués explicitement au niveau qualité hors schéma observation ; pas de zéro implicite.
- Contrôles : horloge/NTP offset ≤250ms candidat, fraîcheur book/bbo ≤2s, context réception ≤10s, trous de séries, profondeur insuffisante, volumes, précision, duplication, cohérence OHLC, funding non observé ≠ zéro, DST sans effet UTC. Mesure source non disponible → ne pas inférer latence ; stop/hold si capacité/horloge/quotas inconnus, schéma change, sortie non autorisée, espace cap ou conditions changent. Critères de passage et seuils à valider avant pilote.
- Préflight machine futur en lecture seule, uniquement après arbitrage : hostname/identité, disponibilité, `df -PB1`, `free -b`, `timedatectl show -p NTPSynchronized`, état git en worktree isolé, budget IP partagé et état des autres GO. Aucune commande exécutée sur Student, SSH, service, installation, cron, port ou tâche planifiée en V8. Ne pas lire variables secrètes ni journaux privés. Aucun achat.

## 8_VALIDATED_PLAN / 16_TODO — gates
| Gate | État V8 | Condition préalable |
|---|---|---|
| DQ0 rights / géographie | OPEN_PARTIAL_DOC / UNVERIFIED | Texte daté et clarification usage ciblé, lieu d'accès, droits et obligations confirmés |
| Rattachement produit | CANDIDATE_VERIFIED_NOT_APPROVED | Décision de rattachement MPP/surface, contrat consommateur distinct |
| Student allocation | HOLD_CLOSED_FINAL | Arbitrage machine split explicite / autre surface si nécessaire, pas de réouverture tacite |
| Préflight capacité/quotas/horloge | NOT_RUN | Autorisation, machine attribuée, budget partagé et capacité mesurés |
| Schéma et référence tests | 86/86 offline | Harness séparé normaliseur/projection et intégration à tester ; revue avant réseau |
| DQ1 test lecture | HOLD | Tous gates DQ0 ci-dessus + décision opérateur explicite ; tests parser/rate/fail closed réels en GO ultérieur autorisé |
| DQ2/DQ3 pilote/7 j | HOLD | DQ1, autorisation stockage et lancement distincte, seuils approuvés |
| DQ4 comparaison OWNIT / DQ5 playbook | BLOCKED | G06/G07 plus G01–G09 et gate contractuel intégral |

## 17_RESUME_POINT
V9 : reprendre droits DQ0, demander autorisation spécifique pour le formulaire S47 et arbitrage rattachement/Student CLOSED_FINAL. Conserver les fixtures et policy non exécutables, poursuivre uniquement les preuves indépendantes D01–D04. Pas de backtest, déploiement, achat, réactivation machine ni nouveau GO sans décision. 
