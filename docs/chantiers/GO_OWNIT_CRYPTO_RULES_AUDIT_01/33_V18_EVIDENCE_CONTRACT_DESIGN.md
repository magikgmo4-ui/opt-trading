---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V18_EVIDENCE_CONTRACT_DESIGN
doc_type: design_and_offline_validation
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/32_V17_CONTRACT_DECISION_CARD.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/31_V17_GATE_REGISTER.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/34_V18_EVIDENCE_VIEW.schema.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/35_V18_CONTRACT_FIXTURES.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/36_V18_CONTRACT_RESULTS.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/37_V18_DECISION_STATE.json
---

# V18 — Option B approuvée : conception et validation synthétique du contrat evidence-only

Date : 2026-12-31, Montréal. Base distante V17 : `c271d855ef4e08dfd93139696127230d76e6c00e`. Déclencheur explicite de l'opérateur : « Option b », en réponse à la fiche [V17](32_V17_CONTRACT_DECISION_CARD.md). Cette décision valide **seulement la direction de conception B**, sans approbation formelle de classe/nom définitif, licence, collecte, inscription registry, rattachement MPP, hôte, achat ou déploiement. Même enfant et branche parent, aucun nouveau GO.

## 1_MASTER_TARGET / 6_FINAL_TARGET
Qualifier la conception d'un contrat evidence-only séparé de market_metrics.v1 : producteur de preuve synthétique, Data Center steward/validation et vue neutre, Trading Lab lecteur de coût/qualité. Les seules données manipulées sont les fixtures synthétiques V16. Aucun prix ou donnée OWNIT reconstruits, aucun réseau marché, stockage, export, API ou perf.db réellement utilisé. Résultat : contrat candidat et mini-référence de tests en Markdown, pas un module runtime.

## 7_CANONICAL_STATE / 13_ESTABLISHED
- Décision B_DESIGN_ONLY_APPROVED enregistrée dans [état machine-readable V18](37_V18_DECISION_STATE.json) ; A attente n'est plus la direction de conception, mais le blocage opérationnel demeure. Nom candidat `market_cost_evidence.v0` non inscrit/accepté dans les produits, classe proposée distincte. Le contrat de vue candidat a `view_schema_version: 0.1` et `input_envelope_version: 0.3` (versions distinctes).
- 47 fichiers de base, 20 commits en avance sur sot/mainline, aucun retard. Relecture V17, V16 et contrats du dépôt sur ce HEAD. `modules/data_center/contracts/market_metrics.v1.schema.json` et `modules/perf_engine/replay_context_reader.py` inchangés. La classe existante exige un prix/provider et le lecteur une input_class spécifique ; ne pas remplacer son format.
- **45/45 cas V18** synthétiques (5 positifs et 40 rejets attendus), **7/7 contrôles supplémentaires** : rejet V14/V15, enveloppe V16 non consommable directement, incompatibilité dans les deux sens avec market_metrics.v1, absence de prix/raw/données de compte dans vue+reçu, projection déterministe. **50/50 régression V16** identique à la sortie versionnée. 102 contrôles exécutés au total, dont 52 nouveaux V18 et 50 rejoués ; ce ne sont pas des tests CI, d'intégration réelle ou de performance.
- Reçu fourni séparément au consommateur dans le harness, cutoff explicite des fixtures indépendant du batch, pas d'autorité réelle de signature. Données réelles, droits et chaîne de confiance non établis.
- V17 a réévalué 18 gates (9 OWNIT et 9 DQ0), zéro levé. V18 est déclenchée uniquement par décision de conception, pas de nouvelle réponse de fond connue ; supports **non reconsultés** dans cette version, pas de relance. Dernier contrôle V17 H01/D01 ACK_VERIFIED, formulaire wallet bloqué, D02 reportée, G/DQ0 non levés. Pas de réévaluation juridique sans pièces.

