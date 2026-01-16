Introduction

Cette documentation décrit l'architecture et les composants de la partie frontend de l'application Spring-Angular. L'application est développée avec **Angular 17** et communique avec un backend Spring Boot.

## Structure du Projet

L'application suit une structure modulaire standard Angular :

```
src/app/
├── guards/             # Gardes de navigation (Sécurité)
├── interceptors/       # Intercepteurs HTTP
├── models/            # Interfaces TypeScript
├── pages/             # Composants de pages (Vues principales)
├── services/          # Services pour la logique métier et les appels API
├── app-routing.module.ts # Configuration des routes
└── app.module.ts      # Module principal
```

## Composants Principaux (Pages)

Les vues principales sont situées dans `src/app/pages/` :

*   **LoginComponent** (`/pages/login`):
    *   Gère l'authentification des utilisateurs.
    *   Utilise `AuthService` pour envoyer les identifiants au backend.
*   **FolderListComponent** (`/pages/folder-list`):
    *   Page d'accueil après connexion.
    *   Affiche la liste des dossiers disponibles à la racine.
    *   Permet la navigation vers le contenu d'un dossier.
    *   Route par défaut protégée.
*   **FileListComponent** (`/pages/file-list`):
    *   Affiche les fichiers contenus dans un dossier spécifique.
    *   Accessible via la route `/folder/:id`.

## Routing

Le fichier `app-routing.module.ts` définit la navigation :

```typescript
const routes: Routes = [
  { path: "login", component: LoginComponent },
  { path: "", component: FolderListComponent, canActivate: [AuthGuard] },
  { path: "folder/:id", component: FileListComponent, canActivate: [AuthGuard] },
  { path: "**", pathMatch: 'full', redirectTo: "/" } // Redirection par défaut
];
```

## Sécurité et Authentification

L'authentification est gérée via un token JWT (JSON Web Token).

### 1. AuthService (`src/app/services/auth.service.ts`)
*   Gère la connexion (`login`).
*   Stocke le token en `sessionStorage`.
*   Fournit la méthode `authenticated()` pour vérifier si un utilisateur est connecté.

### 2. AuthGuard (`src/app/guards/AuthGuard.ts`)
*   Protège les routes sécurisées (Accueil, Liste de fichiers).
*   Vérifie si l'utilisateur est authentifié via `AuthService`.
*   Redirige vers `/login` si l'utilisateur n'est pas connecté.

### 3. JwtInterceptor (`src/app/interceptors/JwtInterceptor.ts`)
*   Intercepte toutes les requêtes HTTP sortantes.
*   Ajoute automatiquement le header `Authorization: Bearer <TOKEN>` si un token est présent en session.

## Configuration Backend

L'URL du backend est centralisée dans `src/environments/environment.ts` :

```typescript
export const environment = {
  production: false,
  backend: {
    protocol: "http",
    host: "localhost",
    port: "8080"
  }
};
```

Une fonction utilitaire `geturl()` permet de construire l'URL de base pour les appels API.

## Modèles de Données

Les interfaces TypeScript (`src/app/models/`) assurent le typage des échanges avec le backend :

*   **AuthRequest** / **AuthResponse**: Pour l'authentification.
*   **Folder**: Représente un dossier.
*   **File**: Représente un fichier.

## Dépendances Clés

*   **@angular/material**: Utilisé pour les composants UI (Tableaux, Cartes, Formulaires).
*   **RxJS**: Pour la gestion asynchrone (Observables).
