# Tableau de bord, revenus des échanges et commissions des agents

> Public : utilisateurs (responsables, bureau, agents) et développeurs. Version anglaise : [../../../en/user-guide/features/dashboard-revenue-commissions.md](../../../en/user-guide/features/dashboard-revenue-commissions.md)

Cette page explique les écrans de suivi : la **Vue d'ensemble** (tableau de bord), **Revenus**, **Commissions agents** (pour le personnel), et **Mes commissions** et **Mes transactions** (pour les agents). Tous les chiffres viennent des échanges, des reçus et du [grand livre](grand-livre-et-portefeuilles.md).

Pages liées : [Échanges de batteries](echanges-de-batteries.md), [Agents et recharges](agents-et-recharges.md), [Ventes de motos](ventes-de-motos.md), [Grand livre, portefeuilles et rapprochement](grand-livre-et-portefeuilles.md).

## 1. Qui voit quoi

| Écran | Menu | Exige | Rôles par défaut |
|---|---|---|---|
| Tableau de bord : Vue d'ensemble, Conducteurs, Stations et batteries | Vue d'ensemble (en haut du menu) | `dashboard:read` | admin, office, responsable, lecture seule |
| Tableau de bord : Finance et agents | Vue d'ensemble | `reconciliation:read` | admin, responsable |
| Tableau de bord : Ventes et financement | Vue d'ensemble | `sales:read`, et un type de compte de back-office | admin, office, responsable, responsable des ventes, lecture seule. **Les propriétaires sont refusés**, bien qu'ils aient `sales:read` |
| Revenus | Finance → Revenus | `reconciliation:read` | admin, responsable |
| Commissions agents | Finance → Commissions agents | `reconciliation:read` | admin, responsable |
| Mes commissions, Mes transactions | menu agent | permissions d'agent | agent |

Sans `reconciliation:read`, les chiffres monétaires (revenu net) sont **absents** (vides) sur les onglets Vue d'ensemble et Stations. Un responsable des ventes n'a pas `dashboard:read` : il ne voit que l'onglet Ventes.

## 2. Choisir une période

