# Supervision, cybersécurité et automatisation d'une infrastructure

**Projet personnel réalisé sur Proxmox VE | Tommy Pothin | Décembre 2026**

## Objectif

J'ai conçu une chaîne de supervision et de surveillance de sécurité dans mon homelab, en m'appuyant sur des outils complémentaires. L'objectif est de centraliser les événements techniques et de sécurité, de les associer à l'inventaire des machines et de faciliter leur consultation depuis un tableau de bord unique.

Le projet reproduit plusieurs besoins d'une infrastructure d'entreprise : connaître son parc, détecter les anomalies, protéger les accès, conserver un historique et automatiser les opérations répétitives.

## Architecture de la solution

![Schéma global anonymisé du homelab](homelab-architecture.png)

*Vue logique du 30 décembre 2026 : accès privé, segmentation des VLAN, services et flux de supervision. Les projets en attente sont distingués des services opérationnels.*


```mermaid
flowchart LR
    W["Wazuh • Sécurité"] -->|API HTTPS| N["n8n • Automatisation"]
    Z["Zabbix • Supervision"] -->|API HTTPS| N
    B["NetBox • Inventaire"] -->|Réseau Docker isolé| N
    N -->|TLS| P[("PostgreSQL • Historique")]
    P -->|Lecture TLS| G["Grafana • Tableau de bord"]
```

| Outil | Fonction dans le projet |
| --- | --- |
| Proxmox VE | Hébergement des services sur des machines virtuelles |
| OPNsense | Segmentation VLAN et filtrage des flux |
| WireGuard / Teleport | Accès distant privé et portail d'accès authentifié |
| NetBox | Inventaire des machines, interfaces et adresses réseau |
| Zabbix | Supervision des équipements et services |
| Wazuh | Surveillance des événements de sécurité |
| n8n | Collecte, transformation et centralisation des données |
| PostgreSQL | Stockage, déduplication et rapprochement des données |
| Grafana | Consultation de l'historique et des indicateurs |

## Déploiement et validation des sources

### Wazuh : surveillance de la sécurité

J'ai installé le serveur Wazuh et son premier agent Linux. J'ai testé le contrôle d'intégrité des fichiers en modifiant un fichier de test, puis en vérifiant l'alerte et son empreinte SHA-256. J'ai également consulté des événements de connexion et des informations sur les vulnérabilités.

![Interface Wazuh anonymisée](supervision-wazuh.png)

*Interface Wazuh : agent actif et répartition des événements sur 24 heures.*

### Zabbix : supervision des systèmes et réseaux

J'ai déployé Zabbix sur une machine virtuelle dédiée et configuré son API avec un compte technique en lecture seule. La récupération d'un événement système réel a été testée : changement du nombre de paquets installés sous Linux. Cet événement a ensuite été transmis à la chaîne de centralisation.

### NetBox : inventaire des équipements

J'ai créé un premier inventaire de deux machines virtuelles avec leurs interfaces et leurs adresses réseau. J'ai configuré un accès API en lecture seule afin de retrouver les informations d'identification d'une machine à partir des événements collectés.

![Interface NetBox anonymisée](supervision-netbox.png)

*Inventaire initial et journal des modifications dans NetBox.*

## Automatisation et stockage des données

J'ai créé un workflow n8n composé de trois branches : consultation des API Wazuh, Zabbix et NetBox, traitement des réponses en JavaScript, puis insertion dans PostgreSQL.

- Normalisation des champs : source, date, machine, gravité et message.
- Traduction des niveaux de gravité et simplification des messages pour faciliter leur lecture.
- Filtrage des événements de sécurité selon leur gravité.
- Déduplication dans PostgreSQL grâce à une clé unique par événement, vérifiée lors de plusieurs exécutions.
- Enrichissement de l'historique avec les informations de l'inventaire NetBox.

![Workflow n8n anonymisé](supervision-n8n.png)

*Exécution du workflow : trois sources traitées, avec les résultats de collecte et de stockage.*

## Sécurisation de l'intégration

