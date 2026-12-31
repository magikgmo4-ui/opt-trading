---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_V13_V15_CANONICAL_SYNC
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
  - rules_audit
  - data_quality
surface: chantier
source_kind: canonical
updated_at: 2026-12-31
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/NEXT.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/21_V15_CONSUMER_SCHEMA.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/22_V15_FIXTURE_REPORT.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/23_V14_CONSUMER_SCHEMA.json
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/24_V14_FIXTURE_REPORT.json
---

# V15_SYNC_GIT_CANONICAL_01 — consolidation V13–V15

> **État V16 prioritaire :** snapshot historique conservé ; ne pas exécuter les anciens points de reprise ni demander un nouvel envoi H01. H01_EMAIL/D01 ACK_VERIFIED, formulaire wallet non soumis, Student CLOSED_FINAL, DQ0 HOLD et attache HOLD. Reprendre [NEXT](NEXT.md), [Rapport V16](26_V16_CANONICAL_RECONCILIATION_INTEGRITY.md).
Date : 2026-12-31 (Montréal). Base distante V12 : `2d76b4042cc4f3f0e2c64f075281a960a3f32a94`. Branche parent uniquement.

## 13_ESTABLISHED
- V13 : cadrage consommateur de recherche/evidence-only Trading Lab ; collecteur externe envisagé comme support P3, Data Center éventuel contrat producteur/consommateur. Synthèse rétrospective des échanges, aucun artefact V13 autonome ni test V13 livré. Concordant avec [V9](19_V9_ATTACHMENT_CONDITIONAL_IMPLEMENTATION.md). Contrat formel, scope et attache non approuvés ; aucun accès brut, perf.db, stockage ou transfert réel.
- V14 : revue du MPP Trading Lab (absence de collecteur historique explicitement défini, constat également dans V9) ; schéma candidat 0.1 et rapport de 32 fixtures synthétiques. Source hyperliquid, BTC/ETH/SOL, cost_aggregate, bps, synthetic=true, rights=HOLD, export_allowed=false, rejet des propriétés inconnues ; contrôle temporel, valid/expected, spread null si aucune observation.
- V15 : schéma candidat 0.2, ajoute quality_manifest, dataset_id, sha256, duplicates, missing ; vérifie forme du digest, cohérence effectifs, rejet doublons et lookahead as-of dans le validateur hors ligne. Data Center identifié lors de V15 comme candidat ; absence de résultat pour data_quality_manifest lors de cette recherche ne prouve pas absence de contrat. Compatibilité non établie.
- Les deux schémas JSON valides Draft 2020-12. Le patch d'origine ne contient que quatre nouveaux JSON : git apply --check puis application sur dépôt temporaire vide PASS ; quatre chemins absents de la branche V12 vérifiés via GitHub. Les JSON V14 indépendants (versions Library courantes 1) correspondent octet pour octet aux blobs du patch, à l'ajout du LF terminal près ; les blobs du patch sont conservés sans réécriture.
- Rejeu indépendant V14 32/32 et V15 42/42 PASS (74/74) avec jsonschema, règles interchamps et contrôles lot détaillés ci-après. V5–V8 : 217 contrôles historiques synthétiques ; total historique 291, dont 74 rejoués ici, pas une régression globale ni tests marché.
- H01_EMAIL / D01 = ACK_VERIFIED au dernier contrôle V12 ; aucun nouvel examen Gmail pendant cette synchronisation. H01 formulaire wallet obligatoire non soumis. D02 AMF reportée et non complète. G01–G09 et R01–R09 ouverts ; DQ0 HOLD.

## Provenance des fichiers
| Fichier | SHA-256 des octets |
|---|---|
| GO_OWNIT_V15.patch (Library version 0, 50291 octets) | `20713e7532180cd400ddd4db37176d97824226aba759a6bde2a45425981cf778` |
| v14_consumer_schema.json (Library version 1) | `d5d04d298700c7465164b35c8ab4972417efc4153ae2fc4012adec01bdc92aa6` |
| v14_fixture_report.json (Library version 1) | `66a428ee9820b44caa9af521add91f377a6bd7fab95096bf40130d67caa40ec7` |
| [21_V15_CONSUMER_SCHEMA.json](21_V15_CONSUMER_SCHEMA.json) | `d97ef847b468c8058be2d99d3b8b380aa9dc077925ad905e4f3b1a24a863c944` |
| [22_V15_FIXTURE_REPORT.json](22_V15_FIXTURE_REPORT.json) | `bf3b8dee75467d5db9a8c78847ecd57705ee660d6630164bd04f7fb21e3565d7` |
| [23_V14_CONSUMER_SCHEMA.json](23_V14_CONSUMER_SCHEMA.json) | `26d82a445a833f5266caa4f2418a51bad00858219aea5d286fd601bfb09d75e9` |
| [24_V14_FIXTURE_REPORT.json](24_V14_FIXTURE_REPORT.json) | `29ed393a6e9490436cf48a22e5a51bec3acf3b759f29b83f563af4c35d2450b2` |

