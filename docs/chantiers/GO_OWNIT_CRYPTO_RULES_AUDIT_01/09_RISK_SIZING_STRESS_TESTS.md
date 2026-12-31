---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_RISK_SIZING_STRESS_TESTS
doc_type: audit_risk_model_validation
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

# V6 — dimensionnement du risque et stress tests synthétiques BTC/ETH/SOL

Date : 2026-12-31 (Montréal). Parent révision 8. Enfant OPEN/BLOCKED ; NO GO achat / HOLD playbook. Suite indépendante de V5, pas d'ouverture d'un GO suivant, pas de backtest de marché ni validation du moteur OWNIT. **36/36 scénarios de sizing conformes à leur budget sous leur profil de coûts, 27/27 contrôles synthétiques conformes aux attentes.** Ces résultats ne prédisent pas les pertes réelles ou la réussite du challenge.

## 13_ESTABLISHED — spécifications publiques recontrôlées

- S18 Rulebook : floor journalier 0,97 × balance 00 UTC ; floor global fixe 0,92 × B0, contrôlés sur equity ; égalité = breach. Voir [V5](08_RULES_ARITHMETIC_TESTS.md).
- S22 Fees : crypto maker 0,01 %, taker 0,03 % par exécution, à l'ouverture et à la fermeture ; coûts au solde/équité. S21 Funding : à tenir compte selon exposition. S23 Markets : max public BTC/ETH/SOL 10×, ce n'est ni la taille disponible ni un levier recommandé.
- S17 Terms §7.6 : limites discrétionnaires liées notamment à risque par idée, marge et volume. Les limites réelles notionnelles, incréments, marge disponible, pratiques autorisées et financement restent à vérifier (G06/G07). Sources : [registre S17/S18/S21–S23](03_SOURCE_REGISTER.md), [Terms](https://docs.ownit.xyz/appendix/terms-of-use), [Rulebook](https://docs.ownit.xyz/resources/rulebook), [lecture détaillée](06_OFFICIAL_DOCS_AUDIT.md).
- D01 : relecture ciblée du fil support ; seul accusé de réception constaté, pas de réponse de fond. D02 reste NON COMPLET / REPORTÉ, aucun envoi ni relance. Neuf gaps maintenus.

## 14_HYPOTHESIS — paramètres non approuvés

| Paramètre | 5K | 10K |
|---|---:|---:|
| Budget par idée et cumul BTC/ETH/SOL 0,25 % B0 | 12,50 | 25 |
| Stop jour interne 0,5 % B0 | 25 | 50 |
| Stop semaine interne 1,5 % B0 | 75 | 150 |
| Suspension 3 % du sommet d'équité ou B0 (premier seuil atteint) | 150 depuis B0 | 300 depuis B0 |
| Floor global public | 4 600 | 9 200 |
| Floor journalier au départ | 4 850 | 9 700 |
| Cible nette par gain théorique 2R | 25 | 50 |

Deux pertes ou stop journalier, maximum trois trades par jour, stop semaine, suspension avec revue ; tous en simulation. Une idée/corrélation commune : ne pas attribuer 1R à chaque paire simultanément, ne pas créditer de hedge ; compter aussi les ordres en attente et la consommation de la même idée. Pas de trade forcé, pas de rattrapage, pas de martingale.

Hypothèses arbitraires et **non observées** : entrées BTC 100 000, ETH 3 000, SOL 150 USD ; incréments respectifs 0,0001 / 0,001 / 0,01 unité ; stops 0,25 / 0,50 / 1,00 % du prix d'entrée. Ces prix ne sont pas des cotations, les lots ne sont pas des spécifications OWNIT. Frais taker/taker 0,03 % par membre aller/retour conformément à S22 ; autres coûts synthétiques, pas des estimations statistiques.

| Profil | s : spread + slippage adverses cumulés | h : réserve funding | Commission entrée / sortie |
|---|---:|---:|---:|
| Base | 0,05 % | 0,01 % | 0,03 % / 0,03 % |
| Stress | 0,15 % | 0,03 % | 0,03 % / 0,03 % |

## Méthode reproductible

B0 = compte nominal, R = 0,0025 × B0, N = quantité × prix fictif d'entrée ; d = distance stop, x = d+s. Majorer le montant sortie à N(1+x) pour commissions dans les deux sens (conservateur aussi en long). Coefficient de perte c = x + f_entrée + f_sortie × (1+x) + h. Le funding est borné ici par un simple montant sur notionnel d'entrée, non une modélisation du funding réel.

- Nmax = R/c ; quantité = floor(Nmax/(prix × incrément)) × incrément ; perte modèle = c × quantité × prix. Arrondir le notionnel affiché vers le bas au cent ; effectuer le sizing en rationnels exacts (entiers BigInt : les taux en millionièmes ; division entière pour lots). Validation : quantité positive, perte ≤ R et lot supplémentaire > R. Perte affichée à six décimales, décision prise sans arrondi d'affichage. Calculer la perte du même lot dans l'autre profil pour comparaison.
- Réserver le risque restant de l'idée, la place disponible sous stops jour/semaine et suspension ainsi que la distance à F = max(0,97 × Bd ; 0,92 × B0). Budget admissible = max(0, min(R restant de l'idée après réserves et consommation, E moins niveau du stop jour moins réserves incrémentales, E moins niveau du stop semaine moins réserves incrémentales, E moins niveau suspension moins réserves incrémentales, E−F−coussin moins réserves incrémentales)). Les réserves incrémentales incluent le risque ouvert additionnel du mark à la sortie et les coûts non comptabilisés pertinents pour chaque contrainte d'équité. Ne pas soustraire deux fois le PnL latent ou les réserves déjà prises en compte dans l'idée. En simulation centésimale, coussin minimal 0,01 USD au-dessus du floor strict, **pas** une marge de sécurité réelle. Solde de début de semaine UTC et Bd sont les références synthétiques pour limites internes en montant fixe B0 ; sommet equity historique pour suspension.
- Priorité : breach passé, suspension passée, stop jour/semaine déclenché, compteur pertes/trades, contraintes de disponibilité inconnues => budget zéro. Un stop sticky ne s'éteint qu'au nouveau jour/semaine UTC correspondant ; suspension ne se lève pas automatiquement. L'absence de données fiables marge/limites venue interdit tout ordre.
- Exécution en JavaScript hors ligne dans cette session : calcul rationnel exact pour grille ; tests scalaires budgétaires en cents (tolérance numérique pour conversion en cents) ; matrices ci-dessous comme preuve documentaire et données reproductibles, pas de code runtime. Prix/règles de lots/coûts réels et exécutions non testés.

