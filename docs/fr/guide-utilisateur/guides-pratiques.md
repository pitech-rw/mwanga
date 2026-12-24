# Guides pratiques

> Public : utilisateurs de l'application web. Version anglaise : [../../en/user-guide/how-to.md](../../en/user-guide/how-to.md)

Recettes courtes, étape par étape, pour les tâches les plus courantes. Chaque recette indique qui peut la faire, les étapes et ce qu'il faut vérifier. Pour les règles, les limites et toutes les erreurs, suivez le lien vers la page de la fonctionnalité.

L'application web affiche ces recettes, et quelques autres, sous **Guide d'utilisation** en bas de son menu. Chacun ne voit que les recettes des tâches que son compte permet.

Les noms de menus sont ceux du menu latéral de l'application web. Les noms de boutons et de champs sont les libellés français quand ils existent. Certains écrans (comme l'écran Rechargement de l'agent) n'existent qu'en anglais : leurs libellés sont alors donnés en anglais.

| Recette | Qui |
|---|---|
| [1. Créer un utilisateur](#1-créer-un-utilisateur) | admin, bureau, responsable ; responsable des ventes pour les comptes propriétaire et conducteur uniquement |
| [2. Enregistrer un conducteur](#2-enregistrer-un-conducteur) | bureau, responsable, responsable des ventes, agent, admin |
| [3. Enregistrer un propriétaire de flotte](#3-enregistrer-un-propriétaire-de-flotte) | bureau, responsable, responsable des ventes, agent, admin |
| [4. Ajouter une moto au stock](#4-ajouter-une-moto-au-stock) | bureau, responsable, admin |
| [5. Ajouter une batterie et la placer](#5-ajouter-une-batterie-et-la-placer) | bureau, responsable, admin |
| [6. Vendre une moto à un propriétaire](#6-vendre-une-moto-à-un-propriétaire) | responsable des ventes, responsable, admin |
| [7. Enregistrer un paiement sur une vente](#7-enregistrer-un-paiement-sur-une-vente) | idem |
| [8. Remettre une moto vendue](#8-remettre-une-moto-vendue) | idem |
| [9. Configurer un agent et alimenter son float](#9-configurer-un-agent-et-alimenter-son-float) | bureau ou responsable enregistre ; **seul le responsable** (ou admin) alimente le float |
| [10. Recharger un conducteur ou un propriétaire (agent)](#10-recharger-un-conducteur-ou-un-propriétaire-agent) | agent |
| [11. Désactiver un utilisateur](#11-désactiver-un-utilisateur) | l'admin désactive ; bureau, responsable ou admin réactive |

---

## 1. Créer un utilisateur
**Menu :** Personnes et accès → **Utilisateurs** → **Ajouter un utilisateur**.
1. Choisissez le **type**, puis renseignez identifiant, prénom et nom, e-mail, mot de passe (8 caractères ou plus) et, si vous l'avez, le téléphone.
2. Pour un opérateur d'échange, vous pouvez choisir une station dans l'onglet **Station**. Adresse, pièce d'identité et photo s'ajoutent plus tard (avec **Modifier**, ou dans l'onglet **Profil** lors de l'enregistrement de la personne).
3. Cliquez sur **Créer l'utilisateur**.

**À vérifier :** la personne peut se connecter avec l'identifiant ou l'e-mail.
**Ensuite :** un compte propriétaire, conducteur ou agent n'est qu'un compte de connexion. Il doit encore être enregistré (recettes 2, 3 et 9).
Plus : [Utilisateurs, rôles et accès](fonctionnalites/utilisateurs-et-roles.md).

## 2. Enregistrer un conducteur
Prérequis : le conducteur a un compte de type **conducteur** (recette 1) et un propriétaire de flotte existe (recette 3).
**Menu :** Personnes et accès → **Conducteurs** → **Enregistrer un conducteur**. (Agents : **Conducteurs** dans le menu agent.)
1. Dans l'onglet **Affectation**, choisissez le compte du conducteur (**Rechercher un conducteur**) et le propriétaire de flotte (**Rechercher un propriétaire**).
2. Dans l'onglet **Profil**, complétez téléphone, pièce d'identité, adresse ou photo manquants (préremplis s'ils sont déjà sur le compte).
3. Vérifiez les informations.
4. Cliquez sur **Enregistrer le conducteur**.

**Résultat :** le conducteur est lié au propriétaire et a un portefeuille à 0.
**Si le conducteur possède sa moto :** ne l'enregistrez pas ici. Enregistrez-le comme propriétaire et cochez **Conduit aussi sa moto** (recette 3).
Plus : [Utilisateurs, rôles et accès, section 3](fonctionnalites/utilisateurs-et-roles.md#3-enregistrer-un-conducteur).

## 3. Enregistrer un propriétaire de flotte
Prérequis : un compte de type **propriétaire** (recette 1).
**Menu :** Personnes et accès → **Propriétaires** → **Enregistrer un propriétaire**. (Agents : **Propriétaires** dans le menu agent.)
1. Dans l'onglet **Détails propriétaire**, choisissez le compte du propriétaire (**Rechercher un compte**).
2. Complétez l'onglet **Profil**.
3. Cochez **Conduit aussi sa moto** si le propriétaire conduit l'une de ses motos.
4. Dans l'onglet **Motos de flotte**, laissez **Enregistrer les motos de flotte pour ce propriétaire** désactivé, sauf si vous saisissez des motos qu'il possède déjà. Si vous l'activez, indiquez pour chaque moto un numéro de châssis et un modèle.
5. Cliquez sur **Créer le propriétaire**.

**Résultat :** la fiche propriétaire et le portefeuille de flotte (solde 0) existent.
Plus : [Batteries et motos](fonctionnalites/batteries-et-motos.md), [Grand livre et portefeuilles](fonctionnalites/grand-livre-et-portefeuilles.md).

## 4. Ajouter une moto au stock
Les motos ne se créent pas sur l'écran Motos. Elles sont **réceptionnées dans un entrepôt**.
Prérequis : un entrepôt existe (Flotte et inventaire → **Entrepôts** → **Ajouter un entrepôt**).
**Menu :** Flotte et inventaire → **Inventaire** → **Réception entrepôt**.
1. Choisissez le type d'actif **Moto**.
2. Sélectionnez l'entrepôt.
3. Saisissez le **numéro de châssis** et le **modèle** (obligatoires) et la **plaque** si elle existe. Ajoutez une photo et des notes si vous le souhaitez.
4. Gardez la moto **en entrepôt** et cliquez sur **Réceptionner**.

**Résultat :** la moto est en stock et disponible pour une vente.
**Ne choisissez pas** « Propriétaire de flotte » à l'étape de rattachement pour une moto : les motos du stock ne vont aux propriétaires que par une vente (recette 6) ; cette étape échoue donc avec un message vous demandant d'enregistrer une vente. La moto reste réceptionnée en entrepôt.
Plus : [Inventaire des entrepôts](fonctionnalites/inventaire.md), [Batteries et motos](fonctionnalites/batteries-et-motos.md).

## 5. Ajouter une batterie et la placer
**Menu :** Flotte et inventaire → **Inventaire** → **Réception entrepôt** (les batteries ne se créent pas sur l'écran Batteries).
1. Choisissez le type d'actif **Batterie**, l'entrepôt, le **numéro de série** et le **modèle**. Ajoutez fabricant, capacité et état de charge si connus.
2. Choisissez où va le pack : **Garder en entrepôt**, une **Station** (choisie dans l'onglet **Rattacher à**), ou une **Moto de flotte** (moto sans pack).
3. Cliquez sur **Réceptionner**.

**Règles :** un pack *en charge* doit aller à une station ; un pack *en service* doit être sur une moto ; les packs défectueux, immobilisés, en maintenance et retirés restent en entrepôt.
**Plus tard :** depuis la liste Batteries, **Attacher à la station** ou **Attacher à la moto** ; depuis Inventaire, **Sortie entrepôt**.
Plus : [Inventaire des entrepôts](fonctionnalites/inventaire.md), [Batteries et motos](fonctionnalites/batteries-et-motos.md).

## 6. Vendre une moto à un propriétaire
Prérequis : l'acheteur est un propriétaire enregistré (recette 3) et une moto est en stock (recette 4).
**Menu :** Finance → **Ventes** → **Nouvelle vente**.
1. **Acheteur (propriétaire)** : sélectionnez le propriétaire. Nouvel acheteur ? Ajoutez-le d'abord sous Propriétaires.
2. **Moto du stock** : sélectionnez la moto. Seules les motos d'entrepôt non réservées apparaissent.
3. **Plan de paiement** : paiement intégral ou échéances.
4. Saisissez le **prix catalogue** et une éventuelle **remise**. Le total s'affiche.
5. Pour des échéances, saisissez l'**acompte**, le **montant de l'échéance**, le **nombre d'échéances**, la **fréquence** et la date de **première échéance**. L'écran affiche l'échéancier et avertit si les échéances ne couvrent pas le solde.
6. Choisissez **Qui la conduira** : décider à la remise, ou l'acheteur la conduit lui-même (il a besoin d'un compte de connexion).
7. Au besoin, indiquez la **garantie (mois)** et des notes, puis cliquez sur **Enregistrer la vente**.

**Résultat :** la vente `SL-AAAA-NNNNNN` est enregistrée et la moto est réservée. Elle ne quitte le stock qu'à la remise.
Plus : [Ventes de motos](fonctionnalites/ventes-de-motos.md).

## 7. Enregistrer un paiement sur une vente
**Menu :** Finance → **Ventes** → **Enregistrer un paiement** sur la vente.
1. Saisissez le **montant** et le **moyen**.
2. Saisissez la **référence** (le numéro de reçu est obligatoire pour les espèces).
3. Cliquez sur **Enregistrer le paiement**.

Un paiement depuis le portefeuille de flotte du propriétaire débite ce portefeuille, que les agents rechargent. La vente affiche le nouveau montant payé et le solde.
Plus : [Ventes de motos, section 4.2](fonctionnalites/ventes-de-motos.md).

## 8. Remettre une moto vendue
Prérequis : l'acompte (ou le prix total) est payé. L'écran indique le montant manquant.
**Menu :** Finance → **Ventes** → **Remettre** sur la vente.
1. Sélectionnez la **batterie du stock**. Elle reste un actif de la société et s'échange aux stations.
2. Sélectionnez le **conducteur**, ou laissez **Pas encore de conducteur**.
3. Cliquez sur **Remettre la moto**.

**Résultat :** la moto quitte le stock et rejoint la flotte du propriétaire.
Pour arrêter une vente, utilisez **Annuler la vente**, donnez un motif et décidez de rembourser ou non les paiements. La moto retourne en stock.
Plus : [Ventes de motos](fonctionnalites/ventes-de-motos.md).

## 9. Configurer un agent et alimenter son float
1. Créez un utilisateur de type **agent** (recette 1).
2. **Menu :** Flotte et inventaire → **Agents** → **Enregistrer un agent**. Choisissez le compte, complétez le profil (téléphone et pièce d'identité requis), cliquez sur **Créer l'agent**. Le portefeuille float démarre à 0.
3. Recevez le paiement de l'agent sur un compte bancaire de la société. Vérifiez qu'il est réel.
4. **Menu :** Flotte et inventaire → **Agents** → ligne de l'agent → **Ajouter du flottant** (ou Finance → **Portefeuilles** → ligne de l'agent → **Recharger**). Exige `wallets:credit` : par défaut, seuls le responsable et l'admin.
5. Choisissez le **Compte société**, le **Moyen de paiement** (virement, Mobile Money ou espèces), puis la **Référence du paiement** (ou **Numéro de reçu** pour les espèces, ou **Numéro utilisé** pour Mobile Money). Saisissez le **Montant à ajouter** et cliquez sur **Appliquer le rechargement**.

**Résultat :** le float de l'agent augmente et le compte société diminue du même montant.
Si le compte société manque de fonds, créditez-le d'abord depuis **Comptes société**.
Plus : [Agents et recharges](fonctionnalites/agents-et-recharges.md), [Grand livre et portefeuilles](fonctionnalites/grand-livre-et-portefeuilles.md).

## 10. Recharger un conducteur ou un propriétaire (agent)
**Menu :** **Rechargement** (premier élément du menu agent).
1. Saisissez le téléphone ou le nom du client dans **Phone or name** et cliquez sur **Find wallet** (écran en anglais). Ou passez la carte NFC du client dans l'application mobile.
2. Si plusieurs personnes correspondent, choisissez la bonne. Vérifiez le nom et les derniers chiffres du téléphone.
3. Saisissez le **Amount** (la devise doit correspondre à votre float).
4. Ajoutez une note si utile, puis cliquez sur **Apply top-up**.
5. Une fenêtre **Top-up complete** s'ouvre avec le reçu. Imprimez-le pour le client.

**Espèces à encaisser :** le montant moins la remise éventuelle. Votre float est débité de ce montant et le portefeuille du client est crédité du montant complet.
**Suivre sa journée :** **Mes transactions** et **Mes commissions**, dans le même menu.
Plus : [Agents et recharges, section 3.2](fonctionnalites/agents-et-recharges.md).

## 11. Désactiver un utilisateur
**Menu :** Personnes et accès → **Utilisateurs** → ligne de l'utilisateur → **Désactiver**, puis confirmez. Exige `users:delete`, que seuls les admins détiennent par défaut. Le formulaire de modification web n'a pas d'interrupteur Actif.
- Il ne peut plus se connecter. Son mot de passe est supprimé et sa station retirée.
- Vous ne pouvez pas vous désactiver vous-même, et seul un administrateur peut désactiver un admin.
- Pour le rétablir : ligne de l'utilisateur → **Modifier** → sous **Connexion**, choisissez **Autoriser la connexion (réactiver le compte)** **et définissez un nouveau mot de passe**, puis **Enregistrer**.

Plus : [Utilisateurs, rôles et accès, section 4](fonctionnalites/utilisateurs-et-roles.md#4-modifier-désactiver-et-réactiver).

---

## TODO(owner)
- TODO(owner) : parcourir l'application pour confirmer les noms des boutons. Les chemins de menu suivent la définition du menu dans `web/lib/nav.ts` ; les noms de boutons et de champs viennent des fichiers de messages, pas de l'usage des écrans.
- TODO(owner) : ajouter des captures d'écran.
