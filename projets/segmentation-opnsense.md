# Segmenter un réseau avec OPNsense et Proxmox

**Contexte :** projet personnel sur un homelab Proxmox. L’objectif était de séparer les interfaces d’administration, les services d’automatisation et une zone destinée aux services exposables (DMZ).

## Architecture simplifiée

```text
                           OPNsense
             routage et filtrage entre les zones
                  /             |             \
        Administration   Automatisation       DMZ
       hyperviseur, SSH   workflows, base    services isolés
```

## Ce que j’ai mis en place

- Séparation des zones par VLAN. Un lien virtuel transporte plusieurs VLAN entre Proxmox et OPNsense ; les machines sont rattachées à leur réseau selon leur rôle.
- Règles sur l’interface DMZ : exceptions explicites selon les besoins et blocage des destinations privées à l’aide d’un alias regroupant les plages IPv4 privées.
- L’accès d’administration est séparé du chemin qui serait utilisé pour un futur site public. Le reverse proxy public n’est pas présenté ici comme déjà déployé sur Internet.

## Bilan

Segmentation mise en place : les VLAN et les règles qui encadrent les échanges entre les zones sont configurés sur OPNsense.