## 9_SELECTED_SOLUTION / 10_SELECTED_SETUP — contrat candidat
| Couche | Responsabilité | Artefact/validation |
|---|---|---|
| Producteur de preuve | Projeter la matière première synthétique, valider identité, octets, hash, sémantique temporelle et agrégats | V16 0.3 + check_batch ; cutoff fourni par contexte indépendant |
| Steward Data Center (candidat) | Valider l'enveloppe, séparer source et vue, construire une vue minimale et un reçu de référence | project_view hors ligne ; aucune écriture registry, vue, raw ou ACL |
| Trading Lab | Lire uniquement la vue de coûts/qualité, vérifier schéma, reçu venant du contexte de test, cutoff, compteurs et unicité | check_view hors ligne ; jamais de lecture directe de raw, injection de prix ou perf.db |
| Opérateur | Approuver droits, contrat formel, scope, migration, conditions et machine séparément | GO_PARENT, attache HOLD, host UNASSIGNED, capacité NOT_RUN |

Flux documentaire : enveloppe V16 synthétique -> vérification de la source et du cutoff par l'étape producteur/steward -> projection minimale -> reçu séparé -> check_view read-only. Aucun chemin/endpoint de production créé, aucune persistance. Nom et responsabilités restent candidats jusqu'à approbation de gouvernance.

### Vue consommateur proposée (0.1 / input 0.3)
- En-tête strict : input_class, versions, purpose SYNTHETIC_RESEARCH_ONLY, synthetic=true, rights=HOLD, export_allowed=false, asof_ms fourni indépendamment, batch_sha256, records.
- Chaque enregistrement : dataset_id, source hyperliquid (proxy, pas OWNIT), symbol BTC/ETH/SOL, fenêtre start/end/observed_ms, expected/valid/missing/duplicates, dataset_sha256, spread_bps et unit bps. Pas de dataset_utf8, observations brutes, prix, metrics.price, identifiants utilisateurs, wallet/clé ou données privées. Les records sont triés à la projection par source, symbole, fenêtre et ID.
- Si aucune observation : valid=0, missing=expected, spread_bps=null. Ne jamais substituer zéro ou prix. Moyenne à 4 décimales établie par V16, uniquement convention de fixture ; aucune métrique de coût opérationnelle approuvée.
- Reçu de référence 0.1 séparé : versions/classe, asof, digest du batch d'origine (canonical UTF-8 V16), digest de la vue, nombre de records, fixture_only=true, producer_check=PASS. Le reçu n'est pas transmis ou persisté en runtime dans ce lot. Un changement d'ordre du batch peut changer son hash même si la projection triée reste sémantiquement égale ; ne pas supposer une identité inter-batch sans convention future.
- Producteur refait V16 sur les octets/source et exige cutoff indépendant == asof du batch ; consommateur refuse absence de reçu indépendant, version ou digest non conforme, cutoff incohérent, compteurs/spread/fenêtre incohérents et doublons. Le consommateur ne recalcule pas dataset_sha256 sans raw ; il compare la vue au reçu **issu du contexte de test indépendant**. L'authentification/autorité du reçu et du cutoff, chaîne de confiance, intégrité stockage/transport et ACL réelles devront être conçues et validées séparément. Si un acteur remplace simultanément la vue et un reçu prétendument fiable, la cohérence des hash seule ne détecte pas la falsification.

### Migration / fail-closed
| Entrée | Verdict V18 |
|---|---|
| V14 0.1 / V15 0.2 | ARCHIVE_ONLY ; rejetées par project_view sur fixtures historiques réelles du dépôt ; pas d'invention de bytes, provenance ou cutoff |
| V16 0.3 | SYNTHETIC_INPUT_ONLY ; passe après validation complète, jamais en vue directe |
| market_metrics.v1 | Incompatible dans les deux sens ; fixture de l'ancien contrat avec prix arbitraire utilisée seulement pour vérifier le rejet, pas importée |
| Futur format production | NEW_CONTRACT_REQUIRED ; droits, provenance/horloge, critères gestion de versions, trust/ACL, revue et affectation séparées, pas de migration implicite |

Tous les flags fictifs restent HOLD/false ; ne jamais promouvoir des fixtures via un changement de flags. Politique réelle de rétention, qualité, budget, horloge et preuve de source non approuvée. Aucun seuil nouveau adopté. Pas de MPP/PF/registry modifié.

