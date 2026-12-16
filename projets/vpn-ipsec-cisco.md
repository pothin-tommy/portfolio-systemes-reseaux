# VPN site à site IPsec avec Cisco

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Relier deux réseaux de laboratoire par un tunnel chiffré, sur un réseau de transit qui simule Internet.

## Mise en œuvre

J’ai configuré le routage, l’exclusion du trafic intersites de la traduction d’adresses et le tunnel IPsec. J’ai corrigé un blocage en déplaçant la configuration vers les interfaces routées plutôt que vers des ports de commutation.

## Vérification documentée

Le ping entre les deux sites a réussi sans perte pendant ce test. Les compteurs IPsec confirmaient l’encapsulation et le déchiffrement.

## Limites

La VM Debian avec ntopng a été préparée ; la duplication du trafic vers la sonde n’était pas encore en place. Les paramètres cryptographiques anciens du TP ne sont pas repris comme modèle de production.
