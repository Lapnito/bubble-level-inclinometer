# Limites de Bubble Level & Inclinometer

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié auprès des stores le 2026-11-27.

## Quelle est la précision de Bubble Level & Inclinometer ?

Les fiches des stores n'indiquent aucun chiffre de précision pour Bubble Level & Inclinometer. Le README du dépôt indique que les téléphones récents (2020 et après) peuvent atteindre environ 0.1 à 0.3 degré après un étalonnage correct, ce qui est comparable à de nombreux niveaux à bulle grand public. Considérez cela comme une estimation du développeur, pas comme une tolérance certifiée.

## Est-elle assez précise pour la construction professionnelle ?

Pas lorsque des tolérances très serrées s'appliquent. Le README indique que pour la construction professionnelle qui exige une précision d'environ 0.02 degré, un niveau laser dédié reste recommandé.

## Quand une mesure n'est-elle pas fiable ?

- Avant l'étalonnage. Les deux fiches présentent l'assistant d'étalonnage à 180 degrés comme la base pour se fier à une mesure.
- Après avoir mis ou retiré une coque sans changer de profil. La fiche Google Play indique que les profils enregistrés existent pour qu'une coque ne fasse pas perdre de précision.
- Lorsque la barre de confiance est basse. La barre est calculée à partir des fluctuations du capteur.
- Lorsque le téléphone lui-même change. Le README lie la précision à l'accéléromètre et au gyroscope de l'appareil.

## Quelle est la plus petite tolérance que je peux régler ?

La plus petite plage de tolérance de Bubble Level & Inclinometer est 0.1 degré. Les plages indiquées sur Google Play sont 0.1, 0.2, 0.5 et 1.0 degré. Le README mentionne une plage allant jusqu'à 5 degrés ; la fiche du store non, donc ces pages suivent le store.

## Combien de mesures l'historique conserve-t-il ?

Bubble Level & Inclinometer conserve 500 entrées de mesure. Exportez l'historique en CSV si vous avez besoin d'un relevé plus long.

## La mesure de pente par caméra vaut-elle un relevé topographique ?

Non. La fiche Google Play décrit le mode Camera comme une mesure de "the slope you can see" (la pente que vous voyez) sur un toit, une rampe ou un coteau. Les sources ne donnent aucun chiffre de précision pour cette mesure.

## Une pente prédéfinie veut-elle dire que ma rampe ou mon escalier est aux normes ?

Non. Les préréglages, comme la rampe ADA 1:12 et l'escalier à 35 degrés, donnent une cible et une indication de l'écart ("how far off"). Les sources n'affirment pas que l'app certifie la conformité à une quelconque norme.

## Que ne précisent pas les sources ?

- Les versions minimales d'iOS et d'Android ne sont pas indiquées dans la fiche du store.
- La taille du téléchargement n'est pas indiquée dans la fiche du store.
- Le nombre de langues de l'interface n'est pas indiqué dans la fiche du store.

## Quand un autre outil est-il un meilleur choix ?

Un niveau à bulle classique ou un niveau laser dédié est un meilleur choix lorsque le travail exige une tolérance plus serrée que celle d'un capteur de téléphone, comme le note le README.

Voir [fonctionnalités](features.md) et [confidentialité](privacy.md).
