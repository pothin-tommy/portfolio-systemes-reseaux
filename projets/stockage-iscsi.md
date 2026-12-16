# Stockage iSCSI Debian et partages Windows Server

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Fournir du stockage à un serveur de fichiers Windows et vérifier la séparation des accès.

## Mise en œuvre

J’ai configuré Debian comme cible iSCSI et Windows Server comme initiateur. Deux volumes simulant un niveau rapide et un niveau standard ont été utilisés dans Storage Spaces. J’ai configuré des partages SMB avec des droits par groupes et des quotas.

## Bilan

TP réussi : Windows Server a utilisé le stockage iSCSI fourni par Debian. Le client a accédé au partage autorisé et s’est vu refuser l’accès à l’autre partage.
