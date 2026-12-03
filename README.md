# Gestion des clients et fournisseurs

Application web de stage pour centraliser les fiches clients et fournisseurs, les classer par famille et exporter des listes filtrées en PDF.

![Angular 16](https://img.shields.io/badge/Angular-16-DD0031?style=flat-square)
![TypeScript 5.1](https://img.shields.io/badge/TypeScript-5.1-3178C6?style=flat-square)
![ASP.NET Core 6.0](https://img.shields.io/badge/ASP.NET_Core-6.0-512BD4?style=flat-square)
![Entity Framework Core 6.0](https://img.shields.io/badge/Entity_Framework_Core-6.0-512BD4?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)

Pour une équipe qui tient à jour un annuaire commercial, chaque fiche rassemble les coordonnées du tiers et peut être rattachée à une famille. Le filtre par famille permet de retrouver un groupe de clients ou de fournisseurs et de générer un PDF limité aux fiches affichées.

## Fonctionnalités

| Module | Fonctionnalités |
| --- | --- |
| Clients et fournisseurs | Consulter les fiches dans des tableaux paginés, les créer, les modifier, les supprimer, les filtrer par famille et exporter le résultat en PDF. |
| Familles | Gérer les catégories par code et libellé. L’interface demande une confirmation avant la suppression d’une famille et de ses fiches associées. |
| Tableau de bord | Consulter les totaux de clients, fournisseurs, familles de clients, familles de fournisseurs et comptes utilisateurs. |
| Comptes | Se connecter par adresse e-mail, consulter la liste des comptes et gérer les comptes depuis l’écran utilisateurs selon le profil reconnu par l’interface. |

| Profil dans l’interface | Accès prévu |
| --- | --- |
| Utilisateur connecté | Tableau de bord, gestion des fiches et familles, consultation des comptes. |
| Compte de gestion | Mêmes écrans, avec les actions de création, modification et suppression des comptes activées pour l’adresse de référence définie dans Angular. |

> Le parcours de connexion émet un JWT et Angular en contrôle l’expiration. L’API applique encore des contrôles d’accès incomplets. Utiliser le prototype en local avec des données et des comptes fictifs.

## Technologies

| Catégorie | Technologies | Rôle |
| --- | --- | --- |
| Interface web | Angular 16, TypeScript 5.1, PrimeNG 16, RxJS | Navigation, formulaires, tableaux, filtres et échanges HTTP. |
| Export | jsPDF, jsPDF-AutoTable | Génération des listes PDF dans le navigateur. |
| API REST | C#, ASP.NET Core 6, Swagger UI (Swashbuckle) | Contrôleurs métier et exploration interactive des endpoints en développement. |
| Persistance | Entity Framework Core 6, SQL Server | Accès aux données, relations entre les entités et migrations du schéma. |
| Connexion | JWT, `jwt-decode` | Émission du jeton par l’API et lecture du jeton dans Angular. |

## Architecture

```mermaid
flowchart LR
    UI["Interface Angular et PrimeNG"] --> Services["Services Angular et HttpClient"]
    Services -->|Requêtes HTTP| API["Contrôleurs ASP.NET Core"]
    API --> EF["AppDbContext et Entity Framework Core"]
    EF --> DB[("SQL Server")]
    UI -->|Liste filtrée| PDF["Export PDF dans le navigateur"]
```

- **Navigation et échanges HTTP.** Les modules métier sont chargés à la demande. Les composants pilotent les formulaires et tableaux, tandis que les services Angular appellent les contrôleurs de l’API.
- **Fiches et familles.** L’API charge la famille associée lors de la lecture d’une fiche. À la suppression d’une famille, EF Core enregistre le retrait de la famille et de ses fiches associées en une seule opération.
- **Connexion.** L’écran envoie les identifiants à `POST /api/Authentifications`. En cas de succès, l’API renvoie un JWT qu’Angular conserve dans le navigateur pour gérer l’accès aux écrans.

Des services Angular liés aux ventes et à la livraison appellent des routes absentes de l’API fournie. La barre supérieure contient notamment un appel hérité du module de livraison.

## Modèle de données

Les fiches clients et fournisseurs ont chacune un champ `IdFamille` facultatif. Une famille peut regrouper plusieurs fiches. La table `Utilisateurs` porte les comptes de connexion.

```mermaid
erDiagram
    FamillesClients |o..o{ Clients : regroupe
    FamillesFournisseurs |o..o{ Fournisseurs : regroupe
    Utilisateurs
```

## Structure du projet

```text
.
├── backend/stage2025Api/             # Solution Visual Studio
│   └── stage2025Api/                 # Projet ASP.NET Core et AppDbContext
│       ├── Controllers/             # Authentification et ressources REST
│       ├── Models/                  # Entités métier
│       └── Migrations/              # Évolution du schéma SQL Server
└── front end/stage 2025/             # Projet Angular
    └── src/
        ├── app/demo/components/     # Écrans métier, accueil et connexion
        ├── app/services/            # Services HTTP et garde de navigation
        ├── app/layout/              # Structure d’interface issue du thème Sakai
        └── environments/            # URL de l’API par environnement
```

## Installation locale

**Prérequis** · Git, le SDK .NET 6, SQL Server accessible en local, Node.js 18 (à partir de 18.10) et npm. [Compatibilité Angular](https://angular.dev/reference/versions)

Une fois le projet hébergé, remplacer `URL_DU_DEPOT` par son URL de clonage.

```powershell
git clone URL_DU_DEPOT gestion-tiers
cd gestion-tiers
```

### Base de données et API

Depuis la racine, ouvrir un terminal PowerShell et adapter la chaîne de connexion à une instance de développement. L’exemple utilise SQL Server Express et l’authentification Windows. Garder les variables dans la session du terminal et générer une clé de signature propre à cet environnement.

```powershell
cd 'backend/stage2025Api/stage2025Api'
$env:ConnectionStrings__DefaultConnection = 'Server=localhost\SQLEXPRESS;Database=GestionTiersDev;Integrated Security=True;TrustServerCertificate=True'
$env:Jwt__Issuer = 'http://localhost:5202'
$env:Jwt__Audience = 'gestion-tiers-local'
$env:Jwt__Subject = 'gestion-tiers'
$keyBytes = New-Object byte[] 32
$random = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$random.GetBytes($keyBytes)
$random.Dispose()
$env:Jwt__Key = [Convert]::ToBase64String($keyBytes)

dotnet restore
dotnet tool install --global dotnet-ef --version 6.0.1
dotnet ef database update
dotnet run --launch-profile stage2025Api
```

L’installation de `dotnet-ef` se fait une seule fois si l’outil 6.x est absent. Les migrations créent le schéma sans compte initial. Sur cette base de test, ouvrir Swagger à `http://localhost:5202/swagger`, créer un compte fictif via `POST /api/Utilisateur`, puis utiliser son e-mail et son mot de passe sur l’écran de connexion. [Commandes EF Core](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)

### Interface Angular

Depuis la racine, ouvrir un second terminal. `--legacy-peer-deps` permet d’installer les versions verrouillées malgré les contraintes incompatibles des bibliothèques ZXing présentes dans le projet.

```powershell
cd 'front end/stage 2025'
npm ci --legacy-peer-deps
npm start
```

Ouvrir `http://localhost:4200`. Le frontend utilise `http://localhost:5202/api/` par défaut. L’adresse de l’API est définie dans [`environment.ts`](front%20end/stage%202025/src/environments/environment.ts) et [`environment.prod.ts`](front%20end/stage%202025/src/environments/environment.prod.ts). En développement, l’API autorise l’origine `http://localhost:4200` via CORS.

## Tests et compilation

- **Tests Angular.** Les fichiers `*.spec.ts` contiennent des tests d’instanciation Jasmine prévus pour Karma. `npm test` est déclaré, mais la configuration `karma.conf.js` et l’implémentation de l’intercepteur référencé par l’un des tests sont absentes.
- **Compilation.** `npm run build` produit l’interface statique dans `www/`. Le profil .NET lance l’API en développement. Pour héberger l’application, l’URL de l’API côté frontend et l’origine autorisée par CORS doivent correspondre aux adresses d’hébergement.

Le frontend reprend le thème Sakai de PrimeTek. [Licence du thème fournie avec le frontend](front%20end/stage%202025/LICENSE.md)
