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

## Comment je valide l’isolation

J’ai relu l’ordre des règles sur l’interface DMZ. Le tableau ci-dessous sépare le résultat attendu des essais réseau encore à faire depuis une VM de test.

| Cas de test | Attendu | État |
| --- | --- | --- |
| Résoudre un nom via le DNS autorisé | Réponse du DNS | À tester depuis la VM de test |
| Accéder à une destination HTTPS publique | Connexion réussie si la sortie autorisée fonctionne | À tester |
| Joindre l’interface d’administration de Proxmox depuis la DMZ | Refus ; recherche de la tentative dans le journal OPNsense | À tester |

Un délai d’attente seul ne prouve pas qu’un pare-feu a bloqué une connexion : je rapproche le test du journal du pare-feu et je vérifie qu’un flux autorisé fonctionne.
