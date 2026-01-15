Interfaces Spring Data JPA. Elles exploitent efficacement les conventions de nommage de Spring pour implémenter les règles métiers définies dans vos spécifications.

### 1. Gestion des Accès et Identités (UserRepository & UserRoleRepository)

Le système s'appuie sur ces dépôts pour orchestrer la sécurité et les transitions de profil :

    Authentification et Autorisation : Utilisation de l'email ou de l'username comme clés d'entrée uniques pour la récupération des entités UserEntity.

    Pivot de Onboarding : Le UserRepository permet de retrouver les recrues rattachées à un manager via findByReferentEmploye, supportant ainsi la phase de finalisation du recrutement.

    Granularité des Rôles : Le UserRoleRepository isole la gestion des noms de rôles, facilitant l'attribution dynamique des privilèges techniques.


* Conventions JPA : Utilisation de Optional<T> pour sécuriser les accès par identifiants uniques (email, username).

* Filtrage Typé : Capacité de lister les utilisateurs par UserTypeEnum directement au niveau SQL, évitant de charger tous les comptes en mémoire.

### 2. Pilotage du Recrutement (ApplicationRepository & NoteRepository)

Ces repositories gèrent le flux transactionnel des candidatures et la mémoire interne du processus :

    Suivi du Workflow : L' ApplicationRepository permet de filtrer les dossiers par offre, par candidat ou par score de matching (Spec 3.B).

    Journalisation : L' ApplicationNoteRepository reconstitue l'historique chronologique des échanges internes grâce à un tri ascendant sur la date de création.

    Unicité : Mécanisme de vérification (existsByJobAndCandidate) pour empêcher un candidat de postuler plusieurs fois à la même offre.


* Audit Trail : Tri natif OrderByCreatedAtAsc dans le repository des notes pour assurer la cohérence temporelle du "Journal de recrutement".

* Optimisation : Utilisation de méthodes existsBy... qui sont moins coûteuses qu'un findById complet lorsqu'une simple vérification de présence suffit.

### 3. Conformité et Profils Métiers (CandidatRepository & EmployeRepository)

Ces interfaces assurent le respect des règles métiers critiques (RGPD) et la segmentation des rôles internes :

    Verrou RGPD : Le CandidatRepository implémente une requête personnalisée pour valider instantanément si le consentement (moins de 2 ans) autorise une action de postulation.

    Segmentation des Privilèges : L'EmployeRepository isole les "Demandeurs de poste" et les "RH", permettant d'alimenter les tableaux de bord spécifiques à chaque rôle (Spec 1).


* Requêtes @Query : Externalisation de la logique temporelle RGPD dans une requête SQL/JPQL (COUNT(c) > 0) pour une validation haute performance.

* Jointures Implicitées : Exploitation de la navigation de propriétés (ex: findByUserEmail) pour interroger les profils métiers à partir des données de connexion sans jointures manuelles complexes.

### 4. À consolider :

    Cohérence des Types : Dans l'ApplicationRepository, certaines signatures utilisent UserEntity là où CandidatEntity (via son ID partagé) serait plus précis métierement.

    Nettoyage RGPD : La méthode findByConsentDateBefore dans CandidatRepository est prête, mais elle devra être couplée à un service de "Batch" ou un @Scheduled pour automatiser l'archivage ou la suppression.