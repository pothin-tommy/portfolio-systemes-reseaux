# Bureau à distance Windows Server et MFA

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Déployer les services Bureau à distance (RDS) et préparer une authentification multifacteur sans solution propriétaire pour le second facteur.

## Mise en œuvre

J’ai monté un environnement RDS sous Windows Server 2025 et configuré une chaîne d’authentification avec FreeRADIUS et privacyIDEA. J’ai configuré la passerelle RDS pour pointer vers ce serveur RADIUS.

## Bilan

Test du serveur MFA réussi : FreeRADIUS et privacyIDEA ont traité la demande de test et retourné une réponse d’acceptation.
