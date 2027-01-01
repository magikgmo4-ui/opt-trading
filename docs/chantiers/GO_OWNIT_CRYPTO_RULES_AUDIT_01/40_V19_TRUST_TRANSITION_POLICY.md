---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V19_TRUST_POLICY
doc_type: candidate_policy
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
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/37_V18_DECISION_STATE.json
---

# V19 — chaîne de confiance et politique de transition candidate

Statut : DOCUMENTARY_SYNTHETIC_NOT_RUNTIME_ACL. [Arbitrage](39_V19_GOVERNANCE_ARBITRATION.json) / [revue](38_V19_FORMAL_GOVERNANCE_REVIEW.md). Aucun mécanisme de signature, secret, backend ou vérificateur déployé.

## Chaîne de confiance proposée (pas une preuve)
1. Source et droits : identité/entité, produit/transport, version des Terms/licence, portée d'accès, finalités, rétention/dérivés/partage, juridiction, état DQ0 et preuve datée. Les droits ne se déduisent ni d'un SDK MIT ni de l'accessibilité d'une API.
2. Collecte autorisée future : identifiant source et version collecteur, type et timestamp source, observation UTC, horloge et qualité mesurées, capture/digest des octets bruts uniquement si droits autorisent leur conservation, manifeste immuable. En absence de droits ou provenance : fail closed ; pas de persistance, pas de copie, pas de fallback silencieux.
3. Cutoff de décision : fourni par une autorité/horloge distincte et lié au contexte de consommation ; ne pas dériver de max(observed_at), du dataset ou de l'heure actuelle rejouée. Contrôler source time et observed time, retards et fenêtres ; empêcher fuite d'information future.
4. Steward : normalisation versionnée ; recomputation digest des octets/manifestes/agrégats, reçu contenant classe/version, source/manifest, empreinte vue, cutoff, politique de droits/portée et identité du vérificateur. Séparer l'émetteur de la preuve brute du vérificateur. Reçu V18 in-memory non authentifié ; la production exige signature vérifiée sous identité attestée/trust store, politique de sérialisation et signature explicitement choisies, clé/rotation/révocation/audience/expiration ; aucun choix cryptographique opérationnel ici.
5. Consommateur : preuve minimale sans prix/raw ; vérifier identité, signature, portée, version, digest, cutoff, validité temporelle et statut de révocation via source de confiance indépendante. Empêcher rejeu par contexte/id et fenêtre ; erreurs → HOLD + audit sans fuite. Pas de fallback vers market_metrics.v1 ni exécution, score trading ou recommandations.
6. Rétention et ACL : accès least privilege, séparation des environnements, suppression/expiration, traitement des preuves révoquées et copies dérivées selon autorisation, journal sans donnée interdite. Les droits d'export et l'autorisation d'export sont distincts. La présence d'un digest ne démontre pas l'origine d'un dataset.

## Politique de décision abstraite
Les booléens représentent des décisions ou preuves explicitement vérifiées par les autorités compétentes ; une assertion non vérifiée n'est pas suffisante. La portée de ATTACH est une décision structurelle documentaire ultérieure **limitée au scope approuvé**, qui ne confère aucun droit de données. IMPLEMENT signifie autorisation ultérieure d'un lot de conception/implémentation isolée ; COLLECT suppose acceptation et autorisation runtime explicites supplémentaires. Les conditions restent nécessaires, non suffisantes pour exécuter effectivement un GO. FINANCIAL est toujours refusé ici, même si les gates OWNIT étaient levés et une autorisation financière annoncée : autre GO obligatoire.

Reproduction des 22 scénarios enregistrés dans le JSON adjacent, Python standard, sans réseau (l'exécution V19 a utilisé une fonction JS équivalente, les valeurs attendues ont été fixées avant évaluation) :

```python
import json
from pathlib import Path

d = json.loads(Path("39_V19_GOVERNANCE_ARBITRATION.json").read_text(encoding="utf-8"))
p = d["policy"]

def evaluate(s, action):
    def yes(*keys):
        return all(s.get(k) is True for k in keys)
    doc = yes("review_authorized", "design_approved")
    formal = doc and yes("governance_approved", "scope_approved", "attachment_authorized")
    build = formal and yes("rights_verified", "implementation_authorized") and s.get("revoked") is False
    data = build and yes("acceptance_pass", "runtime_authorized")
    consume = data and yes("receipt_verified", "cutoff_verified")
    return {
        "REVIEW": doc, "ATTACH": formal, "IMPLEMENT": build,
        "COLLECT": data, "CONSUME": consume,
        "EXPORT": consume and yes("export_authorized", "export_rights_verified"),
        "FINANCIAL": False,
    }.get(action, False)

for case in p["fixtures"]:
    actual = evaluate(p["current_inputs"] | case["overrides"], case["action"])
    assert actual is case["expected"] is case["actual"], case["id"]
for action, expected in p["current_decisions"].items():
    assert evaluate(p["current_inputs"], action) is expected
print(f'{len(p["fixtures"])}/{len(p["fixtures"])} PASS')
```

Résultat 22/22 (cas positifs futurs hypothétiques, négatifs, valeur truthy non booléenne, révocation, reçu/cutoff manquants). Le contrôle n'évalue ni signatures, ACL effectives, conformité juridique ni comportement réseau. Toutes les permissions opérationnelles courantes restent false. Aucun GO runtime, aucun déploiement, aucune donnée de marché.
