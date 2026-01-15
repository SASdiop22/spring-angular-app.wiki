Interfaces Spring Data JPA. Elles exploitent efficacement les conventions de nommage de Spring pour implémenter les règles métiers définies dans vos spécifications.

### 1. Architecture des Utilisateurs (UserEntity)

Le système utilise une structure flexible pour gérer différents profils :

    Utilisateur de base : UserEntity contient les informations de connexion, les rôles (UserRoleEntity) et le type (UserTypeEnum).

    Profils spécialisés : Un UserEntity peut être lié via une relation @OneToOne avec @MapsId soit à un EmployeEntity, soit à un CandidatEntity.

    Parrainage : Il existe une relation récursive (referent_employe_id) permettant à un employé de parrainer ou d'encadrer une recrue.

* Composition : UserEntity centrale liée par @OneToOne avec @MapsId à EmployeEntity et CandidatEntity. Approche séparation des données techniques (auth) et des données métiers.

* Gestion des Droits : La classe UserEntity porte les méthodes de synchronisation (setupAsRhPrivilege, setupAsAdmin, etc.) qui gèrent à la fois le UserTypeEnum et la collection de UserRoleEntity.

### 2. Gestion des Offres (JobOfferEntity)

    Cycle de vie : Géré par JobStatusEnum (DRAFT, PENDING, OPEN, etc.).

    Origine : Une offre est créée par un EmployeEntity (le "creator" ou demandeur).

    Enrichissement : Le passage du statut DRAFT à OPEN permet aux RH d'ajouter des informations comme la fourchette de salaire (salaryRange) et le télétravail (remoteDays).

* Validation RH : JobOfferEntity inclut la méthode validateAndPublish qui force l'enrichissement des données (salaire, télétravail) comme exigé par la spécification 2.A.

* États des Candidatures : L'énumération ApplicationStatusEnum est complète et segmentée par phases (Réception, Évaluation, Sélection, Finalisation).

* Traçabilité : ApplicationNoteEntity permet de stocker les feedbacks internes (RH/Demandeur) sans que le candidat n'y ait accès.

### 3. Processus de Candidature (ApplicationEntity)

    Lien : Fait la jonction entre un CandidatEntity et une JobOfferEntity.

    Conformité RGPD : CandidatEntity possède une méthode isRgpdCompliant() basée sur consentDate (validité de 2 ans).

    Suivi : Les étapes sont tracées via ApplicationStatusEnum et des notes de suivi (ApplicationNoteEntity) rédigées par des recruteurs ou demandeurs.

* Lien Hiérarchique : La relation entre UserEntity et son référent est déjà présente via referent_employe_id et la méthode setReferentEmploye.

* RGPD : La méthode isRgpdCompliant() dans CandidatEntity implémente bien la règle métier des 2 ans sur le consentDate.

### 4. A consolider :

    Candidature : Dans ApplicationEntity, il-a une liste recruitmentNotes annotée @OneToMany, mais le champ est défini comme une List. Il faudra s'assurer que la cohérence avec le mappedBy = "application" dans ApplicationNoteEntity est bien gérée lors des persistances.

    Synchronisation : Lors du passage de HIRED, il faudra veiller à ce que la logique de service crée bien l'instance EmployeEntity pour le nouveau recruté tout en archivant le CandidatEntity.