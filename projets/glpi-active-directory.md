# GLPI et Active Directory : authentification et droits

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Centraliser la connexion à GLPI et séparer les droits de traitement et de clôture des tickets.

## Mise en œuvre

J’ai relié GLPI à Windows Server 2022 avec un compte LDAP dédié, importé des utilisateurs et des groupes, puis associé automatiquement les profils GLPI aux groupes de l’annuaire.

## Bilan

TP réussi : un utilisateur de l’annuaire s’est connecté à GLPI. Le technicien a pu résoudre un ticket et les droits de clôture étaient réservés à l’administrateur.
