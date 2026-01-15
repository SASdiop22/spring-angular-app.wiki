### 1. Architecture des Utilisateurs (UserEntity)

Le système utilise une structure flexible pour gérer différents profils :

    Utilisateur de base : UserEntity contient les informations de connexion, les rôles (UserRoleEntity) et le type (UserTypeEnum).

    Profils spécialisés : Un UserEntity peut être lié via une relation @OneToOne avec @MapsId soit à un EmployeEntity, soit à un CandidatEntity.

    Parrainage : Il existe une relation récursive (referent_employe_id) permettant à un employé de parrainer ou d'encadrer une recrue.
#Composition plutôt qu'héritage direct : Vous avez utilisé une UserEntity centrale liée par @OneToOne avec @MapsId à EmployeEntity et CandidatEntity. C'est une excellente approche pour séparer les données techniques (auth) des données métiers.

### 2. Gestion des Offres (JobOfferEntity)

    Cycle de vie : Géré par JobStatusEnum (DRAFT, PENDING, OPEN, etc.).

    Origine : Une offre est créée par un EmployeEntity (le "creator" ou demandeur).

    Enrichissement : Le passage du statut DRAFT à OPEN permet aux RH d'ajouter des informations comme la fourchette de salaire (salaryRange) et le télétravail (remoteDays).

### 3. Processus de Candidature (ApplicationEntity)

    Lien : Fait la jonction entre un CandidatEntity et une JobOfferEntity.

    Conformité RGPD : CandidatEntity possède une méthode isRgpdCompliant() basée sur consentDate (validité de 2 ans).

    Suivi : Les étapes sont tracées via ApplicationStatusEnum et des notes de suivi (ApplicationNoteEntity) rédigées par des recruteurs ou demandeurs.