## 14_HYPOTHESIS / 15_REMAINING_GAP
- Les schémas sont des propositions de fixtures, pas des contrats MPP acceptés, ni une permission d'export. Le SHA-256 des fichiers ci-dessus est vérifié ; en revanche les champs sha256 des fixtures n'ont été validés que syntaxiquement, pas contre les octets d'un dataset sous-jacent. Aucun test corruption ou pair manifeste/agrégat réel, pas de preuve de provenance effective.
- Les contrôles interchamps, as-of et unicité ne sont pas tous encodables par le seul schéma : un validateur séparé est nécessaire. Pour les trois lots V15 sans champ asof explicite, le rejeu prend le maximum des observed_ms du lot ; pas un contrat de temps validé.
- Seuil V7 proposé 99 % L2 ; suggestion 99,5 % V13 non approuvée, ne remplace pas V7. Toutes les valeurs pilote restent hypothèses ; aucune performance réelle mesurée.
- Data Center / Trading Lab : vérifier contrats et scope, aucune attache approuvée. Student CLOSED_FINAL exclu, host UNASSIGNED, capacité NOT_RUN. GO_PARENT conservé.
- Droits de collecte/conservation/usage/transfert et territoire, pacte funded, Risk Disclosure, divergences contractuelles et checkout non résolus. Aucune évolution réglementaire ou affirmation de droit dans cette synchronisation.

## Reproductibilité (documentation, non runtime)
Dans le répertoire du présent rapport, avec Python et jsonschema déjà disponibles, exécuter l'extrait suivant hors ligne. Aucun accès réseau, aucune écriture de données. Résultat observé 32/32 + 42/42.

```python
import json
from pathlib import Path
from jsonschema import Draft202012Validator
p = Path('.')
def load(name):
    return json.loads((p/name).read_text())
def check(v, f, version, asof=None):
    if not v.is_valid(f):
        return False
    if not (f['start_ms'] < f['end_ms'] <= f['observed_ms']):
        return False
    if f['valid'] > f['expected']:
        return False
    if version == 14:
        return (f['valid'] == 0) == (f['spread_bps'] is None)
    if not (f['observed_ms'] <= asof and f['valid'] + f['missing'] == f['expected'] and f['duplicates'] == 0):
        return False
    return (f['kind'] == 'quality_manifest' or f['valid'] == 0) == (f['spread_bps'] is None)
for ver, sch, report, n in [(14,'23_V14_CONSUMER_SCHEMA.json','24_V14_FIXTURE_REPORT.json',32),(15,'21_V15_CONSUMER_SCHEMA.json','22_V15_FIXTURE_REPORT.json',42)]:
    schema=load(sch)
    Draft202012Validator.check_schema(schema)
    v=Draft202012Validator(schema)
    rows=load(report)
    assert len(rows)==n and len({r['case'] for r in rows})==n
    for r in rows:
        if 'fixture' in r:
            result=check(v,r['fixture'],ver,r.get('asof'))
        else:
            fs=r['fixtures']
            asof=max(f['observed_ms'] for f in fs)
            keys=[tuple(f[k] for k in ('source','symbol','kind','start_ms','end_ms')) for f in fs]
            result=all(check(v,f,ver,asof) for f in fs) and len(keys)==len(set(keys))
        assert result == r['expected'] == r['observed'] and r.get('pass',r.get('passed')) is True, r['case']
    print(f'V{ver}: {n}/{n} PASS independent replay')
```

## 16_TODO / 17_RESUME_POINT
NEXT_GO : GO_OWNIT_CRYPTO_RULES_AUDIT_01 — V16 (continuation documentaire hors ligne, OPEN/BLOCKED)
1. Reprendre le parent, les initial docs et le rapport V13–V15 ; vérifier les réponses de fond H01/D01 sans relance, qualifier droits/territoire et R01–R09, G01–G09 sans présumer de licence. D02 reste reportée.
2. Examiner les contrats existants Trading Lab et Data Center, documenter l'écart de scope producteur/consommateur et vérifier compatibilité/versioning sans modifier les MPP ni attacher le GO.
3. Préparer des fixtures de vérification effective du SHA-256 d'un dataset synthétique (octets, sérialisation, provenance, intégrité, corruption), cohérence manifeste/agrégat, unicité et temps as-of ; aucun dataset réel, aucun flux, aucun seuil nouveau approuvé.
4. Réévaluer uniquement sur preuves ; conserver DQ0 HOLD, GO_PARENT, host UNASSIGNED, NO GO achat et HOLD playbook tant que gates non levés ; aucun merge, déploiement ou runtime.

## 12_INVARIANTS
Pas de merge, PR, achat, déploiement, code runtime, allocation, stockage/données marché, wallet, ordre, export réel, mutation MPP ou nouveau GO. Seules les fixtures synthétiques de ce dossier peuvent être versionnées ; les plans initiaux restent figés.