## Grille des 36 scénarios

| B0 USD | Actif | Stop | Profil | Nmax USD | Quantité fictive | N USD | Perte profil USD | Perte stress même lot USD | Test |
|---:|---|---:|---|---:|---:|---:|---:|---:|---|
| 5000 | BTC | 0.25 % | Base | 3377.55 | 0.0337 | 3370.00 | 12.472033 | 16.517044 | PASS |
| 5000 | BTC | 0.25 % | Stress | 2550.39 | 0.0255 | 2550.00 | 12.498060 | 12.498060 | PASS |
| 5000 | BTC | 0.50 % | Base | 2015.59 | 0.0201 | 2010.00 | 12.465317 | 14.877920 | PASS |
| 5000 | BTC | 0.50 % | Stress | 1688.74 | 0.0168 | 1680.00 | 12.435276 | 12.435276 | PASS |
| 5000 | BTC | 1.00 % | Base | 1115.75 | 0.0111 | 1110.00 | 12.435496 | 13.767829 | PASS |
| 5000 | BTC | 1.00 % | Stress | 1007.78 | 0.01 | 1000.00 | 12.403450 | 12.403450 | PASS |
| 5000 | ETH | 0.25 % | Base | 3377.55 | 1.125 | 3375.00 | 12.490538 | 16.541550 | PASS |
| 5000 | ETH | 0.25 % | Stress | 2550.39 | 0.85 | 2550.00 | 12.498060 | 12.498060 | PASS |
| 5000 | ETH | 0.50 % | Base | 2015.59 | 0.671 | 2013.00 | 12.483921 | 14.900125 | PASS |
| 5000 | ETH | 0.50 % | Stress | 1688.74 | 0.562 | 1686.00 | 12.479688 | 12.479688 | PASS |
| 5000 | ETH | 1.00 % | Base | 1115.75 | 0.371 | 1113.00 | 12.469106 | 13.805040 | PASS |
| 5000 | ETH | 1.00 % | Stress | 1007.78 | 0.335 | 1005.00 | 12.465467 | 12.465467 | PASS |
| 5000 | SOL | 0.25 % | Base | 3377.55 | 22.51 | 3376.50 | 12.496089 | 16.548902 | PASS |
| 5000 | SOL | 0.25 % | Stress | 2550.39 | 17 | 2550.00 | 12.498060 | 12.498060 | PASS |
| 5000 | SOL | 0.50 % | Base | 2015.59 | 13.43 | 2014.50 | 12.493224 | 14.911228 | PASS |
| 5000 | SOL | 0.50 % | Stress | 1688.74 | 11.25 | 1687.50 | 12.490791 | 12.490791 | PASS |
| 5000 | SOL | 1.00 % | Base | 1115.75 | 7.43 | 1114.50 | 12.485911 | 13.823645 | PASS |
| 5000 | SOL | 1.00 % | Stress | 1007.78 | 6.71 | 1006.50 | 12.484072 | 12.484072 | PASS |
| 10000 | BTC | 0.25 % | Base | 6755.11 | 0.0675 | 6750.00 | 24.981075 | 33.083100 | PASS |
| 10000 | BTC | 0.25 % | Stress | 5100.79 | 0.051 | 5100.00 | 24.996120 | 24.996120 | PASS |
| 10000 | BTC | 0.50 % | Base | 4031.18 | 0.0403 | 4030.00 | 24.992649 | 29.829859 | PASS |
| 10000 | BTC | 0.50 % | Stress | 3377.48 | 0.0337 | 3370.00 | 24.944571 | 24.944571 | PASS |
| 10000 | BTC | 1.00 % | Base | 2231.51 | 0.0223 | 2230.00 | 24.983024 | 27.659693 | PASS |
| 10000 | BTC | 1.00 % | Stress | 2015.56 | 0.0201 | 2010.00 | 24.930934 | 24.930934 | PASS |
| 10000 | ETH | 0.25 % | Base | 6755.11 | 2.251 | 6753.00 | 24.992178 | 33.097804 | PASS |
| 10000 | ETH | 0.25 % | Stress | 5100.79 | 1.7 | 5100.00 | 24.996120 | 24.996120 | PASS |
| 10000 | ETH | 0.50 % | Base | 4031.18 | 1.343 | 4029.00 | 24.986448 | 29.822457 | PASS |
| 10000 | ETH | 0.50 % | Stress | 3377.48 | 1.125 | 3375.00 | 24.981581 | 24.981581 | PASS |
| 10000 | ETH | 1.00 % | Base | 2231.51 | 0.743 | 2229.00 | 24.971821 | 27.647290 | PASS |
| 10000 | ETH | 1.00 % | Stress | 2015.56 | 0.671 | 2013.00 | 24.968145 | 24.968145 | PASS |
| 10000 | SOL | 0.25 % | Base | 6755.11 | 45.03 | 6754.50 | 24.997729 | 33.105155 | PASS |
| 10000 | SOL | 0.25 % | Stress | 5100.79 | 34 | 5100.00 | 24.996120 | 24.996120 | PASS |
| 10000 | SOL | 0.50 % | Base | 4031.18 | 26.87 | 4030.50 | 24.995750 | 29.833559 | PASS |
| 10000 | SOL | 0.50 % | Stress | 3377.48 | 22.51 | 3376.50 | 24.992684 | 24.992684 | PASS |
| 10000 | SOL | 1.00 % | Base | 2231.51 | 14.87 | 2230.50 | 24.988626 | 27.665895 | PASS |
| 10000 | SOL | 1.00 % | Stress | 2015.56 | 13.43 | 2014.50 | 24.986750 | 24.986750 | PASS |

