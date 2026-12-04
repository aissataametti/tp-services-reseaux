# TP : Configuration et utilisation de VNC et noVNC

Cours : Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
Enseignant : Dr GUEYE

## Objectif

Prendre le contrôle d'une machine Linux à distance avec VNC. Puis ouvrir le même bureau dans un navigateur web avec noVNC.

## Environnement

Le serveur est ma machine virtuelle Debian 12 sous VirtualBox (machineAmetti), avec 2 Go de RAM. L'utilisateur est aissata et l'adresse IP est 192.168.1.14. Elle peut changer, car la box l'attribue automatiquement. Le client est mon PC Windows 11 Pro. J'utilise TigerVNC comme serveur, XFCE comme bureau, et TigerVNC Viewer puis un navigateur comme clients.

## Ce que j'ai changé par rapport au sujet

- J'utilise l'écran :2 et le port 5902, au lieu de :1 et 5901. L'écran :1 est déjà pris par la session GNOME de la VM.
- J'installe xfce4 sans xfce4-goodies, qui est lourd et inutile ici.
- J'ai modifié le fichier xstartup. La session VNC héritait de Wayland et XFCE plantait.
- J'utilise TigerVNC Viewer au lieu de RealVNC Viewer, qui demande de créer un compte.
- J'installe websockify avec apt au lieu de pip3. Sur Debian 12, pip3 refuse d'installer en dehors d'un environnement virtuel.
- J'ai augmenté la RAM de la VM de 1 Go à 2 Go, car il ne restait que 229 Mo de mémoire disponible.

# Partie A : TP VNC

## 1. Installation et configuration du serveur VNC

