### 1. Gestion de la Conformité et Sécurité

    Conformité RGPD : Le CandidatRepository implémente la logique de validation du consentement via isConsentValid et permet d'identifier les profils dont le consentement a expiré (plus de 2 ans) pour le nettoyage des données.

    Sécurité et Accès : UserRepository et UserRoleRepository fournissent les méthodes nécessaires pour l'authentification (findByUsername, findByEmail) et la récupération des rôles.

### 2. Fonctionnalités Métier Avancées

    Recrutement (Candidatures) : ApplicationRepository permet de classer les candidats par score de pertinence (findByJobOrderByMatchingScoreDesc) et d'éviter les doublons de postulation.

    Suivi des Entretiens : ApplicationNoteRepository facilite la lecture chronologique des étapes de recrutement pour un candidat donné.

    Structure Organisationnelle : EmployeRepository permet de filtrer les utilisateurs par département ou par privilèges spécifiques (RH, Demandeur de poste).

### 3. Recherche et Filtrage

    Offres d'emploi : JobOfferRepository propose des recherches textuelles insensibles à la casse dans les titres et descriptions, ainsi qu'un filtrage par statut (DRAFT, OPEN, etc.).

    Relations : Le UserRepository permet de retrouver tous les employés recrutés liés à un référent spécifique, ce qui appuie la spécification fonctionnelle de succès du recrutement.