# Annuaire FreeIPA et intégration FreeRADIUS

**Contexte :** laboratoire de formation ou projet de pratique, documenté dans un compte rendu.

## Objectif

Centraliser les identités Linux et préparer une authentification par certificat.

## Mise en œuvre

J’ai monté FreeIPA sous AlmaLinux, intégré un client Debian avec SSSD et relié FreeRADIUS à l’annuaire via LDAPS.

## Vérification documentée

La résolution DNS, l’authentification du client et les tests Kerberos par certificat ont été documentés. La configuration EAP-TLS a été contrôlée, sans revendication de connexion Wi-Fi de bout en bout pour ce TP.
