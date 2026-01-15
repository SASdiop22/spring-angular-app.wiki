### 1. Architecture des Utilisateurs & Gestion des Rôles

Le système repose sur une séparation stricte entre l'authentification technique et les profils métiers.
Types d'utilisateurs (UserTypeEnum)

    Visiteur : Accès public (consultation et dépôt de candidature).

    Candidat : Utilisateur externe gérant son dossier.

    Employé : Collaborateur interne.

    RH : Gestionnaire administratif (possède rhPrivilege).

    Administrateur : Gestion technique (possède adminPrivilege).

Rôles Spécifiques

    Le Demandeur : Un Employé ayant le flag demandeurDePoste. Il initie le besoin en recrutement et valide les compétences techniques.

    Le Référent : Lors d'une embauche, le Demandeur devient automatiquement le référent hiérarchique du nouveau collaborateur (referent_employe_id).

2. Cycle de Vie d'une Offre d'Emploi (JobOfferEntity)

Le processus de publication est collaboratif entre le Demandeur et les RH.
<html><body>
<!--StartFragment--><html><head></head><body>
Statut | Description | Acteur Clé | Conditions de passage
-- | -- | -- | --
DRAFT | Brouillon initial. | Demandeur | Saisie de l'intitulé et des compétences.
PENDING | En attente de validation. | RH | L'offre est soumise pour révision.
OPEN | Publiée officiellement. | RH | Saisie du salaire et du télétravail.
CLOSED | Retirée du site. | RH | Clôture manuelle ou fin de validité.
FILLED | Poste pourvu. | Système | Déclenché par la validation d'une embauche.

</body></html><!--EndFragment-->
</body>
</html>