**Attention : 18/18 tailles calculées Base dépassent le budget R si les coûts passent au profil Stress.** Les tailles Stress correspondent à une hypothèse de coûts plus forte, pas à un plafond de perte garanti. Un gap, funding élevé, panne ou liquidation peut dépasser les deux scénarios. Ne pas utiliser les quantités ci-dessus pour des ordres.

## Contrôles logiques exécutés (27)

Références V6-Rxx propres à ce dossier, non les Rxx de la matrice contractuelle. Les vérifications à marge/limite connue sont des fixtures ; l'état réel demeure inconnu.

| ID | Domaine | Fixture / condition | Attendu | Observé | Résultat |
|---|---|---|---:|---:|---|
| V6-R01 | Budget | 5K × 0,25 % | 12.5 | 12.5 | PASS |
| V6-R02 | Budget | 10K × 0,25 % | 25 | 25 | PASS |
| V6-R03 | Corrélation | BTC réserve déjà 15 $ de risque idée, ETH/SOL partagent le solde | 10 | 10 | PASS |
| V6-R04 | Corrélation | BTC, ETH et SOL chacun demande 25 $ ; somme 75 > 25 | false | false | PASS |
| V6-R05 | Corrélation | réserve cumulée 25 $, nouveau trade bloqué | 0 | 0 | PASS |
| V6-R06 | Stop jour | 2 pertes, indépendamment d’un gain antérieur | 0 | 0 | PASS |
| V6-R07 | Stop jour | E=9960, perte quotidienne 40, réserve restante 10 | 10 | 10 | PASS |
| V6-R08 | Stop jour | E=9950, stop jour touché | 0 | 0 | PASS |
| V6-R09 | Stop nombre | 3 trades réalisés | 0 | 0 | PASS |
| V6-R10 | Stop semaine | E=9850 sur semaine début 10000, stop hebdo, jour à 9850 | 0 | 0 | PASS |
| V6-R11 | Suspension | E=9700 à partir de 10000, même après reset jour et semaine | 0 | 0 | PASS |
| V6-R12 | Suspension | sommet equity 10500, E=10185, baisse 3% depuis sommet | 0 | 0 | PASS |
| V6-R13 | P0 exécution | marge disponible inconnue | 0 | 0 | PASS |
| V6-R14 | P0 exécution | limite notionnelle de la venue inconnue | 0 | 0 | PASS |
| V6-R15 | Sticky breach | courbe remonte mais breach antérieur | 0 | 0 | PASS |
| V6-R16 | Sticky suspension | amélioration théorique du compte ne lève pas la suspension | 0 | 0 | PASS |
| V6-R17 | Réserves | E=9970, risque incrémental ouvert 8, limite jour restante 12 | 12 | 12 | PASS |
| V6-R18 | Stop hebdo | avant stop semaine, E=9860 ; reste 10, même si nouveau jour | 10 | 10 | PASS |
| V6-R19 | Rendement | 2R net pour 25 $ tout inclus nécessite 50 $ de gain net | 50 | 50 | PASS |
| V6-R20 | Rendement | 1R perte nette, 2R gain net : taux de réussite mathématique d'équilibre 1/3 | 0.3333333333333333 | 0.3333333333333333 | PASS |
| V6-R21 | Stop jour | stop journalier déjà déclenché, remontée equity hypothétique ne le lève pas | 0 | 0 | PASS |
| V6-R22 | Stop semaine | stop hebdo déjà déclenché, nouveau jour ne le lève pas | 0 | 0 | PASS |
| V6-R23 | Séries de pertes | 10K : 12 pertes à 25 sur deux semaines distinctes, suspension 9700 | 9700 | 9700 | PASS |
| V6-R24 | Séries de pertes | 5K : 12 pertes à 12,50, suspension 4850 | 4850 | 4850 | PASS |
| V6-R25 | Séries de pertes | compte 10K : première semaine 6 pertes complètes, −150 | 9850 | 9850 | PASS |
| V6-R26 | Séries de pertes | compte 10K : première journée 2 pertes, −50 | 9950 | 9950 | PASS |
| V6-R27 | Stress | position théorique taille base, scénario stress dépasse budget (BTC, 10K, d=0,50 %) | true | true | PASS |