Chaque rapport a une ligne **Période** : **Aujourd'hui, Hier, Cette semaine, Ce mois, Mois dernier, Depuis le début**.
- Les périodes suivent **l'heure locale de votre navigateur**. Les semaines commencent le **lundi**.
- Une période en cours (aujourd'hui, cette semaine, ce mois) s'arrête à « maintenant ». Rien n'est compté dans le futur.
- Chaque chiffre est comparé à la même portion de la période précédente (« même heure hier », « même heure la semaine dernière », « même heure le mois dernier »). Une période terminée (hier, mois dernier) est comparée à toute la période précédente. **Depuis le début** n'a pas de comparaison.
- L'onglet et la période sont dans l'adresse web (`?tab=riders&period=week`) : vous pouvez partager ou recharger une vue.
- Les jours sont comptés dans le fuseau horaire de votre navigateur, transmis au serveur.

## 3. Tableau de bord

Le tableau de bord a jusqu'à cinq onglets. Les blocs « Maintenant » montrent l'état **à cet instant**, pas la période.

### 3.1 Vue d'ensemble
Performance des échanges sur la période : échanges terminés par jour, **conducteurs actifs**, **taux d'achèvement** (échecs et annulations indiqués), charge livrée par échange (en kWh si les capacités des packs sont renseignées, sinon en points de pourcentage), **durée d'échange** (médiane, de l'attribution du pack à la fin) et **revenu net des échanges** (utilisateurs avec accès financier). Graphiques : échanges terminés par jour, et échanges par heure de la journée.
**Maintenant / À traiter :** packs prêts et disponibilité (prêts ÷ (prêts + en charge)), échanges en cours, incidents de batterie ouverts, et listes de :
- stations actives avec moins de **2** packs prêts,
- packs en charge sans mise à jour depuis **4 heures** (probablement chargés mais pas marqués prêts),
- échanges ouverts depuis plus de **30 minutes**,
- packs hors service.

### 3.2 Conducteurs
Conducteurs actifs sur la période et sur les 1, 7 et 30 derniers jours, **fidélité** (conducteurs du jour ÷ conducteurs des 30 derniers jours), nouveaux conducteurs et combien ont échangé depuis, jours entre l'inscription et le premier échange, rechargements de portefeuille, tranches de fréquence d'échange et segments (indépendants, de flotte, propriétaires qui conduisent).
**Maintenant :** solde prépayé, solde nécessaire pour un échange, motos en circulation. Listes : conducteurs **perdus** (aucun échange depuis 7 jours après en avoir fait dans les 30 derniers), conducteurs actifs qui **ne peuvent pas payer** leur prochain échange, motos inactives depuis 7 jours, conducteurs avec une moto mais **sans carte utilisable**, cartes qui expirent sous 30 jours.

### 3.3 Stations et batteries
Par station : échanges et part, taux d'achèvement, minutes entre l'attribution et la fin (médiane et 90e centile), opérateurs d'échange, remboursements, charge à l'entrée et à la sortie, revenu net (accès financier). Incidents de batterie pour 1 000 échanges, au total et par modèle de pack. **Maintenant :** stock par station, packs par statut et lieu, tranches d'état de santé et de cycles de charge, et liste de remplacement pour les packs sous **75 %** de santé.

### 3.4 Finance et agents
Revenu net des échanges et TVA, remboursements et taux de remboursement, revenu par conducteur actif, espèces des recharges, crédit de portefeuille, promotions et commission, activité des agents et meilleurs agents par espèces collectées, paiements de ventes de motos par moyen. **Maintenant :** solde prépayé des clients et nombre de jours d'échanges qu'il couvre, float des agents, soldes des comptes société (« trésorerie de float, pas un bénéfice »), santé du grand livre (équilibré ou non). Listes : transactions du grand livre déséquilibrées, échanges dont le statut de paiement ne correspond pas à une écriture de frais, agents dont les reçus ne correspondent pas au float utilisé, et agents avec moins de float qu'un jour de leurs espèces collectées.

### 3.5 Ventes et financement
Ventes enregistrées (valeur, remise, types de plan), motos remises, soldées, encaissements par moyen. **Portefeuille de crédit maintenant :** solde dû, taux de recouvrement (payé ÷ dû à ce jour), **PAR1 / PAR7 / PAR30** (part du solde dû en retard de plus de 1, 7 ou 30 jours), tranches d'ancienneté, et échéances des **7** prochains jours. Pipeline : réservées, remises en cours de paiement, soldées, motos en stock et part retenue par des réservations. Liste : acheteurs à crédit dont la moto n'a pas fait d'échange depuis 7 jours.

### 3.6 Lire les listes
Chaque liste « à traiter » montre les **50** premières lignes ; le nombre à côté n'est jamais plafonné (« Affichage des 50 premiers sur N »). Les seuils (2 packs, 4 heures, 30 minutes, 7 et 30 jours, 75 % de santé) sont renvoyés par le serveur : les libellés correspondent toujours à ce qui a été compté. Un ratio sans dénominateur s'affiche comme inconnu, pas 0.

## 4. Revenus

**Finance → Revenus** montre le revenu des échanges par jour pour la période choisie, dans votre fuseau horaire.

| Colonne | Sens |
|---|---|
| Date | le jour |
| Échanges | échanges dont les frais ont été prélevés ce jour |
| Frais | frais prélevés, **hors TVA** |
| TVA | TVA collectée |
| Remboursé | frais remboursés ce jour |
| Net | frais moins remboursements |

Les totaux au-dessus du tableau : **Frais d'échange nets**, **TVA collectée**, **Échanges**. Les chiffres viennent du grand livre (transactions `swap_fee` et `swap_refund`), pas de la table des échanges.

**Alerte d'écart :** « N échanges dont le statut de paiement ne correspond pas à une écriture de frais. » Il s'agit d'échanges marqués payés sans transaction de frais, ou l'inverse. Elle porte sur **tout l'historique**, pas seulement la période. Demandez à un développeur d'enquêter : le grand livre fait foi.

## 5. Commissions des agents

### 5.1 Vue du personnel (Finance → Commissions agents)
Pour la période : **Commission versée**, **Recharges**, **Espèces encaissées** et **Agents ayant rechargé**. Le tableau liste tous les agents (même sans recharge, à zéro) avec statut, recharges, espèces collectées, commission et **Flottant disponible**. Ouvrez un agent pour voir son **relevé** :

| Ligne | Sens |
|---|---|
| Flottant acheté | argent versé dans le float de l'agent |
| Espèces encaissées | espèces prises aux clients (d'après les reçus) |
| Commission gagnée | commission créditée au float |
| Autres mouvements | tout autre mouvement du float |
| Flottant disponible actuellement | solde actuel |
| Crédité sur les portefeuilles, Réductions prises en charge par l'entreprise | ce que les clients ont reçu et ce que la société a absorbé |
| Contrôles | **Espèces des reçus = flottant versé**, **Commission des reçus = commission créditée**, et **Flottant rapproché** |

Les contrôles complets ne s'affichent que pour **Depuis le début** (« Affiché uniquement pour Depuis le début » sinon). Un **Écart** signifie que les reçus et le grand livre divergent : transmettez à un développeur.

### 5.2 Vue de l'agent
- **Mes commissions** : commission gagnée, recharges et espèces collectées sur la période, plus la liste de vos recharges (reçu, client, espèces collectées, taux, commission). Recherche par reçu ou client. Seules vos **recharges les plus récentes** sont listées quand il y en a beaucoup ; les totaux couvrent toute la période. La légende dit : « Vous gagnez {taux} des espèces encaissées sur chaque recharge. La commission est ajoutée à votre flottant dès que la recharge est validée. » Si la commission est désactivée, un message l'indique et affiche toujours ce que vous avez déjà gagné.
- **Mes transactions** : les recharges envoyées depuis votre float vers les portefeuilles de conducteurs et propriétaires, avec la commission versée sur votre float pour chacune. Vous pouvez ouvrir un reçu et l'**imprimer**. Une nouvelle impression est enregistrée comme duplicata. Sur une imprimante standard, remplacez le format A4 par un petit format, par exemple Index 3x5.
- Après chaque recharge, un bandeau affiche « Commission +montant » et « Commission ce mois-ci ».

Le taux de commission est `AGENT_COMMISSION_RATE_BPS` (voir [Agents et recharges](agents-et-recharges.md) et [Configuration](../../guide-developpeur/configuration.md)). Il s'applique aux espèces réellement collectées, pas aux remises.

## 6. Erreurs possibles

| Situation | Ce que vous voyez | Solution |
|---|---|---|
| 403 sur un onglet ou une page | Interdit / onglet absent | Il vous manque `dashboard:read`, `reconciliation:read` ou `sales:read`. Demandez le bon rôle. |
| Onglet Ventes refusé à un propriétaire | Interdit | Les propriétaires ne lisent que leurs propres ventes. Utilisez l'écran Ventes. |
| Le revenu net est vide | aucun chiffre | Les chiffres monétaires exigent `reconciliation:read`. |
| « Aucun revenu d'échange sur cette période. » | tableau vide | Aucun frais prélevé sur la période. |
| Aucun échange terminé sur la période | graphiques vides | Choisissez une autre période. |
| Plage ou fuseau invalide | erreur de validation 400 | `from` et `to` doivent être des dates ISO et `tz` un nom IANA comme `Africa/Kigali`. |

Les codes génériques sont dans le [catalogue d'erreurs](../../reference/catalogue-erreurs.md).

## 7. Notes pour les développeurs
- Tableau de bord : `GET /dashboard/overview`, `/riders`, `/stations`, `/finance`, `/sales`. Paramètres : `from`, `to` (`[from, to)`), `tz`, `live` (vrai par défaut ; `false` omet le bloc « maintenant », utilisé pour les comparaisons). Chaque réponse inclut `thresholds`.
- Revenus : `GET /reconciliation/swap-revenue`. Commissions : `GET /reconciliation/agent-commissions` et `GET /reconciliation/agents/:agentId/statement`. Tous exigent `reconciliation:read`.
- Code : `server/src/dashboard/` (un service par onglet, seuils dans `dashboard-thresholds.ts`, comptage des jours dans `dashboard-window.ts`) et `server/src/reconciliation/`. Web : `web/app/components/panel/dashboard/`, `revenue-panel.tsx`, `commissions-panel.tsx`, `agent-commissions-panel.tsx`, `web/lib/periods.ts`.
- Un jour en cours compte comme un jour dès que 2 heures se sont écoulées (« cette semaine » le mercredi après-midi vaut donc trois jours).

## 8. Limites connues
- Aucun export (CSV ou PDF) de ces rapports.
- Les seuils sont fixés dans le code, pas dans des paramètres.
- Le contrôle d'écart des revenus parcourt tout l'historique à chaque chargement et peut ralentir avec le volume.
- Les contrôles du relevé d'agent ne fonctionnent que pour « Depuis le début ».

## 9. TODO(owner)
- TODO(owner) : quels chiffres la direction examine, et quand (quotidien, hebdomadaire).
- TODO(owner) : objectifs (par exemple taux d'achèvement, PAR30, disponibilité) à comparer au tableau de bord.
- TODO(owner) : qui enquête sur un écart de revenus ou un « Écart » sur un relevé d'agent, et sous quel délai.
