# Cluster Proxmox VE, Ceph et haute disponibilité

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Mettre en place une plateforme de virtualisation qui redémarre automatiquement une VM sur un autre hôte quand son nœud tombe.

## Mise en œuvre

J’ai monté un cluster Proxmox de trois nœuds, mis en place un stockage distribué Ceph et configuré la haute disponibilité d’une VM. J’ai aligné les versions Proxmox et corrigé un problème de démarrage en passant l’un des hôtes en UEFI.

## Vérification documentée

Après avoir arrêté un nœud lors du TP, la VM a redémarré automatiquement sur un autre nœud. La bascule n’était pas instantanée : environ deux minutes dans ce laboratoire.

## Limites

Ce TP valide le redémarrage automatique dans ce scénario. Il ne démontre ni une absence totale d’interruption ni une restauration depuis sauvegarde.