- Séparation des services par VLAN et règles de filtrage OPNsense limitées aux flux nécessaires.
- Interfaces web accessibles via un portail Teleport, avec un accès distant privé par WireGuard.
- Comptes techniques distincts et autorisations limitées aux besoins de chaque service.
- Vérification des certificats TLS pour les API Wazuh et Zabbix et pour PostgreSQL. L'API NetBox passe par un réseau Docker interne isolé.
- Compte PostgreSQL dédié à Grafana en lecture seule ; aucune ouverture publique des interfaces d'administration.

## Tableau de bord et résultats obtenus

Grafana interroge PostgreSQL pour afficher les événements centralisés. J'ai créé un tableau de bord présentant la répartition des gravités, le nombre d'événements élevés ou critiques et l'historique détaillé.

![Tableau de bord Grafana anonymisé](supervision-grafana.png)

*Tableau de bord personnalisé : synthèse des événements et historique en pleine largeur.*

**Résultats observés le 23 décembre 2026 sur le périmètre pilote :**

| Indicateur | Résultat |
| --- | ---: |
| Événements Wazuh enregistrés | 46 |
| Événements historiques Zabbix enregistrés | 1 |
| Total des événements centralisés | 47 |
| Gravité moyenne / élevée / faible | 42 / 4 / 1 |
| Gravité critique | 0 |
| Machines virtuelles inventoriées et synchronisées | 2 |

Ces chiffres correspondent à une exécution validée du workflow et à l'historique affiché dans Grafana. Les événements signalés par les outils ne constituent pas nécessairement des attaques.

## Bilan

Cette réalisation démontre ma capacité à déployer des services complémentaires, sécuriser les communications, exploiter des API, automatiser le traitement des données et concevoir un tableau de bord utile à l'administration informatique. Elle associe systèmes, réseaux, cybersécurité et automatisation dans un projet concret et vérifié sur un périmètre de laboratoire.

*Les captures ont été anonymisées : aucune adresse IP, donnée de connexion, clé, jeton ou information d'identification sensible n'est publiée.*


## Évolution du projet : gestion des vulnérabilités (30 décembre 2026)

J'ai complété la supervision avec un suivi opérationnel des CVE détectées par Wazuh. L'objectif est de distinguer les vulnérabilités pour lesquelles un correctif est indiqué de celles qui restent à surveiller.

### Collecte et traitement automatisés

- Inventaire des vulnérabilités collecté depuis Wazuh via une API sécurisée.
- Workflows n8n planifiés toutes les 15 minutes, avec traitement JavaScript et contrôle de l'intégralité des réponses.
- Déduplication par serveur et CVE, tout en conservant les logiciels concernés, la gravité et les scores CVSS disponibles.
- Stockage du dernier inventaire complet dans PostgreSQL, séparément de l'historique des événements. Une collecte incomplète ne remplace pas le dernier relevé valide.

### Tableau de bord d'aide à la remédiation

- Synthèse par serveur et niveau de gravité, avec séparation des CVE avec ou sans version corrective indiquée.
- Détail accessible en cliquant sur un serveur : CVE, logiciels et versions concernés, score, action recommandée et accès à la fiche officielle.
- Indicateur de fraîcheur de collecte pour distinguer une absence de données d'une collecte interrompue.

### Résultats vérifiés

- Huit vulnérabilités de gravité moyenne corrigées sur le périmètre de test. Vérification du bon fonctionnement des services après installation des correctifs.
- Disparition des CVE corrigées du relevé actualisé, sans effacement de l'historique.
- Plusieurs centaines de détections répétées regroupées dans la collecte des CVE sans version corrective indiquée.
- Exécution automatique de bout en bout validée, ainsi que l'actualisation des données dans Grafana et la navigation vers le détail par serveur.

Ce suivi permet de prioriser les mises à jour et de poursuivre la veille lorsqu'un correctif n'est pas encore indiqué. Un compteur de correctifs à zéro ne signifie pas que l'infrastructure est dépourvue de vulnérabilités. Les données de sécurité du parc, les versions vulnérables et les configurations réelles ne sont pas publiées.
