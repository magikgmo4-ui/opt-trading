---
doc_id: GO_OWNIT_CRYPTO_RULES_AUDIT_01_OFFICIAL_DOCS_AUDIT
doc_type: official_document_review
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
updated_at: 2027-01-01
links:
  - docs/chantiers/GO_OWNIT_CRYPTO_PROP_CHALLENGE_PARENT_01/PARENT_STATE.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/00_INITIAL_PROJECT_DOC.md
  - docs/chantiers/GO_OWNIT_CRYPTO_RULES_AUDIT_01/01_RULES_AUDIT_REPORT.md
---

# Audit détaillé des documents officiels — V3

> **État V24 prioritaire :** D03 PARTIAL_CHECKOUT_TERMS_CORROBORATED_NO_CLOSURE ; S71/E11 5K checkout 24,50 $ après remise, S72–S73 Terms/Rulebook/Choose/Claim relus ; G01/G03/G04/G08 OPEN, 18 non levés, G09 V22, DQ0 HOLD, D02 reportée ; aucun achat, relance ni runtime. [V24](49_V24_D03_CHECKOUT_TERMS_RECONCILIATION.md), [état JSON](50_V24_D03_EVIDENCE_STATE.json). NEXT_GO : WAIT_SUBSTANTIVE_EVIDENCE — même GO_OWNIT_CRYPTO_RULES_AUDIT_01, OPEN/BLOCKED ; V24 D03 checkout 5K et Terms documentés, attendre clauses funded/Risk Disclosure, réconciliation refund/activation et conditions/frais de paiement ; D04 partiel, D02 reportée ; aucun V25 automatique.

Consultation publique le 31 décembre 2026, Montréal. Les pages officielles ont été ouvertes via leur navigation documentaire ; conditions d'utilisation datées du 7 septembre 2026. Aucune connexion, acceptation contractuelle, commande, transaction ni prise de contact. Les IDs S17–S29 renvoient au [registre des sources](03_SOURCE_REGISTER.md). Synthèse et interprétation, pas une reproduction du contrat ni un avis juridique.

## 13_ESTABLISHED — règles opérationnelles des deux phases (S18)

- Évaluation simulée : E = equity, B = balance après PnL réalisé et coûts comptabilisés, B0 = solde initial, Bd = balance à 00:00 UTC. E = B + PnL latent calculé au mark price. Le plancher combiné F = max(0,97 × Bd ; 0,92 × B0). Atteindre ou franchir F à la baisse déclenche le breach ; PnL latent, commissions et funding comptent. L'arrondi exact et le détail de comptabilisation simultanée du funding restent à vérifier. À Montréal, reset à 19 h EST (hiver), 20 h EDT (été).
- Cible uniquement en évaluation : B >= 1,10 × B0, gains clôturés ; absence de délai/minimum de jours, mais régime d'activation/inactivité distinct. Funded : mêmes limites 3/8 %, pas de cible de profit. Le funded reste simulé, récompenses conditionnelles séparées des profits fictifs.
- Consistance : P = somme des PnL journaliers positifs (trades clôturés, journée UTC), M = max de ces gains. Si P > 0, M/P <= 0,50 ; sinon pas de consistance validée. Les journées négatives ne sont pas soustraites du dénominateur. Fenêtre réinitialisée lors de la transition funded et après payout. Un ratio trop élevé bloque la demande de funded/payout, sans breach du compte. En pratique, au moins deux journées bénéficiaires ; ne pas forcer de trade pour corriger.
- Claim funded : objectif et ratio satisfaits, aucune position ouverte, annulation des ordres en attente, revue éventuelle. Nouvelle balance/equity de départ ; gains d'évaluation non payables. Compte simulé de taille identique. Termes séparés requis (S17 §6).
- Breach : positions closes, trading stoppé, historique accessible ; définitif, pas de reset commercial ; signaler une erreur technique avant toute reprise (S17 §13). Les formulations FAQ et Rulebook sur réclamation ne donnent pas un droit automatique à rétablissement.

## Scénarios de tests à réutiliser, aucun trading

