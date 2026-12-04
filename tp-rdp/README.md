# TP : Configuration et utilisation de RDP

Cours : Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
Enseignant : Dr GUEYE

## Objectif

Utiliser RDP (Remote Desktop Protocol) pour accéder à un ordinateur à distance. RDP utilise le port TCP 3389 par défaut.

## Environnement

Mon PC physique est le serveur RDP. Il tourne sous Windows 11 Pro, il s'appelle DESKTOP-PMSN3GE et son adresse IP est 192.168.1.9. J'ai aussi une machine virtuelle Debian 12 sous VirtualBox 7.1.4 (IP 192.168.1.10). Pour le client Linux, j'utilise Remmina dans cette VM. Pour le client Windows, j'utilise la Connexion Bureau à distance.

## Partie 1 : activer le Bureau à distance sur Windows

### 1. Vérifier la version de Windows

Le serveur RDP demande Windows Pro, Enterprise ou Education. La version Famille ne peut pas servir de serveur. Mon PC est en Windows 11 Professionnel, donc c'est bon.

![Version de Windows](images/01-version-windows.png)

### 2. Activer le Bureau à distance

Dans Paramètres, Système, Bureau à distance, j'active l'interrupteur. Le nom du PC est DESKTOP-PMSN3GE.

![Bureau à distance activé](images/02-bureau-distance-active.png)

Je relève l'adresse IP avec ipconfig. C'est 192.168.1.9 sur la carte Wi-Fi.

```bash
ipconfig
```

![ipconfig](images/03-ipconfig.png)

### 3. Autoriser les utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter. Mon compte hp est administrateur, il a donc déjà accès.

![Utilisateurs du Bureau à distance](images/04-utilisateurs-rdp.png)

### 4. Vérifier le pare-feu

Dans les applications autorisées, Bureau à distance et Bureau à distance (WebSocket) sont cochés en Privé et en Public.

![Applications autorisées](images/05-pare-feu-applications.png)

Dans le pare-feu avancé, les règles TCP-In et UDP-In du Bureau à distance sont activées.

![Règles TCP-In et UDP-In](images/06-regles-tcp-udp.png)

## Partie 2 : connexion depuis un client Windows

Je n'ai pas pu tester cette partie sur un deuxième PC Windows, car le TP est individuel et je n'avais qu'un seul PC. Je teste quand même le client Windows dans la partie 4, où la connexion Bureau à distance se connecte à ma VM.

## Partie 3 : connexion depuis un client Linux (Remmina)

La VM Debian sert de client. Le serveur est mon PC Windows.

### 1. Installer Remmina

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

### 2. Créer la connexion

Dans Remmina, je crée une connexion avec le protocole RDP, le serveur 192.168.1.9 et l'utilisateur hp.

![Profil Remmina](images/07-remmina-profil.png)

### 3. Créer un compte pour le test

Avec le compte hp, le mot de passe de mon compte Microsoft était refusé en RDP. J'ai donc créé un compte local rdptp et je l'ai autorisé en RDP. Dans la fenêtre de connexion de Remmina, j'utilise ensuite rdptp à la place de hp. Les commandes se lancent dans un terminal ouvert en administrateur.

```bash
net user rdptp MotDePasseDeTest /add
net localgroup "Utilisateurs du Bureau à distance" rdptp /add
```

Le message « Le compte existe déjà » vient du fait que j'ai lancé la commande deux fois. Ce n'est pas une erreur.

![Création du compte rdptp](images/08-compte-rdptp.png)

### 4. Tester la connexion

La connexion marche. Windows affiche « Un autre utilisateur est actuellement connecté ». C'est le même message que dans le sujet.

![Session du compte rdptp](images/09-remmina-session-rdptp.png)

L'écran de mon PC affiche aussi « Attendez la réponse de DESKTOP-PMSN3GE\rdptp ». La session RDP existe donc bien.

![Écran du PC pendant la session](images/10-ecran-pc-session-rdptp.jpeg)

Le serveur et le client sont sur la même machine. Windows 11 Pro n'ouvre qu'une session à la fois. Quand rdptp se connecte, la session hp est déconnectée. La fenêtre Remmina tourne dans la session hp, je ne peux donc plus la voir. C'est pour cela que le bureau distant ne s'affiche pas dans Remmina.

## Partie 4 : RDP sous VirtualBox

VirtualBox peut donner un accès RDP à une machine virtuelle. Ici, la VM est le serveur et mon PC Windows est le client.

### 1. Installer l'Extension Pack

L'onglet Bureau à distance de la VM était grisé.

![Onglet grisé](images/11-affichage-distant-grise.png)

Cette fonction vient de l'Extension Pack, qui doit avoir la même version que VirtualBox. Ma version est la 7.1.4.

![Version de VirtualBox](images/12-version-virtualbox.png)

J'ai installé l'Extension Pack 7.1.4 depuis Fichier, Outils, Gestionnaire d'extensions.

![Extension Pack installé](images/13-extension-pack.png)

### 2. Activer le serveur RDP de la VM

Dans la configuration de la VM, Affichage, Bureau à distance, je coche Activer le serveur. J'ai mis le port 3390 au lieu de 3389, car mon PC utilise déjà le 3389 pour son propre Bureau à distance. L'authentification est sur Aucune, comme Null dans le sujet.

![Réglage du serveur RDP](images/14-vrde-port-3390.png)

### 3. Vérifier que le port écoute

Après le démarrage de la VM, je vérifie le port sur le PC Windows. Le port 3390 est en LISTENING.

```bash
netstat -an | findstr 3390
```

![netstat](images/15-netstat-3390.png)

### 4. Se connecter avec le client Windows

J'ouvre la Connexion Bureau à distance (mstsc). Dans le champ Ordinateur, j'écris l'adresse de la machine physique suivie du port.

```text
192.168.1.9:3390
```

![mstsc](images/16-mstsc-3390.png)

Le bureau de la VM Debian s'affiche dans la fenêtre RDP.

![Bureau Debian](images/17-bureau-debian-rdp.png)

### 5. Tester dans la session distante

J'ouvre un terminal et je tape ip a. L'adresse affichée est celle de la VM (192.168.1.10), pas celle du PC (192.168.1.9). Je commande donc bien la VM à distance.

![Terminal de la VM](images/18-terminal-vm-ip-a.png)

## Conclusion

Le Bureau à distance de Windows 11 Pro est activé et le pare-feu laisse passer le RDP. Le client Linux Remmina arrive à ouvrir une session RDP sur mon PC. Le serveur RDP de VirtualBox me donne accès à la VM Debian depuis Windows, avec le port 3390.

Deux limites : je n'ai pas pu tester la partie 2 sur un second PC, et dans la partie 3 le bureau distant ne s'affiche pas dans Remmina, car le client et le serveur sont sur la même machine.

## Après le TP

Je supprime le compte de test et je désactive le serveur RDP de la VM, dont l'authentification est sur Aucune.

```bash
net user rdptp /delete
```
