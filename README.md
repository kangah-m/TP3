# TP3
je suis KANGAH KOUAME LUC-MARTIAL, Etudiant en administration systèmes/DevOps/ développement backend ayant conçu et validé une stack multi-conteneurs Docker Compose intégrant une API Flask, PostgreSQL et MinIO. Compétences mises en pratique: réseaux Docker isolés et résolution DNS interne, persistance par volumes, tests, d'API multipart(curl, hôte) sécurisations des secrets via .env.


COMPTE RENDU

REPONSES AUX QUESTIONS

1.2 Lancer et observer

Q1.
tp3-api-1
tp3-db-1 
tp3-minio-1

Le préfixe tp3 vient du nom du dossier de projet (~/tp3) utilisé par Docker Compose.
<img width="662" height="134" alt="image" src="https://github.com/user-attachments/assets/b4ba2c23-630d-4934-ba4c-1b226fbad530" />


Q2.
tp3-minio-1 172.18.0.3/16
tp3-api-1 172.18.0.4/16
tp3-db-1 172.18.0.2/16

172.18.0.0/16 adresse vers laquelle se résout db.

<img width="665" height="72" alt="image" src="https://github.com/user-attachments/assets/af522e3b-7a10-4ed4-ba7a-2f2a26264f77" />

Q3.
Le port 5432 n'est pas joignable depuis la VM (nc échoue) car db n'est pas publié sur l'hôte/VM avec ports: : il est uniquement accessible sur le réseau Docker interne tp3_default. C'est un bon choix de sécurité car la base de données n'est pas exposée inutilement aux ports de la machine hôte ou d'autres processus locaux. En cloud, cela correspond aux sous-réseaux privés (sans IP publique ni exposition directe sur internet), où seuls les services applicatifs autorisés (comme l'API) peuvent joindre la base via in réseau interne ou un groupe de sécurité restreint.
