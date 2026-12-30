# monitoring-nagios-monit

> **FR** : Exemples de configuration pour superviser des serveurs Linux avec Nagios, Monit et ntopng, avec alertes et redémarrage automatique.
> **EN**: Configuration examples to monitor Linux servers with Nagios, Monit and ntopng, with alerts and automatic restarts.

## Contexte et problème

Les pannes et les saturations (disque plein, service arrêté, CPU à 100 %) étaient découvertes trop tard, souvent par les utilisateurs. Il fallait être alerté avant, et relancer automatiquement les services qui tombent.

## Solution

Trois outils complémentaires :

| Outil | Rôle |
|---|---|
| **Nagios** | Vue centrale de tous les serveurs, contrôles réguliers et alertes mail selon des seuils |
| **Monit** | Sur chaque serveur : relance automatiquement un service arrêté (Nginx, MySQL) |
| **ntopng** | Analyse du trafic réseau : qui consomme la bande passante |

## Architecture

```mermaid
flowchart LR
    N[Serveur Nagios] -->|NRPE 5666| W[web01]
    N -->|NRPE 5666| D[db01]
    N -->|HTTP| W
    W --- MW[Monit<br>relance Nginx]
    D --- MD[Monit<br>relance MySQL]
    N -->|mail| A[Administrateur]
    MW -->|mail| A
    MD -->|mail| A
```

## Seuils d’alerte

| Contrôle | Warning | Critical |
|---|---|---|
| Charge CPU (par cœur, 1/5/15 min) | 0,8 / 0,7 / 0,6 | 1,0 / 0,9 / 0,8 |
| RAM utilisée | 80 % | 90 % |
| Disque `/` libre | 20 % | 10 % |
| Temps de réponse HTTP | 2 s | 5 s |
| Monit : disque utilisé | alerte à 85 % | — |
| Monit : service arrêté | redémarrage auto | alerte après 3 redémarrages en 5 cycles |

## Contenu

```
nagios/objects/   hôtes, services, commandes, contacts
nagios/nrpe.cfg.example   contrôles locaux sur chaque serveur
monit/            config principale et surveillance de Nginx et MySQL
ntopng/INSTALL.md installation et accès sécurisé
lab/ + docker-compose.yml   lab local pour tester Nagios
```

## Tester en local

```bash
git clone https://github.com/landyh-devops/monitoring-nagios-monit.git
cd monitoring-nagios-monit
docker compose up -d
# ouvrir http://localhost:8085/nagios  (identifiants par défaut de l'image : nagiosadmin / nagios)
docker compose stop web-test    # le service HTTP passe en CRITICAL après quelques minutes
docker compose start web-test   # puis revient en OK
```

Changer les identifiants par défaut avant toute utilisation réelle.

## Déployer sur de vrais serveurs

1. Copier les fichiers de `nagios/objects/` dans `/usr/local/nagios/etc/objects/` (ou `/etc/nagios4/conf.d/`) et vérifier : `nagios -v /usr/local/nagios/etc/nagios.cfg`.
2. Installer `nagios-nrpe-server` et les plugins sur chaque serveur, puis y copier `nrpe.cfg.example`.
3. Installer Monit, copier `monit/` dans `/etc/monit/`, puis `monit -t && systemctl reload monit`.

## Résultat et ce que j’ai appris

- Les problèmes sont détectés avant que les utilisateurs ne les signalent.
- Monit règle seul les arrêts simples, mais alerte s’il redémarre trop souvent : un service qui tombe en boucle cache un vrai problème.
- Les interfaces web de supervision ne doivent pas être exposées sur Internet (accès local ou tunnel SSH).

## Pistes d’amélioration

- Passer à Prometheus et Grafana pour les métriques et les tableaux de bord.
- Envoyer les alertes vers une messagerie d’équipe.