## Cohérence documentaire
9/9 assertions de clôture documentaire : cas 45/45, 7/7 contrôles, 50/50 régression, décision B explicite limitée à la conception, tous gates et permissions HOLD/false, scope cumulatif exact 52 fichiers, 144 liens relatifs résolus dans le lot, documents initiaux/artefacts historiques vérifiés préservés, périmètre OWNIT seul. Aucun test CI ou runtime.

## Preuves et hashes
| Fichier | SHA-256 |
|---|---|
| [Schema vue et reçu candidat](34_V18_EVIDENCE_VIEW.schema.json) | `52df0fda165abb57b28ef9126aaef28127785c68e0b61aa7c6c714dcb8b964c3` |
| [Fixtures](35_V18_CONTRACT_FIXTURES.json) | `1346b7215f41b5732f2061581852405caa9a8885bc6fd8de62c7368cec79346b` |
| [Résultats et exemple synthétique](36_V18_CONTRACT_RESULTS.json) | `ec7524c516a93b688b9ecde84c991f0c5cbd15005ecc67c2aae6003dfdd1c896` |

Le résultat contient les 45 lignes, les 7 assertions tenant compte de la vraie définition market_metrics.v1, la régression V16 et un exemple de projection/receipt distincts en mémoire. Les fichiers V14–V17 restent des preuves historiques inchangées sauf pointeurs de suivi explicitement actualisés ; le registre 31 V17 reste snapshot des 18 gates au moment V17, voir PARENT_STATE pour décision B.

## 8_VALIDATED_PLAN — reproductibilité hors ligne
Récupérer dans le dossier de travail temporaire les fichiers 27/28/29 V16, les fichiers 24 V14 et 22 V15, le schéma market_metrics.v1 du dépôt au commit d'entrée V17 (fichier `modules/data_center/contracts/market_metrics.v1.schema.json`, copié en local sous ce nom sans connexion durant le test), les fichiers 34/35 V18. Extraire le bloc Python du [rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md) en supprimant seulement son bloc final `if __name__ == "__main__":`, puis concaténer le bloc V18 ci-dessous dans un fichier temporaire et exécuter hors ligne avec jsonschema. Aucun module source du projet créé. Le bloc produit les 45 résultats ; les contrôles additionnels suivent.

