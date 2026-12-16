# GLPI et Active Directory : authentification et droits

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Centraliser la connexion à GLPI et séparer les droits de traitement et de clôture des tickets.

## Mise en œuvre

J’ai relié GLPI à Windows Server 2022 avec un compte LDAP dédié, importé des utilisateurs et des groupes, puis associé automatiquement les profils GLPI aux groupes de l’annuaire.

## Vérification documentée

Un utilisateur de l’annuaire s’est authentifié dans GLPI. Le profil technicien pouvait résoudre un ticket sans le clôturer ; la clôture restait réservée à l’administrateur.

## Limites

Ce compte rendu valide le fonctionnement en LDAP dans le laboratoire. Une diffusion en production demanderait une connexion chiffrée et une chaîne de confiance vérifiée.
