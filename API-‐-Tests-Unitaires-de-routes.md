### 1. JobOfferController (Cycle de vie & Visibilité)

    Validation des accès : Tu vérifies qu'un utilisateur non authentifié peut lister les offres OPEN, mais reçoit une 401/403 s'il tente d'accéder au "Back-Office" (/privilege).

    Logique de création : Test du passage automatique en statut DRAFT lors de la création par un admin/employé.

    Recherche : Validation du filtrage par mot-clé (ex: "Architecte").

### 2. CandidatController (Gestion du Profil & RGPD)

    Isolation des données : Test crucial où "Sophie" tente de voir le profil de "Jean", ce qui doit retourner un 403 Forbidden. Cela valide ton @securityService.isOwner.

    Endpoint utilitaire : Utilisation de /me pour permettre au candidat de récupérer ses infos sans connaître son ID à l'avance.

    RGPD : Test de la route renew-consent pour réinitialiser la date de validité.

### 3. EmployeController (Organisation interne)

    Filtres RH : Vérification que l'admin peut extraire uniquement les profils ayant le flag rhPrivilege.

    Hiérarchie : Test de la route /recruits qui permet à un manager de voir la liste des employés qui lui sont rattachés.

    Sécurité : Validation qu'un employé simple ne peut pas lister les autres "Demandeurs de poste".

### 4. UserController (Administration Technique)

    Gestion Administrative : Ce fichier teste la liste brute des utilisateurs (réservée à l'ADMIN).

    Assignation manuelle : Test de la route assign-referent pour lier manuellement un candidat à un employé, indépendamment du flux d'embauche automatique.

    Vérification RGPD technique : Route pour vérifier si un ID utilisateur est toujours conforme à la règle des 2 ans.

### 5. ApplicationController (Candidatures - Version brute)

    Soumission de candidature : Test de l'endpoint /apply avec passage de paramètres en Query (jobOfferId, candidateId) et le CV.

    Intégrité : Vérification que la liste des candidatures renvoie bien les objets liés (Job, Candidate) pour validation des DTO.