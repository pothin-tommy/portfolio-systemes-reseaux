# Cluster Proxmox VE, Ceph et haute disponibilité

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Mettre en place une plateforme de virtualisation qui redémarre automatiquement une VM sur un autre hôte quand son nœud tombe.

## Mise en œuvre

J’ai monté un cluster Proxmox de trois nœuds, mis en place un stockage distribué Ceph et configuré la haute disponibilité d’une VM. J’ai aligné les versions Proxmox et corrigé un problème de démarrage en passant l’un des hôtes en UEFI.

## Bilan

TP réussi : la VM a redémarré automatiquement sur un autre nœud après l’arrêt d’un hôte. La bascule a pris environ deux minutes dans le laboratoire.
