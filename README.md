# Tommy Pothin | Systèmes et réseaux

Technicien supérieur systèmes et réseaux (TSSR), également titulaire du titre de technicien d’assistance en informatique (TAI). Je recherche un poste de **technicien supérieur systèmes et réseaux** ou d’**administrateur systèmes et réseaux junior** à La Réunion.

Lors de mes stages, j’ai travaillé sur l’assistance aux utilisateurs, le brassage en baie, les VLAN et le déploiement de serveurs. Ce portfolio présente des projets personnels qui prolongent cette pratique, avec les choix d’architecture et les vérifications réalisées.

## 🛡️ Projet cybersécurité

**Supervision, cybersécurité et automatisation d'une infrastructure**

Intégration de **NetBox, Zabbix, Wazuh et n8n** ; historique PostgreSQL et tableau de bord Grafana. **47 événements centralisés sur un périmètre pilote.**

[Découvrir le projet complet, l'architecture et les captures d'écran →](projets/supervision-cybersecurite.md)

---

## Travaux pratiques TSSR

| Projet | Résultat documenté |
| --- | --- |
| [Cluster Proxmox VE et Ceph](projets/proxmox-ceph-ha.md) | Redémarrage automatique d’une VM après la panne d’un nœud |
| [VPN IPsec avec Cisco](projets/vpn-ipsec-cisco.md) | Connectivité intersites et compteurs de chiffrement vérifiés |
| [GLPI et Active Directory](projets/glpi-active-directory.md) | Authentification et attribution de droits distincts par groupe |
| [Stockage iSCSI Debian et Windows Server](projets/stockage-iscsi.md) | Accès au partage autorisé et refus sur un partage hors périmètre |
| [Bureau à distance et MFA](projets/rds-mfa.md) | Test du serveur MFA via RADIUS réussi |
| [Supervision Zabbix avec Docker](projets/zabbix-docker.md) | Remontée de métriques d’une VM Debian vérifiée |

## Autres TP documentés dans le Drive

| Projet | Objectif |
| --- | --- |
| [Migration de Graylog](projets/migration-graylog.md) | Mettre à niveau un serveur de centralisation de journaux sous Debian. |
| [Répartition de charge avec HAProxy](projets/haproxy-debian.md) | Répartir le trafic entre plusieurs serveurs web Debian tout en conservant une base de données commune. |
| [DNS BIND9 et messagerie interne iRedMail](projets/bind9-iredmail.md) | Rendre une messagerie interne accessible par nom et vérifier plusieurs parcours de réception et d’envoi. |
| [Annuaire FreeIPA et intégration FreeRADIUS](projets/freeipa-freeradius.md) | Centraliser les identités Linux et préparer une authentification par certificat. |
| [VLAN, routage et DHCP Relay](projets/vlan-dhcp-relay.md) | Distribuer des adresses depuis un serveur DHCP central à plusieurs réseaux segmentés. |
| [FreeRADIUS, daloRADIUS et MariaDB](projets/daloradius.md) | Administrer des comptes RADIUS depuis une interface reliée à une base SQL. |
| [Wi-Fi 802.1X avec NPS et EAP-TLS](projets/wifi-nps-eap-tls.md) | Contrôler l’accès au Wi-Fi par certificat côté client. |
| [Windows LAPS et gestion des droits](projets/windows-laps.md) | Gérer les mots de passe des administrateurs locaux et contrôler qui peut les consulter. |
| [Téléphonie IP avec XiVO sur Debian](projets/xivo-telephonie.md) | Déployer un IPBX de laboratoire et configurer les éléments nécessaires à la gestion des appels. |
| [Inventaire IP avec phpIPAM](projets/phpipam.md) | Centraliser le plan d’adressage et préparer l’alimentation automatique depuis DHCP. |

## Projets personnels

| Projet | Ce que je présente |
| --- | --- |
| [Segmenter un réseau avec OPNsense et Proxmox](projets/segmentation-opnsense.md) | VLAN et règles de filtrage configurés entre les zones |
| [Sécuriser l’accès d’administration à un bastion Debian](projets/bastion-teleport.md) | SSH par clé, Teleport local, accès de secours |

**Environnement de pratique :** Debian, Windows, VMware ESXi, Proxmox VE, Hyper-V et Veeam Backup. J’ai également travaillé sur des commutateurs HP, Aruba, Cisco et Ubiquiti.

**Maîtrise de PostgreSQL et de n8n :** déploiement d’une base de données dédiée et mise en place d’un workflow d’automatisation testé dans mon homelab.

Les schémas sont simplifiés. Les adresses, noms internes, identifiants et configurations réelles ne sont pas publiés.
