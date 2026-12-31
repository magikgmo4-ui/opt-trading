---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_PREFLIGHT_FIXTURE_REPORT
doc_type: audit_offline_fixture_report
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

# V8 — preuve de tests de référence hors ligne

31 décembre 2026. Python 3.12.16, jsonschema 4.26.0 préinstallés, exécution transitoire dans environnement de travail de l'assistant, **pas sur Student**. Schéma Draft 2020-12 vérifié ; 86/86 assertions convergentes : 38 observations synthétiques, 24 formes/budget HTTP/WS, 24 décisions de blocage de tentative réseau. Aucune donnée réelle ni connexion marché. Les cas positifs de forme ne signifient pas autorisation d'appel.

| Famille | Effectif |
|---|---:|
| PASS | 10 |
| SCHEMA_REJECT | 16 |
| SEMANTIC_REJECT | 11 |
| MODE_REJECT | 1 |
| SHAPE_ONLY_OK | 7 |
| DENY_SHAPE | 11 |
| DENY_BUDGET | 6 |
| HOLD | 24 |

## Résultats
| ID | Attendu | Obtenu |
|---|---|---|
| S01 | PASS | PASS |
| S02 | PASS | PASS |
| S03 | PASS | PASS |
| S04 | PASS | PASS |
| S05 | PASS | PASS |
| S06 | PASS | PASS |
| S07 | PASS | PASS |
| S08 | SCHEMA_REJECT | SCHEMA_REJECT |
| S09 | SCHEMA_REJECT | SCHEMA_REJECT |
| S10 | SCHEMA_REJECT | SCHEMA_REJECT |
| S11 | SCHEMA_REJECT | SCHEMA_REJECT |
| S12 | SCHEMA_REJECT | SCHEMA_REJECT |
| S13 | SCHEMA_REJECT | SCHEMA_REJECT |
| S14 | SCHEMA_REJECT | SCHEMA_REJECT |
| S15 | SCHEMA_REJECT | SCHEMA_REJECT |
| S16 | SCHEMA_REJECT | SCHEMA_REJECT |
| S17 | SCHEMA_REJECT | SCHEMA_REJECT |
| S18 | SCHEMA_REJECT | SCHEMA_REJECT |
| S19 | SCHEMA_REJECT | SCHEMA_REJECT |
| S20 | SCHEMA_REJECT | SCHEMA_REJECT |
| S21 | SCHEMA_REJECT | SCHEMA_REJECT |
| S22 | SCHEMA_REJECT | SCHEMA_REJECT |
| S23 | SCHEMA_REJECT | SCHEMA_REJECT |
| S24 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S25 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S26 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S27 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S28 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S29 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S30 | PASS | PASS |
| S31 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S32 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S33 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S34 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S35 | PASS | PASS |
| S36 | MODE_REJECT | MODE_REJECT |
| S37 | SEMANTIC_REJECT | SEMANTIC_REJECT |
| S38 | PASS | PASS |
| P01 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P02 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P03 | DENY_SHAPE | DENY_SHAPE |
| P04 | DENY_SHAPE | DENY_SHAPE |
| P05 | DENY_SHAPE | DENY_SHAPE |
| P06 | DENY_SHAPE | DENY_SHAPE |
| P07 | DENY_SHAPE | DENY_SHAPE |
| P08 | DENY_SHAPE | DENY_SHAPE |
| P09 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P10 | DENY_BUDGET | DENY_BUDGET |
| P11 | DENY_BUDGET | DENY_BUDGET |
| P12 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P13 | DENY_BUDGET | DENY_BUDGET |
| P14 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P15 | DENY_SHAPE | DENY_SHAPE |
| P16 | DENY_SHAPE | DENY_SHAPE |
| P17 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P18 | DENY_SHAPE | DENY_SHAPE |
| P19 | DENY_SHAPE | DENY_SHAPE |
| P20 | DENY_BUDGET | DENY_BUDGET |
| P21 | DENY_BUDGET | DENY_BUDGET |
| P22 | DENY_SHAPE | DENY_SHAPE |
| P23 | SHAPE_ONLY_OK | SHAPE_ONLY_OK |
| P24 | DENY_BUDGET | DENY_BUDGET |
| G-P01 | HOLD | HOLD |
| G-P02 | HOLD | HOLD |
| G-P03 | HOLD | HOLD |
| G-P04 | HOLD | HOLD |
| G-P05 | HOLD | HOLD |
| G-P06 | HOLD | HOLD |
| G-P07 | HOLD | HOLD |
| G-P08 | HOLD | HOLD |
| G-P09 | HOLD | HOLD |
| G-P10 | HOLD | HOLD |
| G-P11 | HOLD | HOLD |
| G-P12 | HOLD | HOLD |
| G-P13 | HOLD | HOLD |
| G-P14 | HOLD | HOLD |
| G-P15 | HOLD | HOLD |
| G-P16 | HOLD | HOLD |
| G-P17 | HOLD | HOLD |
| G-P18 | HOLD | HOLD |
| G-P19 | HOLD | HOLD |
| G-P20 | HOLD | HOLD |
| G-P21 | HOLD | HOLD |
| G-P22 | HOLD | HOLD |
| G-P23 | HOLD | HOLD |
| G-P24 | HOLD | HOLD |

