# Bureau à distance Windows Server et MFA

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Déployer les services Bureau à distance (RDS) et préparer une authentification multifacteur sans solution propriétaire pour le second facteur.

## Mise en œuvre

J’ai monté un environnement RDS sous Windows Server 2025 et configuré une chaîne d’authentification avec FreeRADIUS et privacyIDEA. J’ai configuré la passerelle RDS pour pointer vers ce serveur RADIUS.

## Vérification documentée

Le test direct côté RADIUS a été accepté et a validé le fonctionnement du serveur MFA.

## Limites

Une connexion de bout en bout via la passerelle RDS restait à vérifier. Le serveur de laboratoire regroupait des rôles qui seraient séparés en production.
