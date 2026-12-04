# TP : Mise en place du protocole SSH

Cours : Services Réseaux Avancés, L3 GLSI, DGI-ESP 2026-2027
Enseignant : Dr GUEYE

## Objectif

Comprendre comment SSH permet d'accéder à une machine distante de façon sécurisée.

## Environnement

Le serveur est une machine virtuelle Debian 12 sous VirtualBox. L'utilisateur s'appelle aissata et l'adresse IP est 192.168.1.9. La carte réseau de la VM est en accès par pont. Le client est mon PC Windows.

Le sujet utilise Ubuntu 22.04. Les commandes sont les mêmes sous Debian.

## 1. Installation du serveur SSH

Je commence par installer le serveur SSH et le démarrer.

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

L'installation a d'abord échoué avec une erreur de dépendances. Mon système n'était pas à jour. La commande sudo apt upgrade a réglé le problème.

Je vérifie la version installée.

```bash
apt policy openssh-server
```

![apt policy](images/01-apt-policy.png)

Je vérifie que le service tourne. Il est enabled et active (running).

```bash
sudo systemctl status ssh
```

![Statut du service ssh](images/02-ssh-status.png)

Ensuite je regarde si le port 22 est ouvert. Il fallait d'abord installer net-tools pour avoir la commande netstat.

```bash
sudo apt install net-tools
sudo netstat -anp | grep -w 22
```

Le port 22 est en LISTEN en IPv4 et en IPv6. Le serveur attend donc les connexions.

![Port 22](images/03-port-22.png)

Je relève l'adresse IP du serveur avec ip a. C'est 192.168.1.9.

```bash
ip a
```

![Adresse IP du serveur](images/04-ip-serveur.png)

## 2. Connexion depuis le client Windows

Depuis Windows, je teste d'abord le réseau avec un ping. Les 4 paquets arrivent, sans perte.

```bash
ping 192.168.1.9
```

![Ping](images/05-ping.png)

Puis je me connecte en SSH. Au premier essai, SSH demande de confirmer l'empreinte du serveur. Je réponds yes, puis je tape le mot de passe.

```bash
ssh aissata@192.168.1.9
```

![Connexion SSH](images/06-connexion-ssh.png)

## 3. Configuration des clés SSH

### 3.1 Création de la paire de clés sur le serveur

```bash
ssh-keygen -t rsa
```

Je garde l'emplacement par défaut et je ne mets pas de phrase secrète.

![ssh-keygen sur le serveur](images/07-keygen-serveur.png)

Je vérifie que le dossier .ssh existe, puis je regarde ce qu'il contient.

```bash
ls -a
cd .ssh
ls
```

![ls -a](images/08-ls-a.png)

Le fichier id_rsa est la clé privée, elle ne se partage pas. Le fichier id_rsa.pub est la clé publique.

![Contenu du dossier .ssh](images/09-ls-ssh.png)

### 3.2 Copie de la clé publique et connexion sans mot de passe

La machine Linux de ma binôme n'était pas sur le même réseau que mon serveur. J'ai donc utilisé mon PC Windows comme client. Je copie sa clé publique vers le serveur. Une paire de clés existait déjà sur le PC, je l'ai réutilisée.

```bash
dir C:\Users\hp\.ssh
```

```text
18/11/2026  23:43             2 610 id_rsa
18/11/2026  23:43               573 id_rsa.pub
18/11/2026  21:17             1 677 known_hosts
18/11/2026  21:17               937 known_hosts.old
```

```bash
type C:\Users\hp\.ssh\id_rsa.pub
```

![Clé publique du client](images/11-cle-publique-client.png)

J'envoie la clé publique dans le dossier home du serveur avec scp.

```bash
scp C:\Users\hp\.ssh\id_rsa.pub aissata@192.168.1.9:/home/aissata
```

![scp](images/12-scp.png)

Sur le serveur, je vérifie que le fichier est bien arrivé.

