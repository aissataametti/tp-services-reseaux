# TP : Serveur DHCP Kea avec une base de données MariaDB

Cours : Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
Enseignant : Dr GUEYE

## Objectif

Installer le serveur DHCP Kea sur Debian et configurer un sous-réseau avec un pool d'adresses et une réservation par adresse MAC. Observer le cycle DORA entre un client et le serveur. Stocker les baux (les adresses distribuées) dans une base MariaDB, puis les interroger avec l'API REST de Kea.

## Environnement

Le serveur est ma machine virtuelle Debian 12 sous VirtualBox (machineAmetti). L'utilisateur est aissata. La version de Kea installée est la 2.2.0 et la base est MariaDB 10.11.

Le client est une deuxième machine virtuelle, obtenue en clonant la première (nom client-dhcp). Le serveur et le client sont reliés par un réseau interne VirtualBox nommé intnet. Le serveur garde sa carte 1 en accès par pont, pour que je puisse me connecter en SSH depuis mon PC Windows et installer des paquets. Sa carte 2 (enp0s8) est sur intnet.

## Ce que j'ai changé par rapport au sujet

- J'ai supprimé le bloc hooks-libraries qui charge libdhcp_mysql.so. Cette bibliothèque n'existe pas dans la version 2.2.0 de Kea, où le support de MySQL est déjà intégré. J'ai remis un bloc hooks-libraries plus tard, mais pour libdhcp_lease_cmds.so, qui sert à l'API.
- J'ai ajouté la commande SET GLOBAL log_bin_trust_function_creators = 1 avant de créer la base.
- Kea écoute sur enp0s8 (le réseau interne) et non sur enp0s3. Ma carte enp0s3 est sur le réseau de ma maison, où il y a déjà le serveur DHCP de ma box.
- J'ai demandé à systemd de démarrer Kea après MariaDB, car Kea s'arrêtait au démarrage de la VM.
- L'agent de contrôle de cette version n'a pas de mot de passe, donc la requête curl n'a pas besoin d'authentification.
- J'ai tapé les commandes depuis mon PC Windows en SSH, parce que le copier-coller ne marche pas dans la fenêtre de la VM.

## 1. Installation des paquets

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server kea-admin mariadb-server
```

kea-dhcp4-server est le serveur DHCP pour IPv4. kea-admin sert à créer les tables dans la base. mariadb-server est la base de données.

![Installation des paquets](images/01-installation-paquets.png)

## 2. Création de la base et de l'utilisateur

Je me connecte à MariaDB avec sudo mysql, puis je tape ces commandes.

```sql
SET GLOBAL log_bin_trust_function_creators = 1;
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'MOT_DE_PASSE';
GRANT ALL ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Chaque commande répond Query OK. La base kea et l'utilisateur kea existent.

![Création de la base kea](images/02-creation-base-kea.png)

## 3. Création des tables de Kea

```bash
sudo kea-admin db-init mysql -u kea -p MOT_DE_PASSE -n kea
sudo kea-admin db-version mysql -u kea -p MOT_DE_PASSE -n kea
```

La première commande crée les tables. La deuxième affiche la version du schéma, qui est 14.0.

![Initialisation de la base](images/03-kea-admin-db-init.png)

## 4. Configuration de MariaDB

Dans le fichier /etc/mysql/mariadb.conf.d/50-server.cnf, je mets la ligne bind-address à 0.0.0.0. MariaDB écoute alors sur toutes les interfaces, et plus seulement sur 127.0.0.1.

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

![Modification de bind-address](images/04-bind-address.png)

Je redémarre MariaDB, puis je vérifie qu'il écoute sur le port 3306.

```bash
sudo systemctl restart mariadb
sudo ss -ltn | grep 3306
```

La ligne affiche LISTEN sur 0.0.0.0:3306.

![MariaDB écoute sur le port 3306](images/05-port-3306.png)

## 5. Première configuration de Kea

