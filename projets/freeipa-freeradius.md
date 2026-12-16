# Annuaire FreeIPA et intégration FreeRADIUS

**Contexte :** laboratoire de formation ou projet de pratique, documenté dans un compte rendu.

## Objectif

Centraliser les identités Linux et préparer une authentification par certificat.

## Mise en œuvre

J’ai monté FreeIPA sous AlmaLinux, intégré un client Debian avec SSSD et relié FreeRADIUS à l’annuaire via LDAPS.

## Bilan

Intégration réussie : la connexion du client Linux à l’annuaire FreeIPA et les tests Kerberos par certificat ont été validés. La configuration EAP-TLS de FreeRADIUS a passé le contrôle de syntaxe.