```bash
cd ~
ls
cat id_rsa.pub
```

![ls dans le dossier home](images/13-ls-home.png)

![Contenu de la clé](images/14-cat-cle.png)

Ensuite j'ajoute la clé aux clés autorisées et je règle les permissions.

```bash
mkdir -p ~/.ssh
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/authorized_keys
```

![authorized_keys](images/15-authorized-keys.png)

Je teste la connexion depuis Windows. Aucun mot de passe n'est demandé : l'authentification par clé fonctionne.

```bash
ssh aissata@192.168.1.9
```

![Connexion sans mot de passe](images/16-connexion-sans-mdp.png)

## 4. Tunnel SSH

Un tunnel SSH fait passer un autre protocole, comme HTTP ou MySQL, à l'intérieur de la connexion SSH chiffrée.

### 4.1 Test avec un serveur web

J'installe Apache sur le serveur et je vérifie qu'il répond.

```bash
sudo apt install apache2
sudo systemctl status apache2
sudo apt install curl
curl http://127.0.0.1
```

![Statut d'Apache](images/17-apache-status.png)

![curl sur le serveur](images/18-curl.png)

J'ouvre le tunnel depuis Windows. Le port 1024 de mon PC mène au port 80 du serveur.

```bash
ssh -L 1024:127.0.0.1:80 aissata@192.168.1.9
```

![Tunnel vers Apache](images/19-tunnel-http.png)

Dans le navigateur, j'ouvre http://127.0.0.1:1024. La page par défaut d'Apache du serveur s'affiche, à travers le tunnel.

![Page Apache via le tunnel](images/20-navigateur.png)

### 4.2 Test avec une base de données

J'installe MariaDB sur le serveur.

```bash
sudo apt install mariadb-server
sudo systemctl status mariadb
sudo netstat -anp | grep 3306
```

MariaDB écoute seulement sur 127.0.0.1:3306. On ne peut donc pas l'atteindre directement depuis Windows.

![Statut de MariaDB](images/21-mariadb-status.png)

![Port 3306](images/22-port-3306.png)

Je crée une base et un utilisateur de test.

```sql
CREATE DATABASE tp_ssh;
CREATE USER 'tpuser'@'localhost' IDENTIFIED BY 'Tp_Ssh_2026';
GRANT ALL PRIVILEGES ON tp_ssh.* TO 'tpuser'@'localhost';
USE tp_ssh;
CREATE TABLE test (id INT, message VARCHAR(100));
INSERT INTO test VALUES (1, 'Connexion MariaDB via tunnel SSH');
SELECT * FROM test;
```

![Création de la base](images/23-mariadb-creation.png)

J'ouvre un deuxième tunnel. Le port 3307 de mon PC mène au port 3306 du serveur. Je n'utilise pas le 3306 pour éviter un conflit avec XAMPP, qui est installé sur mon PC.

```bash
ssh -L 3307:127.0.0.1:3306 aissata@192.168.1.9
```

![Tunnel vers MariaDB](images/24-tunnel-mysql.png)

Dans une autre fenêtre, je me connecte à la base avec le client MySQL de XAMPP. Le serveur annonce MariaDB 10.11.19 sous Debian 12. C'est donc bien la base de la VM, pas celle de XAMPP.

```bash
C:\xampp\mysql\bin\mysql.exe -h 127.0.0.1 -P 3307 -u tpuser -p
```

![Connexion avec le client MySQL](images/25-client-mysql.png)

```sql
USE tp_ssh;
SELECT * FROM test;
```

![SELECT depuis Windows](images/26-select-tunnel.png)

## Conclusion

Le serveur SSH est installé et écoute sur le port 22. La connexion depuis Windows marche avec un mot de passe, puis avec une clé, sans mot de passe. Les tunnels SSH m'ont permis d'accéder à Apache et à MariaDB de la VM, sans exposer ces services sur le réseau.
