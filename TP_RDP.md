# TP : Configuration et Utilisation de Remote Desktop Protocol (RDP)

DGI-ESP 2026-2027, L3 GLSI, Services Réseaux Avancés, Dr GUEYE
Étudiants : Emmanuel Ndione et Cheikh Ahmed Tidiane Chérif Ndoye

## Partie 1 : Activer le Bureau à Distance sur le Serveur Windows

### Vérification de la Version de Windows :

Dans cette première étape, on vérifie notre version de Windows car on a dit que la version HOME ne supporte pas RDP.

![Capture d’écran 1](images/capture_01.png)

Apres vérification il en résulte qu’on a la version Pro.

### Activer le Bureau à distance :

### On va ici activer le Bureau à distance au niveau de nos paramètre système :

![Capture d’écran 2](images/capture_02.png)

On note le nom de l’ordinateur ou son adresse IP pour l’utiliser ultérieurement lors de la connexion.

Nom de l’ordinateur : DESKTOP-0AMPOU8

### Configuration de l’Accès des utilisateurs :

Dans cette partie on va autoriser d’autres utilisateurs à utiliser le bureau à distance. Pour ce faire nous allons utiliser le Remote Desktop Users :

![Capture d’écran 3](images/capture_03.png)

Ici nous avons ajouter le compte invité de notre machine vue je n’ai pas d’autres utilisateurs sur la machine.

### Vérifier les paramètres du Pare-feu :

Au niveau de la sécurité avancée de Pare-feu Windows defender, on va essayer d’activer les regles Bureau à distance (TCP-In) et Bureau à distance (UDP-In) :

![Capture d’écran 4](images/capture_04.png)

## Partie 3 : Connexion au Serveur RDP depuis un Client Linux

### Installer un Client RDP (Remmina ou FreeRDP) :

Pour notre cas on va utiliser Ubuntu avec Debian pour faire la connexion à distance. Mais pour se faire nous devons installés Remmina :

![Capture d’écran 5](images/capture_05.png)

### Lancer Remmina et Configurer la Connexion :

### On va essayer maintenant de lancer Remmina et lancer une nouvelle connexion :

![Capture d’écran 6](images/capture_06.png)

On a sélectionné le protocole RDP et au niveau de serveur nous avons renseigné l’adresse IP de l’hote.

![Capture d’écran 7](images/capture_07.png)

### Vérification et validation du certificat de sécurité :

Lors de notre première tentative de connexion depuis Remmina, une fenêtre de confirmation du certificat de sécurité s'est affichée. Cette fenêtre apparaît lorsque le client RDP établit le premier contact avec le serveur et demande à l'utilisateur de confirmer qu'il accepte le certificat présenté.

Nous avons ainsi identifié et rencontré cette étape de sécurité lors de notre tentative de connexion. Après avoir examiné la demande, nous avons procédé à sa validation afin de poursuivre l'établissement de la connexion distante.


## Partie 4 : Activation du service RDP sous virtualbox pour accès à une machine

On va ici configurer virtualbox pour offrir un accès distant aux machines virtuelles en utilisant le protocole RDP.

![Capture d’écran 8](images/capture_08.png)

Apres validation, on redémarre la machine virtuelle et il nous faudra juste l’adresse IP de notre machine physique pour faire la connexion :

![Capture d’écran 9](images/capture_09.png)

Pour faire le test de bon fonctionnement nous allons utiliser comme client l’outil RDP disponible dans Windows.