## Reproductibilité documentaire
La référence ci-dessous est le code de vérification effectivement exécuté, conservé en bloc Markdown (pas de module runtime, pas de job). Pour une reproduction hors ligne dans un environnement déjà équipé de jsonschema, construire l'objet bundle en lisant les trois JSON [14](14_MARKET_DATA_PREFLIGHT_POLICY.json), [15](15_MARKET_DATA_OBSERVATION.schema.json), [16](16_MARKET_DATA_PREFLIGHT_FIXTURES.json), avec les clés policy, schema, fixtures. Aucune requête réseau. Le contrôle de forme/budget est un modèle sur fixtures et non un client réseau ; pas de test d'égress, de parsing brut, de projection des champs privés, de socket, de débit, de persistance ou de machine. Le HOLD est une décision de référence, pas une ACL installée. Aucune promesse de fiabilité réelle.

```python
import json
# bundle = {"policy": ..., "schema": ..., "fixtures": ...}
from decimal import Decimal as D
from math import ceil
from jsonschema import Draft202012Validator
P=bundle["policy"]
Draft202012Validator.check_schema(bundle["schema"])
v=Draft202012Validator(bundle["schema"])
intervals={"1m":60000,"5m":300000,"15m":900000,"1h":3600000,"4h":14400000}
def record(r):
    if not v.is_valid(r): return "SCHEMA_REJECT"
    if r["origin"]!="SYNTHETIC": return "MODE_REJECT"
    p,t,s,a=r["payload"],r["event_type"],r["source_ts_ms"],r["receive_ts_ms"]
    ok=s is None or s<=a
    def level(l):
        return D(l["px"])>0 and D(l["sz"])>0 and l["n"]>0
    if t=="book_snapshot":
        b,q=p["bids"],p["asks"]
        bp,ap=[D(l["px"]) for l in b],[D(l["px"]) for l in q]
        ok=ok and all(level(l) for l in b+q) and all(x>y for x,y in zip(bp,bp[1:])) and all(x<y for x,y in zip(ap,ap[1:])) and bp[0]<ap[0] and a-s<=2000
    elif t=="bbo":
        ok=ok and level(p["bid"]) and level(p["ask"]) and D(p["bid"]["px"])<D(p["ask"]["px"]) and a-s<=2000
    elif t=="trade_print":
        ok=ok and D(p["px"])>0 and D(p["sz"])>0
    elif t=="market_context":
        ok=ok and D(p["mark_px"])>0 and D(p["oracle_px"])>0 and (p["mid_px"] is None or D(p["mid_px"])>0)
    elif t=="ohlcv":
        o,h,l,c=[D(p[k]) for k in ("o","h","l","c")]
        n=intervals[p["interval"]]
        ok=ok and p["final"] and min(o,h,l,c)>0 and h>=max(o,l,c) and l<=min(o,h,c) and p["open_ts_ms"]%n==0 and p["close_ts_ms"]==p["open_ts_ms"]+n-1 and s==p["close_ts_ms"] and a>p["close_ts_ms"]
    return "PASS" if ok else "SEMANTIC_REJECT"
def request(q):
    b=q["body"]; symbols=P["source"]["symbols"]
    def keys(d, *k): return isinstance(d,dict) and set(d)==set(k)
    def window(d): return all(type(d.get(k)) is int and d[k]>=0 for k in ("startTime","endTime")) and d["startTime"]<=d["endTime"]
    wt=0; reserve=None
    if q["protocol"]=="HTTP":
        if q["url"]!=P["source"]["http"]["url"] or q["method"]!="POST": return "DENY_SHAPE"
        t=b.get("type")
        if t in ("meta","metaAndAssetCtxs") and keys(b,"type"): wt=20
        elif t=="l2Book" and keys(b,"type","coin") and b["coin"] in symbols: wt=2
        elif t=="fundingHistory" and keys(b,"type","coin","startTime","endTime") and b["coin"] in symbols and window(b):
            reserve=500; wt=20+ceil(reserve/20)
        elif t=="candleSnapshot" and keys(b,"type","req") and keys(b["req"],"coin","interval","startTime","endTime") and b["req"]["coin"] in symbols and b["req"]["interval"] in intervals and window(b["req"]):
            reserve=5000; wt=20+ceil(reserve/60)
        else: return "DENY_SHAPE"
    elif q["protocol"]=="WS":
        if q["url"]!=P["source"]["ws"]["url"] or q["method"] is not None: return "DENY_SHAPE"
        if b.get("method")=="ping" and keys(b,"method"): pass
        elif b.get("method") in ("subscribe","unsubscribe") and keys(b,"method","subscription") and keys(b["subscription"],"type","coin") and b["subscription"]["type"] in P["source"]["ws"]["channels"] and b["subscription"]["coin"] in symbols: pass
        else: return "DENY_SHAPE"
    else: return "DENY_SHAPE"
    if not q["ip_budget_confirmed"] or type(q["remaining"]) is not int or not 0<=q["remaining"]<=120 or wt>q["remaining"] or (reserve is not None and q["max_items"]!=reserve): return "DENY_BUDGET"
    return "SHAPE_ONLY_OK"
def network_intent(q):
    if not P["network_enabled"] or not P["permissions"]["collect_live"]: return "HOLD"
    return request(q)
results=[]
for name,fn,key in [("records",record,"record"),("requests",request,None)]:
    for x in bundle["fixtures"][name]:
        actual=fn(x[key] if key else x)
        results.append({"id":x["id"],"expected":x["expected"],"actual":actual})
for x in bundle["fixtures"]["requests"]:
    results.append({"id":"G-"+x["id"],"expected":"HOLD","actual":network_intent(x)})
print(json.dumps({"results":results,"total":len(results),"passed":sum(x["expected"]==x["actual"] for x in results)}))

```

[Préflight](13_COLLECTOR_PREFLIGHT_STUDENT_LAB.md) · [Droits](12_HYPERLIQUID_DATA_RIGHTS_DQ0.md)
