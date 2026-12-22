# 9. Le casque VR

> Chapitre pour l'**opérateur** et le **visiteur** (à lire à voix haute si besoin).

## Ce que voit le visiteur

Le visiteur est dans un **pavillon virtuel** posé sur une colline, avec le robot devant lui.

![Vue extérieure du pavillon virtuel](img/unity-exterieur-pavillon.png)
*Le pavillon vu de l'extérieur (vue de visite de l'application, capturée depuis l'éditeur Unity).*

Au centre, le robot Leeloo (le même que le vrai) bouge comme le vrai robot. Des écrans autour montrent notamment la **« Caméra du poignet »** et le **nuage de points** (« Vision »), et un message rappelle la mission : « saisir le canard et le déposer… ».

![Le robot au centre du pavillon](img/unity-pavillon-robot.png)
*Le robot virtuel au centre, le panneau « Vision / Nuage de points » à droite et la porte « Tutoriel » au fond (capture depuis l'éditeur Unity, pas depuis le casque).*

Au début, un **tutoriel** accompagne le visiteur :

![Salle du tutoriel](img/unity-salle-tutoriel.png)
*La porte « Tutoriel » et le robot (capture depuis l'éditeur Unity).*

1. **Se déplacer** : la plateforme sous ses pieds est son espace de déplacement (aucun obstacle).
2. **Se téléporter** : poser le doigt sur le haut du **pad circulaire** de la manette : un rayon apparaît. Le **pointer vers le sol** et **appuyer sur le pad** pour s'y téléporter. S'approcher du robot.
3. **Piloter le robot** : appuyer sur la **gâchette** : le robot suit tous les mouvements de la main.

## Installer le visiteur

Le sol est marqué : un ruban **vert** délimite la zone du visiteur, un ruban **jaune et noir** marque le côté du robot.

1. Placer le visiteur sur la **case verte** au sol.
2. Lui montrer **comment tenir la manette** : ce n'est pas intuitif.
3. Lui montrer le **pad circulaire** et lui faire sentir que c'est aussi un **bouton**.
4. Lui dire que le tutoriel dans le casque explique tout le reste.

## Règles à dire au visiteur avant de mettre le casque

- **Garder la gâchette appuyée** pour bouger le bras. **Relâcher** pour l'arrêter.
- **Aller doucement.** Le bras suit avec un léger retard et limite sa vitesse : il ne rattrape pas un geste rapide.
- Si le bras s'arrête, **relâcher puis réappuyer** sur la gâchette.
- **Ne pas lutter** contre un arrêt : c'est une protection.
- Le visiteur reste dans la zone de jeu. L'opérateur reste à côté, sa main près du STOP.

## La pince

La pince se commande **depuis la page web**, avec les boutons **« Ouvrir »** et **« Fermer »** du panneau de commande du bras (voir le [chapitre 8](08-page-web.md)). C'est donc l'**opérateur** qui l'actionne : le visiteur place la pince, puis demande de la fermer ou de l'ouvrir.

> **À vérifier sur le robot** : ces boutons sont-ils utilisables quand le mode de commande est « Casque VR », ou faut-il passer par « Depuis ce PC » ?

## Si le visiteur est coincé

1. Lui dire de **tout relâcher**, gâchette comprise.
2. Page web : passer le mode de commande sur **« Depuis ce PC »**.
3. Si le bras est près d'un obstacle, le dégager doucement avec les commandes de la page.
4. Cliquer sur le bouton **home**, en regardant le bras. C'est plus simple que de corriger une position compliquée.
5. Si un message d'erreur bloque le mouvement, passer au contrôleur **Doosan** et recommencer. Il ne vérifie pas les obstacles.
6. Remettre le contrôleur voulu, puis le mode **« Casque VR »**. Le visiteur réappuie sur la gâchette.

## Pourquoi le bras s'arrête ou ne suit plus ?

| Cause | Ce que voit le visiteur | Que faire |
|---|---|---|
| La gâchette est relâchée | Le bras s'arrête | Réappuyer |
| La main est sortie de la zone de travail | Le bras s'arrête au bord d'une boîte virtuelle | Revenir vers le centre |
| La main bouge trop vite | Le bras suit en retard | Aller plus doucement |
| cuRobo bloque (canard dans la pince, obstacle proche) | Le bras ne suit plus | Voir le [chapitre 10](10-curobo-doosan.md) |
| Alarme du bras | Message dans le casque ou sur la tablette | Voir le [chapitre 7](07-securite.md) |
| Limite de l'articulation J4 atteinte (mode Doosan) | « Arrêté : J4 près de 240° » | Relâcher la gâchette et repartir dans l'autre sens |

## Déroulé pour l'opérateur

1. Vérifier que tous les modules sont **Prêts** et le mode de commande sur **« Casque VR »** (voir le [chapitre 6](06-allumer-eteindre.md)).
2. Aider le visiteur à mettre le casque et à prendre les manettes.
3. Sur le clavier du PC VR, **Maj + Entrée** lance le tutoriel (se déplacer, se téléporter). À la fin, la porte s'ouvre **toute seule**. **Maj + T** passe le tutoriel. Guider alors le visiteur à la voix : « retournez-vous, téléportez-vous vers la table ». Le casque le dit aussi, mais les visiteurs reçoivent beaucoup d'informations à la fois.
4. Vérifier sur l'écran du PC VR que le bandeau indique **« ROS : Connecté »**. Le voyant « Envoi » passe à **« Envoi actif »** dès que le visiteur appuie sur la gâchette (voir le [chapitre 5](05-installer-pc-vr.md#étape-5--vérifier-la-connexion)).
5. Le laisser placer la pince sur le canard, puis **fermer la pince** depuis la page web (voir le [chapitre 12](12-annexes.md)).
6. Si cuRobo bloque, à la saisie ou à la dépose : **changer de contrôleur** (voir le [chapitre 10](10-curobo-doosan.md)).
7. Fin : retirer le casque, mode sur « Aucun ».
8. Avant le visiteur suivant : **Maj + R** sur le PC VR (réinitialise la visite), et remettre **cuRobo**.
