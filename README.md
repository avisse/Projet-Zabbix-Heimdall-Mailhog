#  Supervision Zabbix avec alertes e-mail sur Heimdall (Docker)

## Objectif
Mettre en place une supervision complète sur une application web (**Heimdall**) déployée via Docker :
- Vérifier sa disponibilité avec **Zabbix**.
- Déclencher une alerte en cas de panne.
- Envoyer des e-mails d’alerte, captés par **Mailhog** (SMTP local).

Contexte pédagogique : Mailhog permet de tester les mails localement sans utiliser Gmail/Outlook.

---

##  Architecture
- **VM** : Debian 12 sous VirtualBox
- **Services Docker** :
  - Heimdall
  - Zabbix (server, web, agent, MariaDB)
  - Mailhog (SMTP + webmail)
- **Réseau** : bridge Docker
- **Objectif métier** : garantir la disponibilité de l’accès utilisateur via Heimdall.
 Schéma :

![Architecture](docs/schema-archi.png)

---

##  Structure
zabbix-heimdall-mailhog/
│── README.md
│── .gitignore
│── heimdall/docker-compose.yml
│── zabbix/docker-compose.yml
│── docs/
├── schema-archi.png
├── mailhog-alert.png
├── dashboard.png
└── heimdall-down.png


---

##  Déploiement

### Heimdall
```bash
cd heimdall
docker compose up -d


Accessible sur : http://localhost:8080

Zabbix + Mailhog
cd zabbix
docker compose up -d

 Zabbix Web : http://localhost:8090
 (Admin / zabbix)
Mailhog Web : http://localhost:8025