### Installation

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server -y
sudo apt install xfce4 -y
```

XFCE et TigerVNC sont installés.

![Installation de XFCE](images/01-installation-xfce.png)

### Premier lancement du serveur

```bash
vncserver :1
```

Le serveur refuse l'écran :1, parce qu'un serveur X tourne déjà dessus. C'est la session GNOME de la VM.

![Erreur sur l'écran 1](images/02-erreur-ecran-1.png)

J'utilise donc l'écran :2. Le port est 5900 plus 2, donc 5902.

```bash
vncserver :2
```

Au premier lancement, VNC demande un mot de passe. J'en choisis un de 8 caractères, et je réponds n à la question sur le mot de passe en lecture seule. Le serveur démarre sur le port 5902, mais il s'arrête tout de suite. Le message dit que startxfce4 s'est fermé en moins de 3 secondes.

![Le serveur s'arrête trop tôt](images/03-ecran-2-arret-trop-tot.png)

### Configuration du fichier xstartup

J'arrête le serveur, puis je regarde son journal.

```bash
vncserver -kill :2
```

Le journal donne la cause : invalid cast from GdkWaylandDisplay to GdkX11Display. La session VNC hérite de Wayland, la session graphique de GNOME. Or XFCE a besoin de X11. Les composants xfdesktop et xfce4-panel plantent, et l'écran VNC reste noir.

![Journal avec l'erreur Wayland](images/04-journal-wayland.png)

J'écris donc un xstartup qui force X11.

```bash
touch ~/.Xresources
nano ~/.vnc/xstartup
```

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export XDG_CURRENT_DESKTOP=XFCE
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

Les lignes unset et export forcent X11. Le mot exec garde le script en vie. Avec le "&" du sujet, le script se terminait et le serveur s'arrêtait.

![Fichier xstartup](images/05-xstartup-final.png)

Je rends le fichier exécutable.

```bash
chmod +x ~/.vnc/xstartup
```

### Relance du serveur

```bash
vncserver :2
pgrep -a -f "xfwm4|xfdesktop|xfce4-panel"
```

Les trois composants du bureau tournent : xfwm4, xfce4-panel et xfdesktop.

![Composants XFCE](images/06-composants-xfce.png)

Je vérifie le port. Par défaut, Debian n'accepte que les connexions venant de la VM elle-même, sur 127.0.0.1.

```bash
sudo netstat -anp | grep 5902
```

![Port 5902 en local](images/07-port-5902-localhost.png)

Pour un premier test depuis Windows, j'ouvre le serveur au réseau avec l'option -localhost no. Le port écoute alors sur 0.0.0.0. J'affiche aussi l'adresse IP de la VM : 192.168.1.14.

```bash
vncserver -kill :2
vncserver -localhost no :2
sudo netstat -anp | grep 5902
ip a
```

![Port 5902 ouvert au réseau et IP de la VM](images/08-port-5902-ouvert-ip.png)

## 2. Connexion depuis le client Windows

RealVNC Viewer demande de créer un compte avant de s'ouvrir. Je n'en crée pas et j'utilise TigerVNC Viewer, comme le permet le sujet.

![RealVNC demande un compte](images/09-realvnc-compte.png)

Dans TigerVNC Viewer, j'écris l'adresse du serveur suivie du numéro d'écran.

```text
192.168.1.14:2
```

![Adresse saisie dans TigerVNC](images/10-tigervnc-adresse.png)

Après le mot de passe VNC, le bureau XFCE de la VM s'affiche sur mon PC Windows.

![Bureau XFCE dans TigerVNC](images/11-bureau-xfce-tigervnc.png)

Pour tester, j'ouvre un terminal dans le bureau distant et je tape ip a et whoami. L'adresse est celle de la VM (192.168.1.14) et l'utilisateur est aissata. Je commande donc bien la VM depuis Windows.

![Terminal dans la session distante](images/12-terminal-distant.png)

## 3. Sécurisation avec un tunnel SSH

La connexion directe n'est pas chiffrée. Le mot de passe VNC protège l'accès, mais le trafic reste lisible sur le réseau. Je remets donc le serveur en mode sécurisé, qui n'écoute que sur 127.0.0.1:5902.

```bash
vncserver -kill :2
vncserver :2
sudo netstat -anp | grep 5902
```

![Serveur en mode sécurisé](images/13-serveur-mode-securise.png)

Sur Windows, j'ouvre le tunnel. Le sujet utilise le port 5901, moi j'utilise 5902.

```bash
ssh -L 5902:localhost:5902 aissata@192.168.1.14
```

Aucun mot de passe n'est demandé grâce à ma clé SSH, créée dans le TP SSH. Je laisse cette fenêtre ouverte.

![Tunnel SSH](images/14-tunnel-ssh-5902.png)

Dans TigerVNC Viewer, je me connecte à localhost:5902 au lieu de l'adresse de la VM.

![TigerVNC sur localhost](images/15-tigervnc-localhost.png)

Le bureau XFCE s'affiche, cette fois à travers le tunnel.

![Bureau via le tunnel](images/16-bureau-via-tunnel.png)

### Vérification du chiffrement

Sur le serveur, je regarde le journal SSH et les connexions en cours.

```bash
sudo journalctl -u ssh --no-pager -n 10
sudo netstat -tnp | grep sshd
```

Le journal montre Accepted publickey for aissata from 192.168.1.7. Mon PC s'est donc connecté en SSH avec ma clé. Netstat montre la connexion SSH ESTABLISHED, et une ligne qui va vers le port 5902 : c'est le tunnel. Le trafic VNC passe donc bien dans la connexion SSH chiffrée.

![Journal SSH et connexions](images/17-journal-ssh.png)

# Partie B : TP noVNC

## 1. Installation de noVNC et de websockify

```bash
sudo apt install git websockify -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
ls /opt/noVNC
```

La première fois, git clone a échoué à cause d'un espace en trop dans l'adresse. Une fois corrigée, le dépôt est téléchargé, et on voit vnc.html et le dossier utils.

La commande websockify --version n'existe pas dans cette version. Elle affiche l'aide, ce qui prouve que websockify est installé.

![Clone de noVNC](images/18-clone-novnc.png)

## 2. Le serveur VNC

Le serveur VNC et son fichier xstartup sont ceux de la partie A. Il tourne sur l'écran :2, port 5902.

## 3. Lancement de noVNC

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

Le sujet écrit localhost:5901, moi j'utilise 5902. noVNC écoute sur le port 6080 et envoie le trafic vers le serveur VNC. L'avertissement could not find self.pem veut dire que noVNC tourne sans certificat, donc sans HTTPS.

![noVNC démarré](images/19-novnc-proxy.png)

Dans le navigateur de Windows, j'ouvre l'adresse suivante.

```text
http://192.168.1.14:6080/vnc.html
```

![Page noVNC](images/20-novnc-page.png)

Je clique sur Connecter et je tape le mot de passe VNC. Le bureau XFCE s'affiche dans le navigateur, sans logiciel client.

![Bureau dans le navigateur](images/21-novnc-bureau.png)

## 4. Sécurisation avec un tunnel SSH

Sans HTTPS, noVNC n'est pas chiffré. J'ouvre donc un tunnel SSH sur le port 6080.

```bash
ssh -L 6080:localhost:6080 aissata@192.168.1.14
```

![Tunnel SSH sur le port 6080](images/22-tunnel-ssh-6080.png)

J'ouvre ensuite http://localhost:6080/vnc.html. Le bureau XFCE s'affiche à travers le tunnel.

![noVNC via le tunnel](images/23-novnc-via-tunnel.png)

## 5. Tests et vérification

### Connexion VNC

Le bureau s'affiche et fonctionne dans le navigateur, comme on le voit plus haut.

### Stabilité du service

Pour que VNC et noVNC redémarrent tout seuls, je crée deux services systemd. Sans eux, ils ne repartent pas après un redémarrage de la machine.

Fichier /etc/systemd/system/vncserver@.service :

```ini
[Unit]
Description=Serveur TigerVNC sur l'ecran %i
After=network.target