```python
# Offline reference only. Run after loading the V16 code block
# (canonical, digest, check_batch and materialize) in this namespace.
import copy
import json
from pathlib import Path
from jsonschema import Draft202012Validator

def project_view(batch, trusted_cutoff, v16_schema):
    if type(trusted_cutoff) is not int or trusted_cutoff < 0:
        return "PRODUCER_CUTOFF", None, None
    verdict = check_batch(batch, v16_schema)
    if verdict != "PASS":
        return "UPSTREAM_" + verdict, None, None
    if batch["asof_ms"] != trusted_cutoff:
        return "PRODUCER_CUTOFF", None, None
    records = []
    for pair in batch["pairs"]:
        m, a = pair["manifest"], pair["aggregate"]
        record = {k:m[k] for k in ("dataset_id","source","symbol","start_ms","end_ms","observed_ms","expected","valid","missing","duplicates","unit")}
        record["dataset_sha256"] = m["sha256"]
        record["spread_bps"] = a["spread_bps"]
        records.append(record)
    records.sort(key=lambda r:(r["source"],r["symbol"],r["start_ms"],r["end_ms"],r["dataset_id"]))
    view = {"input_class":"market_cost_evidence.v0","view_schema_version":"0.1",
            "input_envelope_version":"0.3","purpose":"SYNTHETIC_RESEARCH_ONLY",
            "synthetic":True,"rights":"HOLD","export_allowed":False,
            "asof_ms":trusted_cutoff,"batch_sha256":digest(canonical(batch)),"records":records}
    # Receipt passed separately in memory by the fixture harness only.
    # It is NOT a signature or evidence of a trusted production producer.
    receipt = {"receipt_version":"0.1","producer_check":"PASS","fixture_only":True,
               "input_class":view["input_class"],"view_schema_version":view["view_schema_version"],
               "input_envelope_version":view["input_envelope_version"],
               "asof_ms":trusted_cutoff,"batch_sha256":view["batch_sha256"],
               "view_sha256":digest(canonical(view)),"record_count":len(records)}
    return "PASS", view, receipt

def check_view(view, receipt, trusted_cutoff, view_schema):
    if not Draft202012Validator(view_schema).is_valid(view):
        return "VIEW_SCHEMA"
    if receipt is None:
        return "RECEIPT_REQUIRED"
    receipt_schema = {"$schema":view_schema["$schema"],"$defs":view_schema["$defs"],"$ref":"#/$defs/receipt"}
    if not Draft202012Validator(receipt_schema).is_valid(receipt):
        return "RECEIPT_SCHEMA"
    if type(receipt["record_count"]) is not int or type(receipt["asof_ms"]) is not int:
        return "RECEIPT_SCHEMA"
    if type(trusted_cutoff) is not int or trusted_cutoff < 0 or type(view["asof_ms"]) is not int or view["asof_ms"] != trusted_cutoff:
        return "CONSUMER_CUTOFF"
    if any(receipt[k] != view[k] for k in ("input_class","view_schema_version","input_envelope_version","asof_ms","batch_sha256")) or receipt["record_count"] != len(view["records"]) or receipt["view_sha256"] != digest(canonical(view)):
        return "RECEIPT_MISMATCH"
    ids, windows, digests = set(), set(), set()
    for rec in view["records"]:
        if any(type(rec[k]) is not int for k in ("start_ms","end_ms","observed_ms","expected","valid","missing","duplicates")):
            return "VIEW_SCHEMA"
        if not rec["start_ms"] < rec["end_ms"] <= rec["observed_ms"] <= trusted_cutoff:
            return "VIEW_TIME"
        if rec["valid"] + rec["missing"] != rec["expected"] or rec["duplicates"] != 0:
            return "VIEW_COUNT"
        if (rec["valid"] == 0) != (rec["spread_bps"] is None):
            return "VIEW_SPREAD"
        window = (rec["source"], rec["symbol"], rec["start_ms"], rec["end_ms"])
        if rec["dataset_id"] in ids or window in windows or rec["dataset_sha256"] in digests:
            return "VIEW_DUPLICATE"
        ids.add(rec["dataset_id"]); windows.add(window); digests.add(rec["dataset_sha256"])
    return "PASS"

def run_v18(v16_schema, v16_fixtures, view_schema, fixtures):
    Draft202012Validator.check_schema(view_schema)
    source_cases = {c["case_id"]:c for c in v16_fixtures["cases"]}
    out = []
    for case in fixtures["cases"]:
        batch = materialize(v16_fixtures, source_cases[case["input_case"]])
        producer_cutoff = case["fixture_cutoff_ms"]  # explicit independent fixture input
        consumer_cutoff = case["fixture_cutoff_ms"]
        for op,*a in case["mutations"]:
            if op=="cutoff": producer_cutoff=a[0]
            elif op=="consumer_cutoff": consumer_cutoff=a[0]
        result, view, receipt = project_view(batch, producer_cutoff, v16_schema)
        if result=="PASS":
            for op,*a in case["mutations"]:
                if op in ("cutoff","consumer_cutoff"): continue
                if op=="view": view[a[0]]=a[1]
                elif op=="record": view["records"][a[0]][a[1]]=a[2]
                elif op=="remove_record": view["records"][a[0]].pop(a[1])
                elif op=="receipt": receipt[a[0]]=a[1]
                elif op=="receipt_replace": receipt=a[0]
                elif op=="recompute_test_receipt":
                    # Test-only isolation of semantic checks; replacing a trusted
                    # receipt is NOT permitted in a future production system.
                    receipt["view_sha256"]=digest(canonical(view))
                else: raise ValueError(op)
            result=check_view(view, receipt, consumer_cutoff, view_schema)
        out.append({"case_id":case["case_id"],"expected":case["expected"],"observed":result,"pass":result==case["expected"]})
    assert len(out)==len({r["case_id"] for r in out})
    return out

def load_json(name):
    return json.loads(Path(name).read_text(encoding="utf-8"))

if __name__ == "__main__":
    s16=load_json("27_V16_CONSUMER_ENVELOPE.schema.json")
    f16=load_json("28_V16_INTEGRITY_FIXTURES.json")
    schema=load_json("34_V18_EVIDENCE_VIEW.schema.json")
    fixtures=load_json("35_V18_CONTRACT_FIXTURES.json")
    rows=run_v18(s16,f16,schema,fixtures)
    print(json.dumps(rows,ensure_ascii=False,indent=2))
    assert all(r["pass"] for r in rows)
```