Je sauvegarde le fichier d'origine, puis j'écris le nouveau fichier /etc/kea/kea-dhcp4.conf. Pour cela, je me connecte à la VM en SSH depuis Windows.

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old
ssh aissata@192.168.1.14
```

![Connexion SSH à la VM](images/07b-connexion-ssh.png)

Le fichier définit l'interface, la base MariaDB pour les baux, les durées de bail, et le réseau 192.168.10.0/24. Le pool va de 192.168.10.100 à 192.168.10.200. Il distribue aussi une passerelle (192.168.10.1), des serveurs DNS (1.1.1.1 et 8.8.8.8) et le domaine glsi.local. À ce stade, c'est la configuration du sujet, avec le bloc hooks-libraries.

![Premier fichier de configuration](images/06-configuration-kea.png)

Le fichier contient le mot de passe de la base. Je le réserve à root et au groupe _kea.

```bash
sudo chown root:_kea /etc/kea/kea-dhcp4.conf
sudo chmod 640 /etc/kea/kea-dhcp4.conf
ls -l /etc/kea/kea-dhcp4.conf
```

Les droits sont -rw-r----- avec le propriétaire root et le groupe _kea.

![Droits du fichier de configuration](images/07-droits-fichier.png)

## 6. Vérification de la configuration

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Au premier essai, le test échoue. Kea ne trouve pas la bibliothèque /usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so.

![Erreur sur la bibliothèque MySQL](images/08-erreur-bibliotheque-mysql.png)

Dans le même message, Kea indique que les types de base disponibles sont mysql et postgresql. Dans la version 2.2.0, le support de MySQL est donc déjà intégré, et la bibliothèque du sujet n'est pas nécessaire. Je supprime le bloc hooks-libraries du fichier.

```bash
sudo sed -i '/"hooks-libraries"/,/^    \],$/d' /etc/kea/kea-dhcp4.conf
sudo head -20 /etc/kea/kea-dhcp4.conf
```

Le fichier passe maintenant de interfaces-config directement à lease-database.

![Fichier corrigé](images/09-configuration-corrigee.png)

Je relance le test. Il se termine sans erreur. Kea écoute sur enp0s3 et ajoute le sous-réseau 192.168.10.0/24.

![Test de configuration réussi](images/10-test-configuration.png)

## 7. Démarrage de Kea

```bash
sudo systemctl enable kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
systemctl is-active kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server -n 20 --no-pager
```

Le service répond active. Le journal affiche DHCP4_STARTED. Il affiche aussi la ligne qui dit que Kea ouvre la base MySQL (host=127.0.0.1, name=kea, user=kea). Kea utilise donc bien MariaDB pour ses baux.

![Journal du service Kea](images/11-journal-kea.png)

Je regarde la table des baux.

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

La table existe, mais elle est vide : aucun client n'est encore connecté au réseau 192.168.10.0/24.

![Table lease4 vide](images/12-table-lease4-vide.png)

## 8. Un réseau interne pour le TP

Mon serveur est sur le réseau de ma maison, en 192.168.1.0/24, alors que Kea sert le réseau 192.168.10.0/24. Il lui faut un vrai réseau pour le client. J'ajoute donc une deuxième carte réseau à la VM serveur, en réseau interne, avec le nom intnet. Je garde la carte 1 en accès par pont, pour garder mon SSH et mon accès à Internet.

![Carte 2 de la VM serveur en réseau interne](images/13-carte-2-reseau-interne.png)

Après redémarrage, la VM a deux cartes : enp0s3 avec l'adresse 192.168.1.14, et la nouvelle carte enp0s8, sans adresse.

![Interfaces du serveur](images/14-interfaces-serveur.png)

Le serveur doit avoir une adresse dans le réseau qu'il sert. Je donne 192.168.10.1/24 à enp0s8 avec NetworkManager, pour que l'adresse reste après un redémarrage.

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name intnet ipv4.method manual ipv4.addresses 192.168.10.1/24
sudo nmcli connection up intnet
ip -4 a show enp0s8
```

![Adresse du serveur sur enp0s8](images/15-adresse-enp0s8.png)