## Séquence de pertes sans gain (hypothèse mécanique, pas de probabilité)

Toutes les pertes à 1R exactement, aucune position ouverte après chaque trade, pas de glissement supplémentaire, jours et semaines UTC distincts. Deux pertes par jour puis trois jours de pertes atteignent le stop semaine, pause jusqu'à la semaine suivante. À 12 pertes pleines sur deux semaines, suspension interne à 3 % B0. La colonne marge représente uniquement l'écart nominal au plancher absolu 8 %, non la distance au plancher journalier éventuellement plus contraignant.

| B0 | Perte n° | Semaine | Jour de la semaine simulée | Perte USD | Equity USD | Marge au floor global USD |
|---:|---:|---:|---:|---:|---:|---:|
| 5000 | 1 | 1 | 1 | 12.50 | 4987.50 | 387.50 |
| 5000 | 2 | 1 | 1 | 12.50 | 4975.00 | 375.00 |
| 5000 | 3 | 1 | 2 | 12.50 | 4962.50 | 362.50 |
| 5000 | 4 | 1 | 2 | 12.50 | 4950.00 | 350.00 |
| 5000 | 5 | 1 | 3 | 12.50 | 4937.50 | 337.50 |
| 5000 | 6 | 1 | 3 | 12.50 | 4925.00 | 325.00 |
| 5000 | 7 | 2 | 1 | 12.50 | 4912.50 | 312.50 |
| 5000 | 8 | 2 | 1 | 12.50 | 4900.00 | 300.00 |
| 5000 | 9 | 2 | 2 | 12.50 | 4887.50 | 287.50 |
| 5000 | 10 | 2 | 2 | 12.50 | 4875.00 | 275.00 |
| 5000 | 11 | 2 | 3 | 12.50 | 4862.50 | 262.50 |
| 5000 | 12 | 2 | 3 | 12.50 | 4850.00 | 250.00 |
| 10000 | 1 | 1 | 1 | 25.00 | 9975.00 | 775.00 |
| 10000 | 2 | 1 | 1 | 25.00 | 9950.00 | 750.00 |
| 10000 | 3 | 1 | 2 | 25.00 | 9925.00 | 725.00 |
| 10000 | 4 | 1 | 2 | 25.00 | 9900.00 | 700.00 |
| 10000 | 5 | 1 | 3 | 25.00 | 9875.00 | 675.00 |
| 10000 | 6 | 1 | 3 | 25.00 | 9850.00 | 650.00 |
| 10000 | 7 | 2 | 1 | 25.00 | 9825.00 | 625.00 |
| 10000 | 8 | 2 | 1 | 25.00 | 9800.00 | 600.00 |
| 10000 | 9 | 2 | 2 | 25.00 | 9775.00 | 575.00 |
| 10000 | 10 | 2 | 2 | 25.00 | 9750.00 | 550.00 |
| 10000 | 11 | 2 | 3 | 25.00 | 9725.00 | 525.00 |
| 10000 | 12 | 2 | 3 | 25.00 | 9700.00 | 500.00 |

2R net par gain contre 1R net par perte donne seuil mathématique de rentabilité 1/3 sous hypothèses constantes ; ce n'est ni un taux de réussite observé ni une projection. Les frais font qu'un ratio distance prix 2:1 n'est pas nécessairement 2R net. Ne pas trader pour atteindre une cible quotidienne, le best day canonique V5 reste séparé.

## 15_REMAINING_GAP / 16_TODO

- Aucune clôture de G01–G09. G06/G07 restent particulièrement liés à la validité du sizing : limites venue, coûts, arrondi, exécution, marge/liquidation, funding et règles discrétionnaires. Aucune sélection de 5K/10K, risque non validé, aucune preuve de performance.
- Attendre la réponse support et qualifier chaque pièce ; D02 reportée non complète. Acquérir, lorsque disponible sans achat ni signature, les informations de taille minimum/incrément, limites, coûts et historique de données à usage autorisé ; préparer le protocole documentaire de mesure des coûts et du risque, sans backtest stratégique ni ouverture du playbook tant que le gate est bloqué. Ne pas basculer en live.
- [Gaps](04_REMAINING_GAPS.md) · [Suivi](07_DUE_DILIGENCE_FOLLOWUP.md) · [NEXT](NEXT.md) · [Parent](../GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md).
