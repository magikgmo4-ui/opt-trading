---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V16_CANONICAL_RECONCILIATION_INTEGRITY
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/27_V16_CONSUMER_ENVELOPE.schema.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/28_V16_INTEGRITY_FIXTURES.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/29_V16_INTEGRITY_RESULTS.json
---

# V16 — réconciliation canonique, intégrité et contrats consommateurs (hors ligne)

Date : 2026-12-31 (Montréal). Base distante V15 : `a569dbee99bf41bd24977498d1a8de6e24d297d8`. Périmètre : branche parent uniquement ; doc/fixtures, pas de code runtime ni de nouveau GO.

## 1_MASTER_TARGET / 6_FINAL_TARGET
Conserver la continuité entre audit et simulation. Corriger la dette documentaire et éprouver un contrat candidat synthétique sans présumer de droits sur des données réelles, sans accepter un contrat produit et sans passer au playbook.

## 13_ESTABLISHED — résultats reproductibles
- Audit de départ : V1–V15 présents sur GitHub ; V13 résumé rétrospectivement (pas d'artefact autonome). V16 préparée mais absente du HEAD V15. Historique linéaire 18 commits en avance sur `sot/mainline`, 40 fichiers et 7 156 lignes dans le diff. Plans initiaux parent/enfant inchangés depuis leur ouverture. Aucun code runtime modifié par ces 18 commits.
- Relecture des documents canoniques et correction : ACTIVE, DECISIONS, BRANCH_STATE, FILE_SCOPE, registres gaps/due diligence/source, rapport et NEXT, PARENT_STATE, INDEX_PATCH et deux inbox. Le FILE_SCOPE enfant couvre les fichiers parent/enfant et inbox de la branche (inventaire cumulatif). Instructions antérieures de soumission ou de réouverture sont historiques, ne pas les exécuter. Aucun document initial ni les quatre JSON V14/V15 modifiés.
- V16 : **50/50 nouveaux cas synthétiques PASS** (attendu = obtenu ; les rejets attendus comptent comme PASS), **4/4 contrôles de non-compatibilité**; **160/160 contrôles de régression** exécutés depuis les documents/fixtures versionnés V8 (86), V14 (32), V15 (42). Total de cette session : 214 contrôles de cas/compatibilité, dont 50 nouveaux cas V16 et 4 vérifications de compatibilité ; les 131 historiques V5–V7 ne sont pas rejoués. Aucune validation de performance réelle ni CI attestée.
- V16 corrige les observations de l'audit : contrôle du SHA-256 des octets UTF-8, rejet des payloads corrompus même en présence de digest syntaxiquement valide, comparaison des deux summaries, recomptage à partir des observations, vérification identité/source/fenêtre, unicité observations et datasets/fenêtres dans un lot, cutoff asof externe obligatoire (jamais dérivé du maximum observé), rejet des versions inconnues. Les fixtures positives gardent synthetic=true, rights=HOLD, export_allowed=false.
- Les fichiers JSON sont strictement documentaires. Enveloppe 0.3 candidate, distincte des versions 0.1/0.2, pas d'écriture vers Data Center ou Perf, pas de client réseau.

| Artefact | SHA-256 fichier exact |
|---|---|
| [Schéma 0.3](27_V16_CONSUMER_ENVELOPE.schema.json) | `93c19b2e662e4f7bda7efbd2de782341489b46f5295e52f81eebb91e2d74b740` |
| [Fixtures](28_V16_INTEGRITY_FIXTURES.json) | `732bafc3979984cd554042c808bfa6890d2ce60f4a6dc9f2641e3285fc7b43e0` |
| [Résultats](29_V16_INTEGRITY_RESULTS.json) | `5dfe5671607f8fd4ca6522359f32fb17753db1cc0e6f00bfebb0b5c277510a7d` |

Digest de référence du dataset synthétique de base (octets canoniques, pas fichier JSON de fixtures) : `1ae14b40edb11d065f41cfbe7e69be3b1086e12d7dbe84e415ab21e5415e62ac`. Le test vector SHA-256 de « abc » est contrôlé séparément.

## Contrats du dépôt : revue effective au HEAD de V15
Sources lues sur le même commit `a569dbee99bf41bd24977498d1a8de6e24d297d8` :
- [Parent Trading Lab](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/docs/chantiers/GO_OPT_TRADING_PERF_ENGINE_TRADING_LAB_PARENT_OPEN_01/00_INITIAL_PROJECT_DOC.md) : event tracker, position tracker, métriques, scoring, perf API. Pas de collecteur historique de carnet OWNIT/Hyperliquid dans ce plan.
- [Parent Data Center](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/docs/chantiers/GO_OPT_TRADING_DATA_CENTER_PARENT_OPEN_01/00_INITIAL_PROJECT_DOC.md) : contrats producteur/consommateur versionnés, registre neutre, stockage et tests.
- [Registry producers](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/modules/data_center/registry/producers.json), [registry consumers](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/modules/data_center/registry/consumers.json) : `perf_engine__replay_context` déclare `market_metrics.v1`, full_history, fallback error, implemented ; aucun producteur Hyperliquid déclaré dans ce registry. L'ancien rapport d'acceptance du 23 mai indiquait not_started ; la définition actuelle du registry (28 mai) prévaut pour le statut déclaré, et le lecteur existe, mais aucun runtime n'est testé ici.
- [Contrat market_metrics.v1](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/modules/data_center/contracts/market_metrics.v1.schema.json) : exige input_class, provider_id parmi quatre valeurs admises, symbol, produced_at et metrics.price. Le [lecteur replay](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/modules/perf_engine/replay_context_reader.py) exige au minimum input_class market_metrics.v1, symbole cohérent et payload objet ; il lit une vue historique neutre. Le dossier contracts listé ne contient pas de contrat quality_manifest/cost_aggregate ; le registre schema_versions.json à l'emplacement statique interrogé est absent (404). Ce constat borné ne démontre pas l'absence du concept ailleurs.
- [Acceptation Data Center](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/docs/chantiers/GO_OPT_TRADING_DATA_CENTER_CHILD_ACCEPTANCE_CLOSE_GATE_01/20_ACCEPTANCE_REPORT.md) : producer paths pour audit, consumers via vues neutres. [Validation write producer](https://github.com/magikgmo4-ui/opt-trading/blob/a569dbee99bf41bd24977498d1a8de6e24d297d8/docs/chantiers/GO_OPT_TRADING_DATA_CENTER_CHILD_PRODUCER_WRITE_VALIDATION_01/00_INITIAL_PROJECT_DOC.md) : registry statique contractuel distinct du runtime registry ; aucune mutation ici.

| Question | Verdict V16 |
|---|---|
| Trading Lab consommateur fonctionnel evidence-only | SELECTED_FUNCTIONAL ; scope formel HOLD |
| Data Center comme contrat producteur/consommateur | CANDIDATE ; approbation et version formelle HOLD |
| Enveloppe V16 / manifeste / agrégat vers market_metrics.v1 | INCOMPATIBLE DIRECT ; les 2 summaries rejetées par le schéma existant |
| Legacy V14 / V15 vers V16 | INCOMPATIBLE DIRECT ; les fixtures positives de chaque ancien schéma rejetées par V16 |
| Migration historique | HOLD ; sources octet-à-octet, cutoff indépendant et identité nécessaires, jamais inventer digest, observation, provenance, prix ou champs absents |
| Attache, MPP, registry, host, capacité | GO_PARENT, HOLD/UNASSIGNED/NOT_RUN ; aucune mutation |

Ces 4 rejets de compatibilité ont été exécutés localement avec Draft202012Validator et la fonction check_batch ci-dessous, à partir des fixtures positives des versions historiques et du vrai schéma du dépôt. Ne pas transformer une mesure de spread en prix fictif, ne pas détourner market_metrics.v1 ou écrire dans perf.db. Une éventuelle nouvelle classe de contrat evidence-only et son adaptateur read-only exigent un choix explicite après DQ0, revue Data Center/Trading Lab, tests contractuels et validation de gouvernance. Aucun nouveau seuil qualité approuvé.

## Supports et droits — recontrôle V16 (sans relance)
Recherche Gmail ciblée des expéditeurs OWNIT/Hyperliquid et lecture des fils correspondants le 31-12-2026 : seuls les accusés déjà documentés (H01 à 19:47:20 UTC, D01 à 18:54:48 UTC) retrouvés ; aucune réponse de fond qualifiée. H01_EMAIL et D01 ACK_VERIFIED ; H01_ZENDESK_FORM BLOCKED_REQUIRED_WALLET / NOT_SUBMITTED ; H01 ne doit pas être renvoyée. D02 NON COMPLET / REPORTÉ ; D03/D04 sans preuve supplémentaire. Aucun identifiant de ticket/message, adresse personnelle ou corps d'email stocké. DQ0 HOLD ; DQ0-R01–DQ0-R09 et G01–G09 restent ouverts/non levés. DQ0-Rxx = droits Hyperliquid, R01–R32 = matrice règles OWNIT ; ne pas les confondre.

## 14_HYPOTHESIS — conventions du candidat 0.3
- Dataset encodé en JSON UTF-8 strict, sérialisation de référence Python (sort_keys, separators compactes, ensure_ascii, allow_nan=False), sans LF terminal. La chaîne dataset_utf8 est la matière hachée ; aucun hash du conteneur JSON à sa place. Rejet d'un JSON non canonique même re-haché ; cette convention n'est pas un standard de signature inter-langages ni une proposition de format runtime approuvée.
- Fenêtre [start_ms,end_ms), événement disponible au plus tôt à son event_ms ; observed_ms = max(end_ms, disponibilité des observations), observed_ms <= asof_ms fourni par le contexte de test indépendant. Temps arbitraires en ms, pas une preuve de fraîcheur ou d'horloge réelle. L'identité de la source est une assertion synthétique recoupée entre payload et summaries, PAS une preuve d'authenticité externe.
- La moyenne arithmétique de spread (Decimal, 4 décimales, ROUND_HALF_EVEN) est une convention de démonstration, pas un estimateur de coûts approuvé. Une paire avec zéro observation reste valide avec spread null, valid=0, missing=expected ; expected est un nombre candidat indépendant non issu d'une mesure de couverture réelle. Contrôles d'unicité locaux par lot seulement.
- Hash non signé : un adversaire capable de remplacer simultanément payload, digest et summaries cohérentes peut produire un autre objet valide ; pas d'authenticité ni chaîne de confiance réelle, ni stockage/transport ou ACL déployés. Pas de test de capacité, egress, collecte, parseur flux réel ni crash/restart.

## Reproductibilité documentaire (hors ligne)
Dans ce dossier, extraire uniquement le bloc Python suivant dans un fichier temporaire ou l'exécuter en stdin dans un environnement avec jsonschema installé, sans accès réseau. Comparer les résultats aux 50 lignes de 29_V16_INTEGRITY_RESULTS.json. Le bloc n'est pas un module du projet. Le schéma du payload est référencé via $defs ; validation, comparaison et temps interchamps nécessitent également ce checker.

```python
import copy
import hashlib
import json
from decimal import Decimal, ROUND_HALF_EVEN
from pathlib import Path
from jsonschema import Draft202012Validator

def canonical(obj):
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True, allow_nan=False)

def digest(raw):
    return hashlib.sha256(raw.encode("utf-8", errors="strict")).hexdigest()

def mean_spread(observations):
    if not observations:
        return None
    value = sum(Decimal(o["spread_bps"]) for o in observations) / len(observations)
    return format(value.quantize(Decimal("0.0001"), rounding=ROUND_HALF_EVEN), "f")

def check_batch(batch, schema):
    if not Draft202012Validator(schema).is_valid(batch):
        return "SCHEMA"
    dataset_schema = {"$schema": schema["$schema"], "$defs": schema["$defs"], "$ref": "#/$defs/dataset"}
    validate_dataset = Draft202012Validator(dataset_schema)
    asof = batch["asof_ms"]
    if type(asof) is not int:
        return "SCHEMA"
    seen_ids, seen_windows, seen_digests = set(), set(), set()
    for pair in batch["pairs"]:
        m, a, raw = pair["manifest"], pair["aggregate"], pair["dataset_utf8"]
        common = set(m) - {"kind", "spread_bps"}
        if m["kind"] != "quality_manifest" or a["kind"] != "cost_aggregate" or any(m[k] != a[k] for k in common):
            return "PAIR"
        if any(type(s[k]) is not int for s in (m, a) for k in ("start_ms", "end_ms", "observed_ms", "expected", "valid", "missing", "duplicates")):
            return "SCHEMA"
        try:
            if digest(raw) != m["sha256"]:
                return "DIGEST"
            data = json.loads(raw)
            if canonical(data) != raw:
                return "CANONICAL"
        except (ValueError, TypeError, UnicodeError, RecursionError):
            return "DATASET_PARSE"
        if not validate_dataset.is_valid(data):
            return "DATASET_SCHEMA"
        if type(data["start_ms"]) is not int or type(data["end_ms"]) is not int:
            return "DATASET_SCHEMA"
        if any(data[k] != m[k] for k in ("schema_version", "dataset_id", "source", "symbol", "synthetic", "start_ms", "end_ms")):
            return "PROVENANCE"
        obs = data["observations"]
        start, end, observed = m["start_ms"], m["end_ms"], m["observed_ms"]
        if not start < end <= observed:
            return "TIME"
        if observed > asof:
            return "ASOF"
        ids = [o["observation_id"] for o in obs]
        if len(ids) != len(set(ids)):
            return "DUP_OBS"
        for o in obs:
            event, available = o["event_ms"], o["available_ms"]
            if type(event) is not int or type(available) is not int:
                return "DATASET_SCHEMA"
            if not start <= event < end or available < event:
                return "TIME"
            if available > asof:
                return "ASOF"
        if observed != max([end] + [o["available_ms"] for o in obs]):
            return "TIME"
        if len(obs) != m["valid"] or m["valid"] + m["missing"] != m["expected"] or m["duplicates"] != 0:
            return "COUNT"
        if m["spread_bps"] is not None or a["spread_bps"] != mean_spread(obs):
            return "SPREAD"
        key = (m["source"], m["symbol"], start, end)
        if m["dataset_id"] in seen_ids:
            return "DUP_DATASET"
        if key in seen_windows:
            return "DUP_WINDOW"
        if m["sha256"] in seen_digests:
            return "DUP_DATASET"
        seen_ids.add(m["dataset_id"])
        seen_windows.add(key)
        seen_digests.add(m["sha256"])
    return "PASS"

# The fixture builder is separate from the checker: explicit baseline expected
# counts and aggregate, no acceptance based solely on generating a digest.
def make_pair(data, expected):
    raw = canonical(data)
    fields = {k: data[k] for k in ("schema_version", "dataset_id", "source", "symbol", "synthetic", "start_ms", "end_ms")}
    fields.update(rights="HOLD", export_allowed=False, observed_ms=1100,
                  expected=expected, valid=2, missing=1, duplicates=0,
                  sha256=digest(raw), unit="bps")
    return {"dataset_utf8": raw,
            "manifest": dict(fields, kind="quality_manifest", spread_bps=None),
            "aggregate": dict(fields, kind="cost_aggregate", spread_bps="1.5000")}

def materialize(fixtures, case):
    data = copy.deepcopy(fixtures["base_dataset"])
    pair = make_pair(data, fixtures["base_expected"])
    batch = {"schema_version": "0.3", "asof_ms": fixtures["base_asof_ms"], "pairs": [pair]}
    for action in case["mutations"]:
        op, *args = action
        if op == "dataset":
            data[args[0]] = args[1]
            pair["dataset_utf8"] = canonical(data)
        elif op == "observation":
            i,k,v = args
            data["observations"][i][k] = v
            pair["dataset_utf8"] = canonical(data)
        elif op in ("both", "manifest", "aggregate"):
            k,v = args
            for name in ("manifest","aggregate") if op == "both" else (op,):
                pair[name][k] = v
        elif op == "envelope":
            batch[args[0]] = args[1]
        elif op == "remove":
            target,k = args
            (batch if target == "envelope" else pair[target]).pop(k)
        elif op == "raw_append":
            pair["dataset_utf8"] += args[0]
        elif op == "raw_replace":
            pair["dataset_utf8"] = args[0]
        elif op == "rehash" or op == "hash_raw":
            for name in ("manifest","aggregate"):
                pair[name]["sha256"] = digest(pair["dataset_utf8"])
        elif op == "duplicate_pair":
            batch["pairs"].append(copy.deepcopy(pair))
        elif op == "add_pair":
            other = copy.deepcopy(fixtures["base_dataset"])
            other["symbol"], other["dataset_id"] = args
            batch["pairs"].append(make_pair(other, fixtures["base_expected"]))
        else:
            raise ValueError(op)
    return batch

def run(schema, fixtures):
    Draft202012Validator.check_schema(schema)
    assert hashlib.sha256(b"abc").hexdigest() == "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"
    assert digest(canonical(fixtures["base_dataset"])) == fixtures["base_sha256"]
    ids = [c["case_id"] for c in fixtures["cases"]]
    assert len(ids) == len(set(ids))
    rows = []
    for case in fixtures["cases"]:
        actual = check_batch(materialize(fixtures, case), schema)
        rows.append({"case_id": case["case_id"], "expected": case["expected"], "observed": actual, "pass": actual == case["expected"]})
    return rows

if __name__ == "__main__":
    schema = json.loads(Path("27_V16_CONSUMER_ENVELOPE.schema.json").read_text(encoding="utf-8"))
    fixtures = json.loads(Path("28_V16_INTEGRITY_FIXTURES.json").read_text(encoding="utf-8"))
    rows = run(schema, fixtures)
    print(json.dumps(rows, ensure_ascii=False, indent=2))
    assert all(r["pass"] for r in rows)
```


### Reproduction des quatre contrôles de compatibilité
Après l'exécution ou import local du bloc de référence, lire le schéma `market_metrics.v1.schema.json` du dépôt au HEAD V15 référencé plus haut, dans un fichier temporaire monté localement (aucun réseau pendant le test), puis utiliser :

```python
schema = json.loads(Path("27_V16_CONSUMER_ENVELOPE.schema.json").read_text())
fixtures = json.loads(Path("28_V16_INTEGRITY_FIXTURES.json").read_text())
pair = make_pair(fixtures["base_dataset"], fixtures["base_expected"])
v14 = json.loads(Path("24_V14_FIXTURE_REPORT.json").read_text())[0]["fixture"]
v15 = json.loads(Path("22_V15_FIXTURE_REPORT.json").read_text())[0]["fixture"]
mm = Draft202012Validator(json.loads(Path("market_metrics.v1.schema.json").read_text()))
assert check_batch(v14, schema) == "SCHEMA"
assert check_batch(v15, schema) == "SCHEMA"
assert not mm.is_valid(pair["aggregate"])
assert not mm.is_valid(pair["manifest"])
```

## 15_REMAINING_GAP / 16_TODO / 17_RESUME_POINT
V16 documentaire terminée ; child reste OPEN/BLOCKED. NEXT_GO proposé : GO_OWNIT_CRYPTO_RULES_AUDIT_01 — V17, revue de preuves et qualification du gate (pas nouveau GO). Relire parent + initial docs + V16 ; vérification non intrusive des réponses de fond, documenter DQ0-R01–DQ0-R09 et G01–G09 sur pièces seulement. D02 reste reportée. Soumettre pour décision le contrat evidence-only séparé et sa politique de migration/provenance/cutoff de source ; aucun changement registre/MPP/attache, seuil, machine, allocation, stockage réseau, code runtime ni achat. Si aucune réponse de fond ou preuve indépendamment exploitable, maintenir BLOQUÉ, définir une pause/reprise explicite sans relance automatique. L'intégrité des fixtures ne lève aucun gate, aucun backtest ni playbook.

## 12_INVARIANTS
Aucun merge, PR, nouveau GO, achat, signature, wallet, déploiement, runtime, réseau marché, données/stockage réel, export, ouverture machine ou modification MPP/index global. Plans initiaux et quatre JSON V14/V15 préservés.