[Service]
Type=forking
User=aissata
WorkingDirectory=/home/aissata
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

Fichier /etc/systemd/system/novnc.service :

```ini
[Unit]
Description=noVNC (accès VNC par navigateur)
After=vncserver@2.service

[Service]
User=aissata
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

J'active les deux services.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2 novnc
sudo systemctl status vncserver@2 novnc --no-pager
```

Les deux services sont enabled et active (running). La ligne ExecStartPre avec FAILURE est normale : la commande kill échoue quand aucun serveur ne tourne, et le tiret dans le fichier dit à systemd de l'ignorer.

![Services systemd](images/24-services-systemd.png)

Je redémarre la VM avec sudo reboot, puis je me reconnecte et je vérifie.

```bash
uptime
sudo systemctl is-active vncserver@2 novnc
sudo netstat -anp | grep -E "5902|6080"
```

Uptime indique 2 minutes, donc la VM vient de redémarrer. Les deux services répondent active : ils sont repartis seuls. Le port 5902 (VNC) et le port 6080 (noVNC) sont en LISTEN.

![Vérification après redémarrage](images/25-apres-redemarrage.png)

noVNC fonctionne dans le navigateur après le redémarrage, sans rien relancer à la main.

![noVNC après redémarrage](images/26-novnc-apres-redemarrage.png)

### Questions de réflexion

Quelle est l'utilité de websockify dans l'architecture de noVNC ?

Un serveur VNC parle le protocole RFB sur une connexion TCP classique. Un navigateur ne sait parler que HTTP et WebSocket, il ne peut pas ouvrir une connexion TCP simple. Websockify fait le pont entre les deux. Il reçoit les WebSocket du navigateur et les envoie en TCP au serveur VNC, et il fait l'inverse pour la réponse.

Quelles sont les différences entre noVNC et les autres clients VNC standards ?

noVNC est écrit en JavaScript et tourne directement dans le navigateur. Les clients standards, comme TigerVNC Viewer ou RealVNC, sont des applications qu'il faut installer. Ils se connectent directement au serveur VNC, alors que noVNC a besoin de websockify en plus. En contrepartie, noVNC marche sur n'importe quel système qui a un navigateur.

Quels sont les avantages et les inconvénients de noVNC par rapport à une application VNC native ?

Avantages : il n'y a rien à installer sur le client, il marche sur Windows, Linux, macOS et même sur un téléphone, et il est simple à partager. Il passe aussi plus facilement les pare-feu, car il utilise un port web.

Inconvénients : il est moins fluide et a moins de fonctions qu'un client natif. Il faut aussi installer et faire tourner websockify sur le serveur. Enfin, sans HTTPS, les données ne sont pas chiffrées, donc il faut un certificat ou un tunnel SSH.

## Conclusion

Le serveur TigerVNC avec XFCE fonctionne sur l'écran :2, port 5902, et mon PC Windows s'y connecte avec TigerVNC Viewer. Le tunnel SSH chiffre le trafic, ce que j'ai vérifié dans les journaux SSH. noVNC ouvre le même bureau dans un navigateur, sans client à installer. Grâce aux services systemd, VNC et noVNC redémarrent tout seuls avec la VM.

## Après le TP

Le mot de passe VNC n'est pas écrit dans ce rapport. Pour arrêter les services :

```bash
sudo systemctl disable --now novnc vncserver@2
```
