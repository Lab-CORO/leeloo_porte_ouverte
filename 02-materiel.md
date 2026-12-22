# 2. Matériel et branchements

## Liste du matériel

| Matériel | Rôle | Branché où |
|---|---|---|
| **Bras Doosan M1013** et son **contrôleur** | Le robot qui bouge | Câble réseau vers le routeur |
| **Teach pendant** Doosan | Tablette de commande du bras, arrêt d'urgence | Câble au contrôleur |
| **Pince Robotiq 2F-85** | Saisit les objets | Sur le bras, reliée au **Jetson en USB** |
| **Jetson** | Cerveau du robot (conteneur Docker) | **Câble réseau** vers le routeur |
| **Caméra Kinect** | Voit la scène (fixe) | USB vers le Jetson **et prise secteur** (l'alimentation par USB ne suffit pas) |
| **Caméra RealSense D405** | Voit la pince (sur le poignet) | USB vers le Jetson |
| **Routeur du robot** (Asus) | Réseau local, attribue les adresses (DHCP) | Alimenté, câbles aux machines |
| **PC VR** (Windows) | Exécute l'application Unity et SteamVR | **Câble réseau** vers le routeur |
| **Casque HTC Vive** + 2 manettes + stations de base | Casque du visiteur | Au PC VR, par le boîtier du casque (voir le [chapitre 5](05-installer-pc-vr.md)) |
| **Tablette ou PC de l'opérateur** | Affiche la page web de supervision | Wi-Fi du routeur ou câble |
| **Canard en plastique mou** | Objet à saisir | Sur l'étagère |
| **Étagère en bois** et **boîte** | Décor de la démonstration : le canard part de l'étagère et finit dans la boîte | À portée du bras |

> La **base mobile Ridgeback** existe sur le robot mais **n'est pas utilisée** : ne pas la démarrer pendant une démonstration, ce mode n'a pas été testé. Il faut en revanche **recharger sa batterie de temps en temps**, sinon elle s'abîme.

> **Ne pas chercher à mettre à jour le Doosan** : le contrôleur est trop ancien pour les nouvelles versions.

> **À COMPLÉTER** : références des câbles, fixation précise des caméras.
> **Capture à ajouter** : schéma de câblage (routeur au centre, avec les 3 machines branchées en ethernet).

## Règles de branchement

1. Le **Jetson** et le **PC VR** doivent être branchés **en ethernet** (câble) au routeur du robot. Le Wi-Fi n'est pas fiable pour la VR : les pertes de paquets ajoutent de la latence avec les cameras et le control du robot.
2. Le **contrôleur Doosan** est lui aussi branché en ethernet au même routeur.
3. La **tablette de l'opérateur** peut être en Wi-Fi, mais sur le **réseau du routeur du robot**.
4. Les caméras sont branchées en **USB 3** au Jetson, **avant** de démarrer le Jetson.
5. Utiliser le casque **filaire**. Un casque sans fil ne convient pas, à cause du flux vidéo des caméras.
6. Ne **jamais débrancher** une caméra pendant que le robot tourne. Si c'est arrivé : voir le [dépannage](11-depannage.md).
