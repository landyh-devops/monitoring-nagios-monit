# Installation de ntopng (Debian / Ubuntu)

ntopng analyse le trafic réseau en temps réel : quelles machines et quelles applications consomment la bande passante.

## Installation

Ajouter le dépôt officiel ntop en suivant les instructions de https://packages.ntop.org pour votre version de Debian ou d’Ubuntu, puis :

```bash
sudo apt-get update
sudo apt-get install -y ntopng
```

## Configuration minimale

Fichier `/etc/ntopng/ntopng.conf` :

```
-i=eth0                 # interface à analyser
-w=127.0.0.1:3000       # interface web en local seulement
--community
```

```bash
sudo systemctl enable --now ntopng
```

## Accès

L’interface web n’écoute qu’en local. Y accéder par tunnel SSH :

```bash
ssh -L 3000:127.0.0.1:3000 admin@192.0.2.5
# puis ouvrir http://localhost:3000
```

Changer le mot de passe par défaut à la première connexion.
