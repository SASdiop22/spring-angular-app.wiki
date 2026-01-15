Classes DTO (Data Transfer Objects). Elles constituent la couche de représentation de votre application, permettant d'exposer les données vers le front-end ou les API externes tout en protégeant l'intégrité de vos entités JPA.

### 1. Objets de Transfert des Utilisateurs (User, Candidat, EmployeDTO)

Cette structure permet d'aplatir les relations complexes @OneToOne pour faciliter la consommation par le Front-end :

    Découplage et Sécurité : UserDTO ne transporte que les informations essentielles. Il masque le mot de passe et remplace les entités de rôles par un Set<String>, simplifiant la gestion des droits côté client.

    Vues Spécialisées : CandidatDTO et EmployeDTO extraient les champs métiers (poste, département, ville) tout en incluant des champs calculés comme rgpdCompliant, évitant ainsi au Front-end de recalculer la règle des 2 ans.

    Navigation par ID : Pour éviter les cycles de sérialisation JSON infinies, vous utilisez des IDs de référence (referentId, employeProfileId) plutôt que d'embarquer les objets complets.

    Précision sur l'identité : Les DTO de profils (CandidatDTO, EmployeDTO) intègrent par délégation les champs d'identité (email, username) pour permettre un affichage complet du profil sans nécessiter de jointure manuelle par le client.


* Aplatissement (Flattening) : Centralisation des données de l'identité (email, username) au sein des DTO de profils métiers pour limiter le nombre d'appels API.

* Logique de Présentation : Utilisation de nomComplet dans EmployeDTO, idéal pour l'affichage UI sans manipulation de chaînes côté client.

### 2. Flux de Recrutement et Offres (JobOffer & ApplicationDTO)

Ces objets portent les données nécessaires au cycle de vie des annonces et des dossiers de candidature :

    Enrichissement RH : JobOfferDTO inclut les champs salaryRange et remoteDays (Spec 2.A) qui ne sont exposés que lorsque l'offre passe en statut OPEN.

    Suivi Chronologique : ApplicationDTO embarque une liste de ApplicationNoteDTO, permettant d'afficher l'historique complet d'un candidat dans une seule vue "Détail".

    Commandes de changement d'état : ApplicationStatusUpdateDTO sert de commande simplifiée pour les transitions d'état (ex: Rejet avec motif), tandis que ApplicationDTO reste l'objet pivot contenant les informations logistiques de l'entretien (date, lieu).




* Validation : Présence d'annotations de validation (@NotNull) sur les DTO de mise à jour, assurant l'intégrité des données avant qu'elles n'atteignent les services.

* Typage énuméré : Utilisation cohérente des Enum (JobStatusEnum, ApplicationStatusEnum) pour garantir la correspondance exacte avec les règles métiers des entités.

### 3. Communication Interne (ApplicationNoteDTO)

Ce DTO est dédié à la transparence du suivi entre les collaborateurs RH et les Demandeurs :

    Anonymisation partielle : Au lieu de transmettre l'entité UserEntity complète de l'auteur, le DTO ne transmet que le authorName.

    Contextualisation : Le champ stepName permet de catégoriser la note (ex: "Entretien Technique"), facilitant le filtrage dans l'interface de suivi.

    Précision sur la liaison :Le ApplicationNoteDTO inclut un applicationId optionnel, facilitant le mapping inverse lors de la création d'une note via une API REST.


* Légèreté : Structure minimaliste visant uniquement l'affichage chronologique (createdAt) et le contenu textuel.

### 4. À consolider :

    Masquage des données sensibles : Assurez-vous que ApplicationNoteDTO ne soit jamais renvoyé vers un profil ayant le rôle CANDIDAT, car ces notes sont strictement internes selon vos spécifications.

    Validation d'intervalle : Sur JobOfferDTO, vous avez importé @Max et @Min. Il pourrait être pertinent de les appliquer sur remoteDays (ex: 0 à 5) pour renforcer la validation dès la couche DTO.
