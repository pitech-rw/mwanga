# Utilisateurs, rôles et accès

> Public : utilisateurs (administrateurs, bureau, responsables des ventes) et développeurs. Version anglaise : [../../../en/user-guide/features/users-and-roles.md](../../../en/user-guide/features/users-and-roles.md)

Cette page explique qui peut se connecter à Mwanga, comment les comptes sont créés et modifiés, ce que chaque rôle peut faire, et comment un compte est désactivé ou effacé. Dans l'application web, les écrans sont **Utilisateurs**, **Rôles** et **Demandes d'effacement**, tous dans le groupe de menu **Personnes et accès**.

Pages liées : [Agents et recharges](agents-et-recharges.md), [Batteries et motos](batteries-et-motos.md), [Ventes de motos](ventes-de-motos.md), [Catalogue d'erreurs](../../reference/catalogue-erreurs.md).

## 1. Concepts

- Un **utilisateur** est un compte de connexion. Son **type** (admin, office, rider, …) détermine son **rôle**, et le rôle détermine ses **permissions**. Le type et le rôle portent toujours le même nom.
- Une **permission** est une chaîne comme `bikes:write` (`ressource:action`). Actions : `read` (lister et voir), `write` (créer et modifier), `delete`, et des actions spéciales (`credit`, `operate`, `override`, `handover`, `cancel`, `review`).
- Le rôle **admin** détient `system:admin`, qui contourne toutes les vérifications.
- Certains types ont un enregistrement lié créé ailleurs : un compte **propriétaire** devient un propriétaire de flotte une fois enregistré sous Propriétaires, un **conducteur** devient utilisable une fois enregistré (il reçoit alors un portefeuille), et un **agent** reçoit son portefeuille float via Agents.

### Types de comptes et permissions par défaut

| Type | Qui | Ce qu'il peut faire (par défaut) |
|---|---|---|
| `admin` | Administrateurs système | Tout. |
| `office` | Personnel de bureau | Lit tout ; crée et modifie conducteurs, propriétaires, agents, motos, cartes, batteries, stations, entrepôts, portefeuilles, infractions, inventaire ; crée et modifie des utilisateurs (jamais des admins) ; lit les reçus de recharge. Aucune suppression. |
| `office_manager` | Responsable de bureau | Tout ce que fait `office`, plus : supprimer la plupart des enregistrements, créditer le float et les comptes société, lire le rapprochement, gérer les échanges (modifier, supprimer, forcer), examiner les incidents, enregistrer et annuler des ventes et remettre des motos. Peut voir les rôles (pas les modifier). |
| `sales_manager` | Ventes | Enregistre des ventes, encaisse, remet des motos, annule des ventes ; lit et écrit propriétaires et conducteurs ; crée et modifie **uniquement des comptes propriétaire et conducteur** ; lit motos, batteries, inventaire, entrepôts, portefeuilles. |
| `swapper` | Opérateur d'échange | Effectue les échanges à sa station ; lit conducteurs, motos, cartes, batteries, stations, portefeuilles ; enregistre infractions et incidents. |
| `agent` | Agent terrain | Son float et les recharges de conducteurs/propriétaires ; enregistre conducteurs et propriétaires ; lit motos, cartes, batteries, stations. |
| `rider` | Conducteur (appli mobile) | Voit ses échanges, son portefeuille et les stations. |
| `owner` | Propriétaire de flotte | Voit son portefeuille de flotte, ses motos, ses conducteurs et ses achats. |
| `viewer` | Lecture seule | Lit toutes les listes et le tableau de bord ; aucune modification. |

Libellés dans l'application : Administrateur, Support bureau (`office`), Responsable (`office_manager`), Responsable des ventes, Responsable d'échange (`swapper`), Agent terrain, Conducteur, Propriétaire de flotte, Lecture seule.

Conducteurs, propriétaires et agents sont **restreints** : ils ne voient que leurs propres données (un propriétaire voit sa flotte), quelles que soient les permissions.

> Les listes ci-dessus sont les **valeurs par défaut** de `server/src/auth/permission-catalog.ts`. Elles ne sont écrites que pour un rôle sans aucune permission ; ensuite, la base de données (écran Rôles) fait foi. Les permissions réelles d'un rôle peuvent donc différer de ce tableau. Voir la section 5.

## 2. Créer un utilisateur

Permission : `users:write` (admin, office, office_manager ; sales_manager uniquement pour les comptes propriétaire et conducteur).

1. Ouvrez **Utilisateurs** et choisissez d'ajouter un utilisateur.
2. Renseignez :

| Champ | Règle |
|---|---|
| Identifiant | 2 à 40 caractères, unique |
| Prénom, Nom | 2 à 80 caractères chacun |
| E-mail | adresse valide, unique (stockée en minuscules) |
| Mot de passe | 8 à 128 caractères |
| Type | l'un des types ci-dessus |
| Téléphone | facultatif, 30 caractères max., unique s'il est donné |
| Adresse | facultatif, 200 caractères max. |
| Pièce d'identité (NID) | facultatif, 40 caractères max., unique s'il est donné |
| Photo | facultatif |
| Actif | oui par défaut |
| Station | **opérateurs d'échange uniquement**, facultatif : la station où ils travaillent |
| Propriétaire (flotte) | **conducteurs uniquement**, facultatif : le propriétaire de flotte |

3. Enregistrez. La personne peut se connecter avec l'identifiant ou l'e-mail et le mot de passe.

Le tableau indique ce que le serveur accepte. Le formulaire web **Ajouter un utilisateur** ne demande que le type, l'identifiant, les noms, l'e-mail, le mot de passe et le téléphone, plus la station pour un opérateur d'échange (onglet **Station**). Adresse, pièce d'identité et photo s'ajoutent plus tard avec **Modifier**, ou dans l'onglet **Profil** lors de l'enregistrement comme conducteur, propriétaire ou agent. Le propriétaire de flotte d'un conducteur se choisit à l'enregistrement du conducteur, ou avec **Affecter le propriétaire** dans la liste Utilisateurs.

À savoir :
- Seul un **administrateur** peut créer un admin.
- Un **responsable des ventes** ne peut créer que des comptes `owner` et `rider`.
- Un compte **propriétaire** ou **agent** ne peut pas être lié à un propriétaire de flotte ; seul un conducteur le peut.
- Un compte **inactif** ne peut pas être créé avec une station ou un propriétaire de flotte.
- Créer un compte propriétaire ne crée **pas** la fiche propriétaire ni son portefeuille. Enregistrez ensuite le propriétaire sous **Propriétaires**.
- Créer un compte conducteur n'ouvre **pas** son portefeuille. Enregistrez le conducteur (section 3).

## 3. Enregistrer un conducteur
Un compte conducteur doit être *enregistré* avant d'être rechargé ou utilisé pour des échanges. L'enregistrement le lie à un propriétaire de flotte et ouvre son portefeuille.
- Permission `riders:write`. Choisissez le compte conducteur et le propriétaire de flotte.
- Uniquement les comptes de type conducteur, actifs et pas encore enregistrés. Un conducteur ne s'enregistre qu'une fois.
- Pour lister les conducteurs en attente, filtrez Utilisateurs par type conducteur et « en attente d'enregistrement ».

## 4. Modifier, désactiver et réactiver

**Modifier** (`users:write`) : changez n'importe quel champ de la section 2, y compris le type (qui change le rôle) et le mot de passe.
- Vous **ne pouvez pas changer votre propre type**. Demandez à un autre administrateur ou responsable de bureau.
- Passer à un type autre qu'opérateur d'échange efface la station. Seuls les conducteurs peuvent avoir un propriétaire de flotte.
- Seul un administrateur peut modifier un admin, promouvoir quelqu'un admin ou désactiver un admin.

**Désactiver** (dans l'application web : l'action **Désactiver** sur la ligne de l'utilisateur, qui exige `users:delete`, détenu par défaut par les seuls admins ; le formulaire de modification web n'a pas d'interrupteur Actif, même si l'API accepte aussi `isActive: false` avec `users:write`) : l'utilisateur ne peut plus se connecter. Son mot de passe est supprimé et sa station retirée. Les données sont conservées. Vous ne pouvez pas vous désactiver vous-même.

**Réactiver** : **Modifiez** l'utilisateur, choisissez **Autoriser la connexion (réactiver le compte)** sous **Connexion** **et définissez un nouveau mot de passe** dans le même enregistrement. Tant qu'un compte est désactivé, rien d'autre ne peut y être modifié.

> Désactiver n'est pas effacer. Pour le droit à l'oubli, voir la section 7.

## 5. Écran Rôles
Permission `roles:read` pour voir, `roles:write` pour modifier, `roles:delete` pour supprimer. Par défaut, seuls les administrateurs les détiennent (les responsables de bureau peuvent voir).

- **Créer un rôle** : un nom de 2 à 50 caractères, unique.
- **Définir les permissions** : remplace toute la liste d'un rôle à partir du catalogue des permissions connues. Une permission inconnue est refusée.
- **Renommer / supprimer** un rôle.

Limites importantes, d'après le code :
- Le type d'un compte doit être l'un des types **intégrés** (admin, office, office_manager, sales_manager, swapper, agent, rider, owner, viewer). Un nouveau rôle personnalisé peut avoir des permissions mais **ne peut pas être attribué à un utilisateur via le champ type** : les rôles personnalisés n'ont donc aucun effet aujourd'hui.
- Au démarrage du serveur, un rôle intégré **sans aucune permission** reçoit ses valeurs par défaut. Un rôle qui a déjà une permission n'est pas touché : les modifications faites dans l'écran Rôles survivent aux redémarrages. La commande `npm run seed:permissions` est destructive : elle remplace de force les permissions de tous les rôles intégrés par les valeurs par défaut, en supprimant les modifications faites dans l'écran Rôles.

## 6. Connexion, mot de passe et profil

| Action | Comment |
|---|---|
| Se connecter | Identifiant **ou** e-mail, plus mot de passe (8 à 128 caractères). Un compte désactivé ou effacé reçoit le même message « Identifiants invalides ». Le jeton dure 8 heures par défaut (`JWT_EXPIRES_IN`). |
| Inscription libre | Publique. Crée un compte **conducteur** et connecte. Le conducteur doit encore être enregistré (section 3). |
| Mot de passe oublié | Saisissez votre e-mail. La réponse est toujours « Si un compte existe pour cet e-mail, nous avons envoyé les instructions. » : personne ne peut tester l'existence d'un e-mail. Le lien est valable 1 heure et nécessite que l'e-mail soit configuré ([Configuration](../../guide-developpeur/configuration.md)). |
| Réinitialiser | Ouvrez le lien et saisissez un nouveau mot de passe. |
| Modifier mon profil | Nom, identifiant, e-mail, téléphone, adresse, photo. Changer le mot de passe exige aussi le **mot de passe actuel**. Vous ne pouvez pas changer votre type ni votre rôle. |

## 7. Effacement d'un compte (droit à l'oubli)
Un utilisateur connecté peut demander l'effacement de son compte. Les personnes effacées disparaissent des listes ; leurs enregistrements restent, anonymisés, pour l'intégrité du grand livre.

1. L'utilisateur ouvre **Compte** et demande l'effacement (avec un motif facultatif).
2. **Conducteurs, propriétaires, agents et lecture seule :** confirmation par mot de passe, exécution immédiate.
3. **Personnel** (admin, office, responsable, responsable des ventes, opérateur d'échange) : la demande attend dans **Demandes d'effacement** l'approbation ou le rejet d'un administrateur. On ne peut pas approuver sa propre demande, et l'effacement d'un **admin** exige un second administrateur.
4. Blocages : un échange en cours (terminez-le ou annulez-le), ou un solde de portefeuille. Un solde non nul doit être accepté comme **perdu** (il va au compte de soldes confisqués de la société, voir [Grand livre](grand-livre-et-portefeuilles.md)).

## 8. Erreurs attendues

| Code | Message | Cause et solution |
|---|---|---|
| `auth.invalidCredentials` (401) | Identifiants invalides. | Mauvais identifiant/e-mail ou mot de passe, ou compte désactivé ou effacé. |
| `auth.invalidResetToken` | Lien de réinitialisation invalide ou expiré. | Demandez un nouveau lien (valable 1 heure). |
| `auth.profileCurrentPasswordRequired` | Le mot de passe actuel est requis pour en définir un nouveau. | Renseignez le mot de passe actuel. |
| `auth.profileCurrentPasswordIncorrect` | Mot de passe actuel incorrect. | Ressaisissez-le, ou utilisez « mot de passe oublié ». |
| `auth.profileNoFields` | Indiquez au moins un champ à modifier. | Modifiez quelque chose avant d'enregistrer. |
| `auth.profileNoPassword` | Ce compte n'a pas de mot de passe. Utilisez la procédure « mot de passe oublié ». | Réinitialisez par e-mail. |
| `auth.profileDuplicateIdentity` | Un utilisateur avec cet e-mail, identifiant ou téléphone existe déjà | Choisissez d'autres valeurs. |
| `auth.roleNotProvisioned` | Le rôle « {type} » n'est pas configuré. Exécutez npm run seed:permissions. | Développeur : voir la section 9 (attention, cette commande est destructive). |
| `users.duplicateIdentity` | Un utilisateur avec cet e-mail, identifiant, téléphone ou NID existe déjà | Retrouvez l'utilisateur existant ou changez la valeur. |
| `users.adminAccountRequiresAdmin` (403) | Seul un administrateur peut créer, promouvoir, modifier ou désactiver des comptes administrateur | Demandez à un administrateur. |
| `users.customerAccountsOnly` (403) | Un responsable des ventes ne peut créer ou modifier que des comptes propriétaire et conducteur | Demandez à un responsable de bureau. |
| `users.cannotChangeOwnType` (403) | Vous ne pouvez pas modifier le type de votre propre compte ; demandez à un autre administrateur ou responsable de bureau | Demandez à quelqu'un d'autre. |
| `users.cannotDeactivateSelf` | Vous ne pouvez pas désactiver votre propre compte | Demandez à quelqu'un d'autre. |
| `users.inactiveMustReactivateFirst` | Réactivez le compte (autoriser la connexion) avant de modifier le profil ou les affectations | Réactivez, avec un nouveau mot de passe. |
| `users.reactivationRequiresPassword` | Définissez un nouveau mot de passe pour réactiver un compte désactivé | Ajoutez un mot de passe dans le même enregistrement. |
| `users.inactiveCannotAssignOnCreate` | Impossible de créer un compte inactif avec une affectation station ou propriétaire de flotte | Créez-le actif, ou retirez l'affectation. |
| `users.inactiveAccount` | Le compte utilisateur est désactivé et ne peut pas être affecté (id {userId}) | Réactivez l'utilisateur d'abord. |
| `users.swapperStationOnly` | Seuls les comptes échangeur peuvent être affectés à une station | Passez le type à opérateur d'échange. |
| `users.stationNotFound` | Station introuvable (id {stationId}) | Choisissez une station existante. |
| `users.ownerNotFound` | Propriétaire introuvable (id {ownerId}) | Enregistrez d'abord le propriétaire. |
| `users.userNotFound` | Utilisateur introuvable (id {userId}) | Mauvais ID. |
| `users.mustBeRider` | Seuls les comptes conducteur peuvent être enregistrés comme conducteurs | Utilisez un compte de type conducteur. |
| `users.riderAlreadyRegistered` | Ce conducteur est déjà enregistré | Rien à faire. |
| `users.riderRequiresOwner` | Les conducteurs doivent être rattachés à un propriétaire (ownerId) | Choisissez un propriétaire de flotte. |
| `fleet.ownerPortalNoOwnerId` | Les comptes propriétaire portail ne doivent pas définir ownerId ; liez via Owner.userId | Retirez le propriétaire de flotte d'un compte propriétaire. |
| `fleet.agentNoOwnerId` | Les comptes agent ne doivent pas avoir ownerId | Idem, pour les agents. |
| `fleet.onlyRidersOwnerId` | Seuls les conducteurs peuvent avoir ownerId | Idem, pour les autres types. |
| `roles.duplicateRole` | Un rôle avec ce nom existe déjà | Choisissez un autre nom. |
| `roles.unknownPermission` | Permission inconnue : {names} | N'utilisez que des noms du catalogue. |
| `erasure.activeRequestExists` | Une demande d'effacement est déjà en cours | Attendez sa fin. |
| `erasure.staffRequiresApproval` | Les comptes staff doivent attendre l'approbation d'un administrateur | Un administrateur doit approuver. |
| `erasure.confirmPasswordRequired` / `erasure.confirmPasswordIncorrect` | Le mot de passe est requis pour confirmer l'effacement / Mot de passe incorrect | Saisissez votre mot de passe. |
| `erasure.openSwapInProgress` | Terminez ou annulez les échanges en cours avant d'effacer le compte | Clôturez l'échange. |
| `erasure.walletBalanceRemaining` / `erasure.forfeitureRequired` | Le solde doit être nul ou vous devez accepter la perte du solde / Acceptez la perte du solde pour continuer | Dépensez le solde ou acceptez la perte. |
| `erasure.cannotApproveOwnErasure` | Vous ne pouvez pas approuver votre propre demande | Un autre administrateur doit approuver. |
| `erasure.adminFourEyesRequired` | L'effacement d'un administrateur requiert un autre administrateur | Idem. |
| `erasure.alreadyErased` | Ce compte a déjà été effacé | Rien à faire. |
| `erasure.requestNotFound` / `erasure.requestNotConfirmable` | Demande d'effacement introuvable / Cette demande d'effacement ne peut pas être confirmée | La demande est déjà traitée ou n'existe pas. |
| 403, sans code | Permission insuffisante, ou « Only back-office staff may list swappers » (en anglais) | Demandez un rôle disposant de la permission. |

## 9. Notes pour les développeurs
- Authentification : jeton JWT. `POST /auth/login`, `/auth/signup`, `/auth/forgot-password`, `/auth/reset-password` sont publics ; `GET`/`PATCH /auth/me` pour le profil ; `/auth/erasure-request` (créer, confirmer, lire) et `/admin/erasure-requests` (liste admin, `:id/approve`, `:id/reject`).
- Utilisateurs : `GET /users` (paginé : `limit`, `cursor` ; filtres `type`, `activeOnly`, `registered`), `GET /users/:id`, `POST /users`, `PATCH /users/:id`, `DELETE /users/:id` (désactive), `POST /users/riders`, `GET /users/riders`, `GET /users/swappers`. Documentation interactive sur `/api/docs`.
- Rôles : `GET /roles`, `GET /roles/permission-catalog`, `POST /roles`, `PATCH /roles/:id`, `PUT /roles/:id/permissions`, `DELETE /roles/:id`.
- Les valeurs par défaut sont dans `server/src/auth/permission-catalog.ts` (`DEFAULT_ROLE_PERMISSIONS`) et ne s'appliquent au démarrage qu'aux rôles sans permission (`default-role-permissions.seed.ts`, `bootstrapDefaultRolePermissions`).
- Gardes : `JwtAuthGuard` puis `PermissionsGuard`, avec `@RequirePermissions(...)`. La restriction de lecture des conducteurs, propriétaires et agents est dans `auth/read-scope.ts`. Les gardes par type de compte sont dans `users/admin-account-guard.ts`.
- Les mots de passe sont hachés ; l'API ne renvoie jamais le hachage (`presentSafeUser`). Les utilisateurs effacés sont filtrés par `VISIBLE_USER_WHERE`.
- Créez le premier administrateur avec `npm run bootstrap:admin` ([Configuration](../../guide-developpeur/configuration.md)).

## 10. Limites connues
- Un rôle personnalisé ne peut pas être attribué à un utilisateur (le type est limité aux noms intégrés).
- La désactivation efface le mot de passe : la réactivation exige toujours un nouveau mot de passe.
- Les permissions « riders » sont marquées obsolètes dans le code mais restent utilisées.
- Aucun verrouillage de connexion ni limitation de débit n'a été trouvé dans le code. TODO(owner) : confirmer si l'hébergeur ou le proxy limite les tentatives.

## 11. TODO(owner)
- TODO(owner) : qui peut détenir le rôle admin, et la procédure pour l'accorder.
- TODO(owner) : politique de mot de passe au-delà de 8 caractères, le cas échéant.
- TODO(owner) : liste de contrôle d'arrivée et de départ du personnel.