Je fais ensuite écouter Kea sur enp0s8 au lieu de enp0s3, puis je teste et je redémarre le service.

```bash
sudo sed -i 's/"enp0s3"/"enp0s8"/' /etc/kea/kea-dhcp4.conf
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

Le test indique que Kea écoute sur enp0s8, et le service est actif.

![Kea écoute sur enp0s8](images/16-kea-sur-enp0s8.png)

## 9. Erreur au redémarrage de la VM

Après un redémarrage de la VM, Kea est en état failed. Le journal donne la raison : Kea n'arrive pas à se connecter à la base sur 127.0.0.1 (erreur 115). Il a démarré avant MariaDB, qui n'était pas encore prête.

```bash
sudo journalctl -u kea-dhcp4-server -n 25 --no-pager
```

![Erreur de Kea après le redémarrage](images/17-erreur-apres-redemarrage.png)

Pour corriger, je crée un fichier de réglage systemd qui demande de démarrer Kea après MariaDB.

```bash
sudo mkdir -p /etc/systemd/system/kea-dhcp4-server.service.d
sudo tee /etc/systemd/system/kea-dhcp4-server.service.d/override.conf > /dev/null << 'EOF'
[Unit]
After=mariadb.service
Wants=mariadb.service
EOF
sudo systemctl daemon-reload
sudo systemctl restart kea-dhcp4-server
systemctl is-active kea-dhcp4-server
```

Kea est de nouveau actif.

![Kea actif après la correction](images/18-kea-actif-apres-correction.png)

## 10. Création de la machine cliente

Je clone ma VM pour obtenir un client. Je choisis un clone intégral, avec de nouvelles adresses MAC pour toutes les cartes, pour que le client ait sa propre MAC.

![Clonage de la VM](images/19-clonage-client.png)

Dans les réglages du clone, la carte 1 est en réseau interne intnet, et la carte 2 est désactivée. L'adresse MAC de la carte 1 est 08:00:27:60:05:95. C'est elle que je vais réserver.

![Carte réseau du client et adresse MAC](images/20-carte-client-mac.png)

## 11. Réservation par adresse MAC

J'ajoute dans le sous-réseau une réservation qui associe la MAC du client à l'adresse 192.168.10.50. Cette adresse est en dehors du pool (de .100 à .200), donc Kea ne la donnera à personne d'autre.

```json
"reservations": [
  {
    "hw-address": "08:00:27:60:05:95",
    "ip-address": "192.168.10.50"
  }
]
```

Je teste la configuration et je redémarre Kea.

![Test de la configuration avec la réservation](images/21-test-reservation.png)

![Réservation dans le fichier de configuration](images/22-reservation-dans-fichier.png)

## 12. Cycle DORA

Sur le serveur, je lance une capture du trafic DHCP avec tcpdump. tcpdump fait en ligne de commande le même travail que Wireshark.

```bash
sudo apt install -y tcpdump
sudo tcpdump -i enp0s8 -n port 67 or port 68
```

![Capture en attente](images/23-tcpdump-attente.png)

Je démarre ensuite la VM cliente. Elle demande une adresse automatiquement et la capture affiche les échanges.

![Capture du cycle DORA](images/24-tcpdump-dora.png)

On y voit les messages du cycle. Le client, qui n'a pas encore d'adresse (0.0.0.0), envoie une demande en broadcast : c'est le Discover. Le serveur 192.168.10.1 répond : c'est l'Offer. Le client accepte avec une nouvelle demande : c'est le Request. Le serveur répond vers 192.168.10.50 : c'est l'ACK. Dans tcpdump, les messages s'affichent sous les noms Request et Reply, parce qu'il affiche le type BOOTP et pas le type DHCP. Les deux dernières lignes sont une nouvelle demande du client au démarrage, confirmée par le serveur. Les demandes viennent bien de la MAC 08:00:27:60:05:95.

Sur le client, l'interface enp0s3 a reçu l'adresse 192.168.10.50/24, c'est l'adresse réservée.

![Adresse reçue par le client](images/25-ip-client.png)

## 13. Même adresse à chaque demande

Pour vérifier que la réservation est systématique, je déconnecte puis reconnecte la carte du client deux fois de suite.

```bash
sudo nmcli device disconnect enp0s3
sleep 3
sudo nmcli device connect enp0s3
sleep 5
ip -4 a show enp0s3
```

Le client reçoit 192.168.10.50 à chaque fois.

![Deux renouvellements successifs](images/26-renouvellements-client.png)

## 14. Les baux dans MariaDB

Sur le serveur, je relance la requête sur la table lease4.

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

Le bail de 192.168.10.50 est maintenant dans la table, avec la MAC 080027600595. Kea écrit donc bien dans MariaDB. Le nom d'hôte est machineametti, parce que le client est un clone de mon serveur et a gardé son nom.

![Bail enregistré dans lease4](images/27-bail-dans-lease4.png)

## 15. API REST

Pour interroger les baux avec une requête HTTP, j'ai besoin de l'agent de contrôle de Kea et de la bibliothèque des commandes sur les baux.

```bash
sudo apt install -y kea-ctrl-agent
ls /usr/lib/x86_64-linux-gnu/kea/hooks/
```

La bibliothèque libdhcp_lease_cmds.so est bien présente.

![Installation de l'agent et bibliothèques disponibles](images/28-installation-agent.png)

J'ajoute à la configuration de Kea un socket de contrôle et le chargement de la bibliothèque.

```json
"control-socket": {
  "socket-type": "unix",
  "socket-name": "/run/kea/kea4-ctrl-socket"
},

