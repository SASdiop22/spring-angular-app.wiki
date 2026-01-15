L'application utilise une architecture de sécurité basée sur Spring Security 6 et les JSON Web Tokens (JWT). C'est un système stateless (sans session côté serveur), idéal pour les applications web et mobiles.


### 1. Le Flux d'Authentification (Login)

C'est le point d'entrée pour les utilisateurs. Le processus se déroule dans AuthController.

    Réception des identifiants : L'utilisateur envoie son username et son password via AuthRequestDTO.

    Vérification : L' AuthenticationManager compare ces informations avec celles de la base de données (hachées en BCrypt).

    Génération du Token si les identifiants sont corrects, le JwtService crée un jeton signé numériquement. Ce jeton contient l'identité de l'utilisateur et une date d'expiration (4 heures dans votre code).

    Réponse : Le serveur renvoie ce jeton dans AuthResponseDTO. Le client (Frontend) devra le stocker pour ses prochaines requêtes.

### 2. Le Mécanisme de Validation (JwtAuthFilter)

Une fois connecté, l'utilisateur ne renvoie plus son mot de passe, mais son Token JWT dans l'en-tête Authorization: Bearer <token>.

    Interception : Votre classe JwtAuthFilter intercepte chaque requête HTTP avant qu'elle n'atteigne vos contrôleurs.

    Extraction : Le filtre extrait le nom d'utilisateur du jeton.

    Validation : Il vérifie si le jeton est encore valide et n'a pas expiré.

    Contexte de Sécurité : Si tout est OK, il injecte l'utilisateur dans le SecurityContextHolder. Pour Spring, l'utilisateur est alors considéré comme "authentifié" pour la durée de cette requête précise.

### 3. Autorisations et Rôles (RBAC)

Votre application utilise le Role-Based Access Control (RBAC). Les permissions sont définies par des rôles (ROLE_CANDIDAT, ROLE_RH, ROLE_ADMIN).

    AuthUserDetails : Cette classe fait le pont entre votre base de données et Spring Security. Elle transforme les rôles de votre entité User en GrantedAuthorities.

    Protection des Endpoints : Vous utilisez l'annotation @PreAuthorize dans vos contrôleurs pour restreindre l'accès :

        @PreAuthorize("hasAuthority('ROLE_ADMIN')") : Réservé aux administrateurs (ex: voir tous les utilisateurs).
        @PreAuthorize("hasAnyAuthority('ROLE_RH', 'ROLE_ADMIN')") : Accessible au personnel RH et Admin (ex: publier une offre).

### 4. Sécurité Avancée : La Logique de Propriété

Vous avez implémenté une couche de sécurité plus fine avec SecurityService. Cela permet de vérifier non seulement le rôle, mais aussi si l'utilisateur a le droit d'agir sur une donnée spécifique.

    Exemple dans CandidatController : @PreAuthorize("hasRole('CANDIDAT') and @securityService.isOwner(#id)") Ici, un candidat peut voir un profil, mais uniquement le sien. Le SecurityService compare l'ID demandé avec l'ID de l'utilisateur connecté extrait du token.