### Contrôles additionnels (après chargement de la référence)
```python
s16=load_json("27_V16_CONSUMER_ENVELOPE.schema.json")
f16=load_json("28_V16_INTEGRITY_FIXTURES.json")
schema=load_json("34_V18_EVIDENCE_VIEW.schema.json")
legacy14=load_json("24_V14_FIXTURE_REPORT.json")[0]["fixture"]
legacy15=load_json("22_V15_FIXTURE_REPORT.json")[0]["fixture"]
assert run(s16,f16)==load_json("29_V16_INTEGRITY_RESULTS.json")
base=materialize(f16,next(c for c in f16["cases"] if c["case_id"]=="valid_btc"))
status,view,receipt=project_view(base,1200,s16)
assert status=="PASS"
old_schema=Draft202012Validator(load_json("market_metrics.v1.schema.json"))
old_fixture={"input_class":"market_metrics.v1","provider_id":"coingecko_public_api","symbol":"BTC/USDT","produced_at":"1970-01-01T00:00:00Z","metrics":{"price":1}}
checks={
 "legacy_v14_rejected":project_view(legacy14,1200,s16)[0]=="UPSTREAM_SCHEMA",
 "legacy_v15_rejected":project_view(legacy15,1200,s16)[0]=="UPSTREAM_SCHEMA",
 "raw_v16_not_a_consumer_view":not Draft202012Validator(schema).is_valid(base),
 "v18_view_not_market_metrics":not old_schema.is_valid(view),
 "old_market_metrics_not_v18_view":old_schema.is_valid(old_fixture) and not Draft202012Validator(schema).is_valid(old_fixture),
 "view_and_receipt_no_raw_price_or_accounts":all(k not in canonical(view)+canonical(receipt) for k in ["dataset_utf8","observations","price","metrics","wallet","api_key"]),
 "projection_deterministic":project_view(base,1200,s16)==(status,view,receipt)
}
assert all(checks.values())
```

## 14_HYPOTHESIS / 15_REMAINING_GAP
Direction de conception approuvée uniquement ; authentification source/reçu/cutoff, ACL, stockage, migration réellement autorisée, version définitive, responsabilités et tests d'intégration restent à approuver. La classe candidate est distincte, aucun contrat produit formel accepté. DQ0 et G01–G09 inchangés, collecte/achat/playbook HOLD/NO GO. Pas de données ou performance réelles évaluées. Aucun CI exécuté/attesté par ce test documentaire.

## 16_TODO / 17_RESUME_POINT
V18 conception documentaire terminée. NEXT_GO : **WAIT_EVIDENCE_OR_EXPLICIT_FORMAL_GOVERNANCE_REVIEW**, même enfant OPEN/BLOCKED. Pas de V19 automatique. Reprendre sur pièces nouvelles de fond H01/D01 (ou preuves primaires autorisées) ou autorisation explicite d'une revue de gouvernance du contrat sur papier, sans écriture réelle. Qualifier gates sur preuves. Un simple nouvel accusé, le temps écoulé ou une demande de répéter sans nouvelle preuve/décision ne débloque rien. En cas de droits incompatibles : STOP_SOURCE, arbitrage externe seulement sur choix opérateur. Le choix B ne permet aucun appel réseau marché, achat, stockage réel, export, backtest ou attache. MPP/registry/host inchangés ; aucune relance ni tâche automatique.

## 18_TO_DOCUMENT / 19_TO_REMEMBER
Décision B conception approuvée + chaîne de preuves synthétique + contrats séparés + NEXT conditionnel. Conserver les preuves V16/V17 et plan initial.
