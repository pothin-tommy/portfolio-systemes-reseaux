# VPN site à site IPsec avec Cisco

**Contexte :** travail pratique réalisé en formation TSSR, en environnement de laboratoire.

## Objectif

Relier deux réseaux de laboratoire par un tunnel chiffré, sur un réseau de transit qui simule Internet.

## Mise en œuvre

J’ai configuré le routage, l’exclusion du trafic intersites de la traduction d’adresses et le tunnel IPsec. J’ai corrigé un blocage en déplaçant la configuration vers les interfaces routées plutôt que vers des ports de commutation.

## Bilan

TP réussi : le tunnel IPsec a transporté le trafic entre les deux sites. Le ping a réussi sans perte pendant le test et les compteurs IPsec ont confirmé le chiffrement et le déchiffrement.
