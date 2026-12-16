# TP DNS avec BIND9

**Cours** : Services Réseaux Avancés (Dr GUEYE) – ESP/UCAD, L3 GLSI
**Étudiante** : Aissata Ametti
**Binôme** : El Hadj Makhtar Dramé (il s'occupe de ns2)

> Ce dépôt ne contient aucun mot de passe. Le fichier `bind/transfert.key.exemple` contient un faux secret.

Le TP a deux parties :

1. **Partie 1** : je fais un serveur DNS seule, sur ma VM (domaine `glsi.local`).
2. **Partie 2** : je refais un DNS complet avec mon binôme (domaine `groupe3.lab`) : zones, DHCP, serveur secondaire et sécurité.

---

# PARTIE 1 – Mon premier serveur DNS (`glsi.local`)

## 1.1 Installation de BIND9

J'ai installé BIND9 sur ma VM Debian 12.

```
sudo apt install bind9 bind9utils bind9-doc -y
sudo systemctl status named
```

Le service `named` est `active (running)`.

![Installation](captures/partie1-glsi/01-install-bind9.png)
![Fin de l'installation](captures/partie1-glsi/02-install-fin.png)
![Status de named](captures/partie1-glsi/03-status-named.png)

## 1.2 Vérifier le port 53

Un serveur DNS écoute sur le port **53**. Je vérifie avec `ss` que `named` écoute bien.

```
sudo ss -tulnp | grep :53
```

![Port 53](captures/partie1-glsi/04-ports-53.png)

## 1.3 Les fichiers de BIND

Toute la configuration est dans `/etc/bind`.

```
cd /etc/bind
ls -l
```

- `named.conf.options` : les options générales.
- `named.conf.local` : mes zones.
- `db.local` : un modèle de fichier de zone.

![Dossier /etc/bind](captures/partie1-glsi/05-ls-etc-bind.png)

## 1.4 Les options

Dans `named.conf.options`, je dis à BIND d'écouter sur l'adresse de ma VM et d'accepter seulement les requêtes de mon réseau.

![named.conf.options](captures/partie1-glsi/06-nano-options.png)

## 1.5 La zone directe

Je copie le modèle `db.local` pour créer mon fichier de zone `db.glsi`.

```
sudo mkdir /etc/bind/zones
sudo cp db.local zones/db.glsi
```

Dans la zone, j'ai mis le SOA, les NS, des enregistrements A, des alias (CNAME) et un MX.

![db.local](captures/partie1-glsi/07-cat-db-local.png)
![Copie du modèle](captures/partie1-glsi/08-copie-zone.png)

Je déclare la zone dans `named.conf.local`.

![named.conf.local](captures/partie1-glsi/09-named-conf-local.png)

## 1.6 La zone inverse

La zone inverse sert à retrouver un nom à partir d'une adresse IP (PTR). Je crée le fichier `db.192` pour mon réseau, et je le vérifie avec `named-checkzone`.

```
sudo named-checkzone 1.168.192.in-addr.arpa db.192
```

Résultat : `OK`.

![Zone inverse](captures/partie1-glsi/10-nano-zone-inverse.png)
![checkzone inverse](captures/partie1-glsi/11-checkzone-inverse.png)

## 1.7 Redémarrer et tester

```
sudo named-checkconf
sudo systemctl restart named
sudo systemctl status named
```

![Restart et status](captures/partie1-glsi/12-restart-status.png)

Tests avec `dig` (je lui demande de répondre à partir de ma VM) :

```
dig @127.0.0.1 web.glsi.local
dig @127.0.0.1 glsi.local MX
dig @127.0.0.1 -x 192.168.1.14
```

![dig web](captures/partie1-glsi/13-dig-web.png)
![dig MX](captures/partie1-glsi/14-dig-mx.png)
![dig -x](captures/partie1-glsi/15-dig-x.png)

Test depuis mon PC Windows avec `nslookup` :

```
nslookup www.glsi.local 192.168.1.14
```

Ça marche aussi depuis un autre PC. (Les deux lignes `timed out` du début viennent de Windows qui essaie d'abord en IPv6.)

![nslookup Windows](captures/partie1-glsi/16-nslookup-windows.png)

## 1.8 Les journaux

Je regarde les journaux de `named` pour voir le démarrage et les requêtes.

```
sudo journalctl -u named
```

![Journal](captures/partie1-glsi/17-journal.png)

---

# PARTIE 2 – DNS en binôme (`groupe3.lab`)

- **Domaine** : `groupe3.lab`
- **Réseau** : `192.168.3.0/24`

## 2.1 Les machines

Mon binôme et moi ne sommes pas au même endroit. On a relié nos machines avec **ZeroTier**. C'est un réseau virtuel qui fait comme si on était sur le même réseau local.

| Machine | Adresse IP | À quoi elle sert |
|---|---|---|
| ns1 | 192.168.3.10 | serveur DNS principal |
| dhcp | 192.168.3.5 | serveur DHCP (Kea) |
| srv-web | 192.168.3.20 | SSH et noVNC |
| ns2 | 192.168.3.11 | serveur DNS secondaire (chez Makhtar) |
| client1 | donnée par DHCP | machine de test |

ns1, dhcp et srv-web sont sur ma même VM, avec 3 adresses IP.

Étapes de ZeroTier : créer l'organisation et le réseau `groupe3-lab`, installer ZeroTier, rejoindre le réseau, puis autoriser chaque machine.

![Organisation ZeroTier](captures/partie2-groupe3/zerotier-organisation.png)
![ZeroTier sur ns1](captures/partie2-groupe3/zerotier-join-ns1.png)
![Adresses de ns1](captures/partie2-groupe3/ip-ns1-zerotier.png)
![Membres autorisés](captures/partie2-groupe3/zerotier-membres.png)

## 2.2 Cache et ACL

**Ce que j'ai fait** : j'ai configuré BIND sur ns1 (fichier `bind/named.conf.options`).

- Les requêtes sont autorisées seulement depuis `192.168.3.0/24` (ACL `lan`).
- Les questions inconnues sont envoyées à `8.8.8.8` et `1.1.1.1` (redirecteurs).

![Options de ns1](captures/partie2-groupe3/options-ns1.png)

**Test du cache** : je lance deux fois la même commande.

```
dig @192.168.3.10 www.ucad.sn
```

- 1re fois : 179 ms.
- 2e fois : 0 ms. La réponse vient du cache.

![Cache](captures/partie2-groupe3/cache-dig.png)

**Test de l'ACL** : je fais la requête avec une adresse hors du réseau (`-b 192.168.1.14`).

- Résultat : `REFUSED`. L'ACL fonctionne.

![ACL](captures/partie2-groupe3/acl-refused.png)

## 2.3 Zone directe

**Ce que j'ai fait** : j'ai créé la zone `groupe3.lab` (fichier `zones/db.groupe3.lab`) avec :

- SOA et NS
- A : ns1, ns2, dhcp, srv-web
- CNAME : `ssh` et `novnc` qui pointent vers `srv-web`
- MX et TXT

![Zones déclarées](captures/partie2-groupe3/named-conf-local-zones.png)

**Vérification du fichier** :

```
sudo named-checkzone groupe3.lab /etc/bind/zones/db.groupe3.lab
```

Résultat : `OK`.

![checkzone](captures/partie2-groupe3/zone-checkzone.png)

**Tests avec dig** :

| Commande | Résultat |
|---|---|
| `dig srv-web.groupe3.lab` | `192.168.3.20` |
| `dig ssh.groupe3.lab` | CNAME vers srv-web, puis `192.168.3.20` |
| `dig groupe3.lab MX` | `srv-web.groupe3.lab.` |
| `dig groupe3.lab TXT +short` | le texte du TP |
| `dig groupe3.lab NS +short` | ns1 et ns2 |

![dig srv-web](captures/partie2-groupe3/dig-srv-web.png)
![dig ssh](captures/partie2-groupe3/dig-ssh.png)
![dig MX](captures/partie2-groupe3/dig-mx.png)
![dig TXT et NS](captures/partie2-groupe3/dig-txt-ns.png)

### Connexion par nom (SSH et noVNC)

Depuis la VM de Makhtar, j'ai testé SSH et noVNC avec les **noms** et pas avec l'adresse IP. Sa VM utilise mon DNS grâce à ces commandes :

```
sudo resolvectl dns zt6q3f2f7b 192.168.3.10 192.168.3.11
sudo resolvectl domain zt6q3f2f7b groupe3.lab
ssh aissata@ssh.groupe3.lab
ssh -L 6080:localhost:6080 aissata@novnc.groupe3.lab
```

- Les deux noms donnent la même machine (la même empreinte SSH). C'est normal : ce sont des CNAME vers srv-web.
- La page noVNC s'ouvre sur `http://localhost:6080/vnc.html`, dans le navigateur **de la VM** (le tunnel SSH est dans la VM, pas dans Windows).

Sur ma VM, SSH écoute sur le port 22, et noVNC (`websockify`) sur le port 6080 vers le serveur VNC (port 5902).

![SSH et noVNC actifs](captures/partie2-groupe3/novnc-services.png)
![websockify](captures/partie2-groupe3/novnc-websockify.png)
![DNS de la VM de Makhtar](captures/partie2-groupe3/ssh-resolvectl.png)
![SSH par nom](captures/partie2-groupe3/ssh-par-nom.png)
![Tunnel noVNC](captures/partie2-groupe3/novnc-tunnel.png)
![Page noVNC](captures/partie2-groupe3/novnc-page.png)
![Bureau noVNC](captures/partie2-groupe3/novnc-bureau.png)

## 2.4 Zone inverse

**Ce que j'ai fait** : j'ai créé la zone `3.168.192.in-addr.arpa` (fichier `zones/db.192.168.3`). Elle contient les PTR de `.10`, `.11`, `.5` et `.20`. Dans un PTR, on écrit seulement le dernier octet.

![Contenu de la zone inverse](captures/partie2-groupe3/zone-inverse-contenu.png)
![checkzone inverse](captures/partie2-groupe3/reverse-checkzone.png)

```
dig -x 192.168.3.20
```

Résultat : `srv-web.groupe3.lab.`

![dig -x](captures/partie2-groupe3/dig-x.png)
![PTR de .10, .11 et .5](captures/partie2-groupe3/dig-x-boucle.png)

## 2.5 DHCP (Kea) avec le DNS

**Ce que j'ai fait** : dans `kea/kea-dhcp4.conf`, Kea donne aux clients :

- les serveurs DNS : `192.168.3.10` et `192.168.3.11`
- le nom de domaine : `groupe3.lab`
- le domaine de recherche : `groupe3.lab` (pour pouvoir écrire juste `srv-web`)

Les baux sont stockés dans un fichier (`memfile`), donc il n'y a aucun mot de passe de base de données.

![Configuration de Kea](captures/partie2-groupe3/kea-conf.png)
![Test de la configuration](captures/partie2-groupe3/kea-test.png)
![Kea actif](captures/partie2-groupe3/kea-status.png)

**Préparer client1** : installer ZeroTier, rejoindre le réseau, puis l'autoriser **sans adresse IP** (c'est Kea qui la donne).

![client1 : installation](captures/partie2-groupe3/client1-install-zerotier.png)
![client1 : join](captures/partie2-groupe3/client1-join.png)
![client1 : autorisé](captures/partie2-groupe3/client1-autorise.png)

**Test sur client1** :

```
sudo dhclient -v zt6q3f2f7b
cat /etc/resolv.conf
ping -c 3 srv-web
```

- client1 reçoit `192.168.3.100`.
- `resolv.conf` contient `search groupe3.lab` et les deux serveurs DNS.
- `ping srv-web` marche avec le nom court.

![dhclient](captures/partie2-groupe3/kea-dhclient.png)
![resolv.conf et ping](captures/partie2-groupe3/kea-resolv-ping.png)

## 2.6 Serveur secondaire (ns2)

**Chez Makhtar (ns2)** : il installe ZeroTier et BIND, puis déclare les zones de type `secondary` qui prennent leurs données depuis ns1.

![ns2 : ZeroTier](captures/partie2-groupe3/ns2-zerotier-join.png)
![ns2 : adresse et ping](captures/partie2-groupe3/ns2-ip-ping.png)
![ns2 : named actif](captures/partie2-groupe3/ns2-named-status.png)
![ns2 : zones secondaires](captures/partie2-groupe3/ns2-conf-local.png)
![ns2 : vérification](captures/partie2-groupe3/ns2-checkconf-restart.png)

**Sur ns1** : j'ai ajouté `notify yes;`, `also-notify` et `allow-transfer` dans chaque zone (fichier `bind/named.conf.local`).

**Résultat** : les fichiers de zone sont arrivés sur ns2, et il répond aux requêtes.

![Fichiers reçus sur ns2](captures/partie2-groupe3/ns2-zone-recue.png)
![ns2 répond](captures/partie2-groupe3/ns2-dig-soa.png)

**Test de propagation** : j'ai changé le serial sur ns1, puis `sudo rndc reload`.

![Avant : ns2 en retard](captures/partie2-groupe3/propagation-avant.png)
![Transfert forcé](captures/partie2-groupe3/propagation-retransfer.png)
![ns1 et ns2 au même serial](captures/partie2-groupe3/propagation-serial.png)

- Après quelques secondes, ns1 et ns2 ont le même serial. Je n'ai rien fait sur ns2.

**Test AXFR depuis client1** (copier toute la zone) :

```
dig @192.168.3.10 groupe3.lab AXFR
dig @192.168.3.11 groupe3.lab AXFR
```

- Résultat : `Transfer failed` pour les deux.
- Un premier test avait montré un défaut : ns2 acceptait l'AXFR de tout le monde. Je l'ai corrigé avec `allow-transfer { none; };` sur ns2.

![AXFR accepté par ns2 (défaut)](captures/partie2-groupe3/axfr-ns2-ouvert.png)
![Correction sur ns2](captures/partie2-groupe3/ns2-allow-transfer-none.png)
![AXFR refusé sur ns1](captures/partie2-groupe3/axfr-ns1-refuse.png)
![AXFR refusé depuis client1](captures/partie2-groupe3/axfr-client1.png)

**Test avec ns1 arrêté** :

```
sudo systemctl stop named     (sur ns1)
dig srv-web.groupe3.lab +short   (sur client1)
```

- Sur client1, `dig` répond quand même (`192.168.3.20`). ns2 a pris le relais.
- J'ai ensuite redémarré ns1.

![ns1 arrêté](captures/partie2-groupe3/arret-ns1.png)
![client1 résout via ns2](captures/partie2-groupe3/arret-ns1-client1.png)
![ns1 redémarré](captures/partie2-groupe3/ns1-redemarre.png)

## 2.7 Sécurité

### Clé TSIG

Une clé TSIG protège le transfert de zone entre ns1 et ns2. Seul celui qui a la clé peut copier la zone.

- Création : `tsig-keygen -a hmac-sha256 transfert-ns1-ns2`
- Les deux serveurs ont la même clé. On a vérifié avec un hash du secret, sans jamais l'afficher.
- Sans la clé : `Transfer failed`.
- Avec la clé (`dig ... AXFR -k`) : la zone s'affiche, avec une ligne TSIG en bas.
- Après la mise en place de la clé, la propagation du serial marche toujours.

![Clé créée (secret masqué)](captures/partie2-groupe3/tsig-cle-creee.png)
![Hash du secret sur ns1](captures/partie2-groupe3/tsig-hash-ns1.png)
![Hash du secret sur ns2](captures/partie2-groupe3/tsig-hash-ns2.png)
![Config TSIG sur ns1](captures/partie2-groupe3/tsig-conf-ns1.png)
![Config TSIG sur ns2](captures/partie2-groupe3/tsig-conf-ns2.png)
![Sans clé](captures/partie2-groupe3/tsig-sans-cle.png)
![Avec clé](captures/partie2-groupe3/tsig-avec-cle.png)
![Propagation avec TSIG](captures/partie2-groupe3/tsig-propagation.png)

### Version de BIND cachée

Dans les options : `version "Non disponible";`

```
dig @192.168.3.10 version.bind chaos txt +short
```

Résultat : `"Non disponible"`.

![Version cachée](captures/partie2-groupe3/version-masquee.png)

### Pare-feu ufw

Sur ns1, j'ai autorisé seulement :

- SSH (22)
- DNS (53 udp et tcp) depuis `192.168.3.0/24`
- DHCP (67 udp) sur l'interface ZeroTier
- ZeroTier (9993 udp)

Tout le reste est bloqué. Test : un `nslookup` depuis mon Windows (hors du réseau du TP) reste sans réponse. Le DNS et le DHCP marchent toujours depuis client1.

![ufw](captures/partie2-groupe3/ufw-status.png)
![DNS et DHCP depuis client1](captures/partie2-groupe3/kea-redemarre-ufw-dhclient.png)
![nslookup bloqué](captures/partie2-groupe3/ufw-nslookup-bloque.png)

### Les journaux

- Pare-feu : `sudo journalctl -k | grep "UFW BLOCK" | grep -E "DPT=53 "` montre mon Windows bloqué sur le port 53.
- BIND : `sudo journalctl -u named | grep -i -E "denied|refused"` montre les transferts de zone refusés (`denied`).

![Journal ufw](captures/partie2-groupe3/journal-ufw.png)
![Journal named](captures/partie2-groupe3/journal-named.png)

## 2.8 Problèmes rencontrés

| Problème | Explication | Solution |
|---|---|---|
| client1 ne recevait pas d'adresse | Kea avait démarré avant ZeroTier, donc l'interface n'existait pas encore | Redémarrer Kea, puis lui dire de démarrer après ZeroTier |
| `dig` vers ns2 sans réponse (timeout) | Le pare-feu de ns2 n'ouvrait le port 53 que pour un autre réseau | Ouvrir le port 53 pour `192.168.3.0/24` |
| ns2 acceptait l'AXFR de tout le monde | Aucune limite sur ns2 | `allow-transfer { none; };` sur ns2 |
| Un secret TSIG est apparu sur une capture | Collage du fichier de clé dans le terminal | Nouvelle clé, envoyée sans l'afficher. La capture n'est pas dans le dépôt. |
| noVNC refusé sur le navigateur Windows de Makhtar | Le tunnel SSH est dans sa VM, pas dans Windows | Ouvrir le navigateur dans la VM |

![Timeout vers ns2](captures/partie2-groupe3/panne-dig-ns2-timeout.png)
![ufw de ns2 (avant)](captures/partie2-groupe3/panne-ns2-ufw.png)
![ufw de ns2 (après)](captures/partie2-groupe3/ns2-ufw-corrige.png)
![Diagnostic Kea avec tcpdump](captures/partie2-groupe3/panne-kea-tcpdump.png)

## 2.9 Contrôle avant dépôt

Avant d'envoyer mes fichiers, je cherche les mots de passe et secrets avec `grep`. Seul le faux secret du fichier modèle apparaît.

```
grep -rniE "secret|passe|password|passwd" ~/tp-dns
```

![Contrôle anti-secret](captures/partie2-groupe3/depot-controle-secret.png)

---

## Fichiers du dépôt

```
tp-dns/
├── README.md
├── bind/        named.conf.options, named.conf.local, transfert.key.exemple
├── zones/       db.groupe3.lab, db.192.168.3
├── kea/         kea-dhcp4.conf
├── ufw/         ufw-status.txt
└── captures/    partie1-glsi/  et  partie2-groupe3/
```
