# Stockage iSCSI Debian et partages Windows Server

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Fournir du stockage à un serveur de fichiers Windows et vérifier la séparation des accès.

## Mise en œuvre

J’ai configuré Debian comme cible iSCSI et Windows Server comme initiateur. Deux volumes simulant un niveau rapide et un niveau standard ont été utilisés dans Storage Spaces. J’ai configuré des partages SMB avec des droits par groupes et des quotas.

## Vérification documentée

Depuis un client, un utilisateur a pu accéder à son partage et lire un fichier de test. L’accès à un partage réservé à un autre groupe a été refusé.

## Limites

Les niveaux de stockage étaient simulés. Le TP ne mesure pas un gain de performances et ne remplace pas un test de sauvegarde.