"hooks-libraries": [
  {
    "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so"
  }
],
```

Je teste la configuration et je redémarre Kea. Le message HOOKS_LIBRARY_CLOSED apparaît parce que le test charge la bibliothèque puis la ferme.

![Test avec lease_cmds](images/29-test-lease-cmds.png)

Je redémarre l'agent de contrôle et je vérifie qu'il écoute sur le port 8000.

```bash
sudo systemctl restart kea-ctrl-agent
systemctl is-active kea-ctrl-agent
sudo ss -ltn | grep 8000
```

![Agent actif sur le port 8000](images/30-agent-port-8000.png)

Enfin, j'envoie la commande lease4-get-all.

```bash
curl -s -X POST http://127.0.0.1:8000/ -H "Content-Type: application/json" -d '{"command":"lease4-get-all","service":["dhcp4"]}' | python3 -m json.tool
```

La réponse a le résultat 0 et indique 1 IPv4 lease(s) found. Le bail est celui du client : adresse 192.168.10.50, MAC 08:00:27:60:05:95, durée de 3600 secondes, état 0 (actif).

![Réponse de l'API lease4-get-all](images/31-api-lease4-get-all.png)

## Difficultés rencontrées

Le copier-coller ne marche pas dans la fenêtre de ma VM. J'ai donc tapé les commandes depuis mon PC Windows, en SSH.

La bibliothèque libdhcp_mysql.so du sujet n'existe pas dans la version 2.2.0 de Kea sur Debian 12. J'ai retiré le bloc hooks-libraries, car Kea sait déjà utiliser MySQL.

L'adresse du serveur dans le sous-réseau est indispensable : sans elle, Kea n'a aucune interface à servir. J'ai ajouté une deuxième carte réseau en réseau interne et je lui ai donné 192.168.10.1.

Kea s'est arrêté au démarrage de la VM, car il démarrait avant MariaDB. Un fichier de réglage systemd corrige l'ordre de démarrage.

## Conclusion

Kea distribue des adresses sur le réseau 192.168.10.0/24. Mon client reçoit toujours l'adresse réservée 192.168.10.50. J'ai observé le cycle DORA avec tcpdump, les baux sont stockés dans la base MariaDB, et je peux les lire avec l'API REST. La seule adaptation importante à la version de Debian a été de retirer la bibliothèque libdhcp_mysql.so.
