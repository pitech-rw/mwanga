# Documentation Mwanga

Documentation de la plateforme Mwanga (API NestJS dans `server/`, application Next.js dans `web/`), en français et en anglais. Index anglais : [README.md](README.md).

Les pages sont rédigées à partir du code. Les points marqués `TODO(owner)` demandent des informations que seul le propriétaire possède.

## Guide utilisateur

| Page | Contenu |
|---|---|
| [Guides pratiques](fr/guide-utilisateur/guides-pratiques.md) | Recettes pas à pas : créer un utilisateur, ajouter une moto, vendre, recharger |

### Fonctionnalités

| Page | Contenu |
|---|---|
| [Utilisateurs, rôles et accès](fr/guide-utilisateur/fonctionnalites/utilisateurs-et-roles.md) | Comptes, types de comptes, permissions, connexion, effacement |
| [Agents et recharges](fr/guide-utilisateur/fonctionnalites/agents-et-recharges.md) | Agents, float, commission, recharges, reçus |
| [Échanges de batteries](fr/guide-utilisateur/fonctionnalites/echanges-de-batteries.md) | Échanges, frais, remboursements |
| [Batteries et motos](fr/guide-utilisateur/fonctionnalites/batteries-et-motos.md) | Fiches motos et batteries, conducteurs, propriétaires |
| [Stations, entrepôts, cartes, infractions, incidents](fr/guide-utilisateur/fonctionnalites/reseau-et-conformite.md) | Réseau, cartes NFC, registres de conformité |
| [Tableau de bord, revenus et commissions](fr/guide-utilisateur/fonctionnalites/tableau-de-bord-revenus-commissions.md) | Écrans de suivi, périodes, indicateurs, relevés d'agent |
| [Recherche de transaction](fr/guide-utilisateur/fonctionnalites/recherche-de-transaction.md) | Recherche support par reçu, vente, écriture ou référence de paiement |
| [Inventaire des entrepôts](fr/guide-utilisateur/fonctionnalites/inventaire.md) | Entrepôts, stock, réception et sortie |
| [Ventes de motos](fr/guide-utilisateur/fonctionnalites/ventes-de-motos.md) | Ventes comptant et à tempérament, paiements |
| [Grand livre, portefeuilles et rapprochement](fr/guide-utilisateur/fonctionnalites/grand-livre-et-portefeuilles.md) | Grand livre, portefeuilles, comptes société, rapports |

## Guide développeur

| Page | Contenu |
|---|---|
| [Référence de configuration](fr/guide-developpeur/configuration.md) | Variables d'environnement, déploiement, CI, hébergement |
| [Construire le client mobile](fr/guide-developpeur/client-mobile.md) | Séquences d'appels d'API : connexion, échange, recharge, cartes, incidents |

## Référence

| Page | Contenu |
|---|---|
| [Catalogue des erreurs](fr/reference/catalogue-erreurs.md) | Tous les codes d'erreur de l'API, sens et solution |

## Points TODO(owner) ouverts

Listez-les avec `grep -rn "TODO(owner)" docs/fr`. Comptez-les par page avec `grep -r "TODO(owner)" docs/fr | grep -v ":#" | cut -d: -f1 | sort | uniq -c`. Les pages anglaises portent les mêmes points.

## Note de sécurité

La page de configuration renvoie à `infra.md` (racine du dépôt) pour les identifiants des serveurs. Ne versionnez pas ce fichier et ne le publiez jamais avec la documentation.