| Cas | Entrée | Résultat du modèle public |
|---|---|---|
| Seuil jour | B0=Bd=10 000, B=9 850, latent=-150 | E=9 700, breach même à l'égalité |
| Plancher global | B0=10 000, Bd=9 400 | F=max(9 118,9 200)=9 200 |
| Après gain réalisé | Bd=10 400 | Daily 10 088 ; global 9 200 toujours fixe |
| Position ouverte au reset | Bd=10 000, latent=-250 | E=9 750, marge restante 50 avant frais/variation |
| Best day | +600,+200,+200,-100 | P=1 000, M=600, 60 %, pas de claim |
| Correction du ratio | ajout +200 un autre jour (aucune obligation de trader) | P=1 200, M=600, 50 % |
| Funded profit | B=10 300 sur B0=10 000, ratio conforme, positions closes | récompense théorique 270 ; payout intégral ; après traitement B/E remis à 10 000 ; recalcul exact du floor dans la même journée UTC à confirmer |

## Payouts (S18–S20)

Split public 90 % du profit net réalisé admissible. Seuil minimal de disponibilité 20 USD côté récompense (minimum brut théorique 20/0,9 = 22,222... ; prévoir 22,23 au centime, sans préjuger de l'arrondi). Le transfert historique de 18,04 USDC (S07–S09) ne correspond pas à cette règle actuelle ; raison/date de politique inconnues. Aucun retrait partiel : toutes les récompenses disponibles éligibles sont demandées, compte réinitialisé après paiement, ordres en attente annulés, best day et statistiques de phase remis à zéro ; l'historique reste visible. Pas de conservation du surplus au-delà du plafond applicable. Beta : plafond net de 10 000 USD par jour pour toute la vie du compte acheté pendant la beta. Vérifier fréquence réelle, fuseau du plafond, gestion d'une demande en cours, état du floor le jour même et arrondis. Réception USDC sur Solana ; frais réseau sponsorisés selon documentation, traitement indicatif autour d'une heure, revue possible et paiement non garanti. Le pacte funded séparé n'a pas été trouvé dans les documents publics.

## Frais, marché, exécution (S21–S23, S26)

| Classe | Maker par fill | Taker par fill |
|---|---:|---:|
| Crypto / actions | 0,01 % | 0,03 % |
| FX / matières premières / indices | 0,001 % | 0,007 % |

Le notionnel de chaque fill × taux applicable ; un aller-retour taker crypto de notionnel 10 000 constant coûte environ 6 USD, hors spread, slippage, funding et variation du notionnel. Ordre limite reposant au carnet peut être maker ; limite croisant le carnet, marché, stop, TP et fermeture taker. Un prix touché ne garantit pas le fill limite (la simulation exige un passage du prix), fills partiels possibles ; stop/TP déclenchés au mark puis exécutés comme marché. Le carnet/prix peuvent évoluer pendant l'exécution. Liquidation/marge selon marché et mode. Le moteur de perte du challenge reste sur equity indépendamment du mode de marge.

Funding simulé, débité ou crédité sur perp, basé sur notionnel et taux du marché aux heures UTC. La formulation sommaire (position tenue au moins une heure) et celle détaillée (ouverte au passage d'une heure) demandent clarification ; simuler prudemment toute position ouverte au passage. Aucun fee mensuel de plateforme, data ou inactivité annoncé ; coûts de paiement/conversion selon moyen de paiement restent distincts. S17 §5 prévoit aussi un ajustement de conversion de 0,7 % sur PnL réalisé en devise non USD ; application concrète aux symboles et au funded à confirmer.

Levier maximum public BTC/ETH/SOL, GOLD, indices et FX : 10x ; argent/pétrole 5x ; beaucoup d'actions/ETF 3x et d'autres marchés 2x (SPCX 2x ; aucune extension de l'univers parent). BTC/ETH/SOL cross et isolated ; certains marchés isolated uniquement. Limites de notionnel par marché mentionnées, valeurs effectives non publiées dans la grille consultée. Ne pas substituer ces maxima à la taille calculée par le budget de perte du parent. Les plafonds historiques tiers 5x/2x sont dépassés par la documentation publique actuelle. Les marchés et horaires peuvent varier ; cryptos 24/7 selon FAQ.

Hyperliquid est le flux actif décrit, Phoenix/Lighter annoncés à venir ; simulation et vérification/enregistrement Solana, pas de preuve de transmission des ordres réels au DEX. Backtest devra représenter le mark, les fills, coûts et reset UTC ; conserver un buffer pour les écarts, pas de stratégie validée.

## Conduite et comptes (S17 §§5,7,8 ; S19,S25)

- News, nuit/weekend, intraday/scalping/swing permis selon FAQ, selon horaires de marché. Stop non obligatoire côté plateforme, mais discipline parent inchangée.
- Pas d'exploitation d'erreurs, coordination/compensation entre comptes, partage de compte, contournement de consistance, comportements irréalistes ou abusifs. Termes prévoient des décisions discrétionnaires (exclusion de trades, limite notionnelle/levier/risque agrégé par idée corrélée, suppression de compte/récompense). Demander exemples et limites vérifiables. Ne pas compter sur un droit de payout malgré des métriques conformes.
- Bots permis en principe selon FAQ mais aucune API/ infrastructure beta pour les utiliser ; ordres dans l'app. Conditions §8.4 restreignent accès/collecte automatisés ; pas de scraping ni contournement. Aucune intégration exécution Desk Pro.
- Une évaluation à la fois en beta selon Rulebook ; 100 000 USD de capital agrégé OWNIT, §5.7.4 mentionne également 400 000 USD groupe avec formulation à clarifier. Ne pas inférer capacité supplémentaire ni changer de taille.

## 14_HYPOTHESIS — lecture contractuelle et différends (S17)

La contrepartie d'évaluation est identifiée dans les Terms publics : OWNIT.XYZ s.r.o. (cohérente avec S01–S02). Le document décrit un service simulé et se déclare hors services financiers réglementés ; cela reste la qualification du fournisseur, pas une décision d'un régulateur. Éligibilité 18+, absence de sanctions et respect du droit local ; vérifications d'identité possibles. FAQ : pas de KYC systématique annoncé, mais contrôle facultatif ou politique modifiable. Conditions applicables au checkout non acceptées ici. Droit tchèque et tribunaux tchèques selon §17 sous réserve des droits impératifs locaux ; ADR mentionnée pour consommateurs UE, non solution établie pour Québec. §9 limites de responsabilité, §13 plainte (objectif de traitement à 30 jours), restrictions liées aux contestations de paiement et déclaration rapide des défauts techniques, §12.2.4 résiliation sans motif par chaque partie moyennant préavis écrit de cinq jours ouvrables. §14 modification des conditions généralement sept jours de préavis ; poursuite = acceptation, refus = fin sans compensation. §15 usage/analyse/partage de données de trading anonymisées dans le groupe, sans rémunération supplémentaire. §18 restrictions sur changement d'email/wallet. §19.4 donne priorité aux Terms en cas d'écart avec documents référencés. §6 prévoit un contrat funded distinct, éventuellement à durée limitée et dont l'offre n'est pas garantie même après réussite.

## 15_REMAINING_GAP — divergences à ne pas masquer

| Point | Documents | Lecture conservatrice |
|---|---|---|
| Remboursement premier payout | FAQ/Payouts/Fees/Choose/app annoncent refund premier paiement, Rulebook Refunds décrit uniquement le droit de rétractation et un seul refund ; Terms §3.12 exclut restitution sauf accord, §11 rétractation | Aucun remboursement intégré au budget tant que confirmé par écrit avec base remisée, eligibility, procédure et contrat. |
| Rétractation 14 jours | Terms §11 avant premier trade, notification par email, remboursement dans les 14 jours ; FAQ et Rulebook diffèrent sur ordre placé vs rempli, nécessité email et deux refunds vs un | Ne pas placer d'ordre pour préserver droit éventuel ; demander procédure écrite. |
| Activation / inactivité | §5.7.3 première activation 30 jours calendrier, suspension puis demande de réactivation sous six mois, sinon fin sans refund ; §12.2.3 et Rulebook 90 jours | Absence de deadline de profit ≠ activation illimitée. Rulebook compte depuis achat/dernier fill (dont partiel), position ouverte sans fill 90j peut rester active avec revue/avertissement ; Terms parle d'ouverture d'au moins un trade. Appliquer provisoirement contrainte la plus stricte et demander clarification sans trade. |
| Perte prolongée | §12.2.3 mentionne perte persistante 8–10 % >90 jours tandis que Rulebook breach à 8 % | Ne jamais supposer tolérance 10 %. |
| Règles figées | Rulebook paramètres à l'achat ; Terms §§7,14 sanctions/ajustements et changement de conditions | Demander périmètre exact et protection contre changement rétroactif. |
| Contrat funded | §6 exige pacte OWNIT Account Terms and Conditions ; absent de l'index public lu ; Risk Disclosure annoncé au checkout | Obtention avant achat, vérifier droit au payout, durée, résiliation, litiges et concordance. |
| Québec | S24 ne liste ni Canada ni Québec parmi exclusions, mais droit local exigé §1 | Non démontré : demander confirmation du fournisseur et qualification AMF. Absence de liste ou enregistrement AMF ne tranche pas la légalité. |
| Sécurité | Programme officiel S27 correspond à S09, neuf transactions vérifiées, montant 6 634,07 USDC | Aucun audit code, preuve de réserves, gouvernance upgrade ou garantie de solvabilité. |

## Vérifications complémentaires et gate

S28 checkout prévoit récapitulatif prix et Risk Disclosure, règlement USDC et routes alternatives/bridge ; pas d'achat ni de signature. Terms §3 devises USD, taxes dans la mesure dues par la firme, frais prestataire/conversion possibles, non-cumul des remises ; tarif exact et refund promotion S16 inconnus. Prix 10K 47,50 USD affiché (95 USD de référence), pas un total checkout ni choix.
S29 AMF : documentation publique et listes consultées, aucune approbation OWNIT établie, service simulé à qualifier avec l'autorité. Sécurité wallet : portefeuille dédié si autorisé ultérieurement, vérifier destination/token/mint/instructions/permissions, jamais seed, clé ou signature opaque. Ne pas attribuer de garantie FTMO à l'actionnariat historique.

**NO GO achat, HOLD ouverture playbook.** Les règles publiques opérationnelles sont suffisamment détaillées pour tests arithmétiques hors ligne, pas pour valider la sûreté contractuelle/financière. Les questions résiduelles et critères de gate sont dans [04_REMAINING_GAPS.md](04_REMAINING_GAPS.md). Aucun nouvel enfant ouvert.


> Addendum V4 (31-12-2026) : lien S21 corrigé dans le [registre](03_SOURCE_REGISTER.md) : /trading/funding est la page de transition funded ; funding horaire documenté dans Fees, Perps and CFDs et FAQ. Le suivi de la demande support expédiée, des pièces non publiques et de la demande AMF non soumise figure dans [07_DUE_DILIGENCE_FOLLOWUP.md](07_DUE_DILIGENCE_FOLLOWUP.md). Pas de changement de règle ni fermeture de gap sans preuve.

## Actualisation V24 — 01-01-2027
S72 relecture du Terms S17 daté 7 septembre 2026 et S73 Rulebook/Choose/Claim au 01-01-2027. §§3.7–3.9 devise USD, taxes dues par OWNIT incluses, frais paiement/conversion possibles ; §§3.12/11 refund non automatique, rétractation Consumer 14j avant premier trade ; §§5.7.3/12/14 activation 30j, renouvellement six mois après suspension, inactivité 90j et résiliations/modifications ; §6 accord funded distinct et offre non garantie ; §19.4 priorité du texte Terms. Le Rulebook réfère au fill et maintient règles à achat ; Choose et Claim annoncent remboursement premier payout, rubrique Refunds Rulebook traite seulement rétractation. Contradictions V3 maintenues. Pas d'avis juridique Québec ni d'acceptation ; dossier détaillé V24.
[V24](49_V24_D03_CHECKOUT_TERMS_RECONCILIATION.md), [état JSON](50_V24_D03_EVIDENCE_STATE.json).
