# TP3
je suis KANGAH KOUAME LUC-MARTIAL, Etudiant en L3 SI Option BDGL. Dans la réalisation de ce TP je me suis mis dans la peau d'un étudiant en administration systèmes/DevOps/ développement backend pour concevoir et validé une stack multi-conteneurs Docker Compose intégrant une API Flask, PostgreSQL et MinIO. Compétences mises en pratique: réseaux Docker isolés et résolution DNS interne, persistance par volumes, tests, d'API multipart(curl, hôte) sécurisations des secrets via .env.


COMPTE RENDU

REPONSES AUX QUESTIONS

PARTIE 1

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

Q4.

Rôle du healthcheck de db et de service_healthy dans depends_on : Sans healthcheck + service_healthy, depends_on attend seulement que le conteneur db soit démarré (started), pas que PostgreSQL soit prêt à accepter des connexions SQL. L'API pourrait alors démarrer trop tôt et échouer à se connecter au premier lancement. Avec service_healthy, Docker Compose attend que le test de santé de db passe au vert avant de démarrer les services dépendants.

PARTIE 2


<img width="663" height="379" alt="image" src="https://github.com/user-attachments/assets/7f757423-5b2a-49fd-868f-1680ff619515" />


Q1.

<img width="634" height="237" alt="Capture d&#39;écran 2026-11-29 120330" src="https://github.com/user-attachments/assets/e4fdad71-53ad-4640-9d5c-8237cc614147" />

Q2.

Emplacement physique des données et équivalent cloud : Sur la VM Linux, les données du volume nommé tp3_db-data se trouvent sur le disque de la VM dans le répertoire _data indiqué par docker volume inspect (typiquement /var/lib/docker/volumes/tp3_db-data/_data). L'équivalent cloud d'un volume persistant attaché à une machine virtuelle est un disque bloc réseau (par exemple AWS EBS, Azure Managed Disks ou GCP Persistent Disk), dont le cycle de vie peut être indépendant de l'instance de calcul.

Q3.

L'option -v supprime tous les volumes nommés rattachés aux services du fichier Compose (comme tp3_db-data et tp3_minio-data), ce qui efface définitivement les données persistées (bases de données, fichiers/objets stockés, états applicatifs) sans demande de confirmation. Sans sauvegarde externe récente, la perte de données est irréversible et peut provoquer une indisponibilité majeure ou une perte d'historique métier.

PARTIE 3

<img width="664" height="435" alt="image" src="https://github.com/user-attachments/assets/28bd4554-defe-44fd-97d5-a28ea2faa1b7" />


<img width="661" height="320" alt="image" src="https://github.com/user-attachments/assets/5b4f6d38-2831-440f-abc0-10794139f33f" />

<img width="723" height="586" alt="Capture d&#39;écran 2026-11-29 124915" src="https://github.com/user-attachments/assets/1522eb7b-4eda-47af-bc7a-2d3c99943d10" />


Q1.

Identifiant aléatoire (uuid4) dans la clé MinIO et collision de noms : L'ajout d'un uuid4 rend chaque clé objet unique. Si deux étudiants déposaient chacun un fichier photo.jpg sans uuid4 (ou avec une clé basée uniquement sur photo.jpg), le second dépôt écraserait l'objet du premier dans le bucket (ou provoquerait un conflit/une confusion entre deux fichiers distincts portant le même nom).

Q2.

Répartition PostgreSQL vs MinIO et pourquoi ne pas tout mettre en base : PostgreSQL stocke les métadonnées structurées (identifiant, nom d'origine, clé objet, taille, date de dépôt) pour faciliter la recherche, le tri et l'intégrité relationnelle, tandis que MinIO stocke le contenu binaire brut (les octets du fichier) dans le bucket. Stocker de gros fichiers directement dans la base alourdirait la base de données, ralentirait les sauvegardes/réplications et consommerait des ressources relationnelles moins adaptées au stockage objet qu'un service dédié comme MinIO.

Q3.

Passer de MinIO à Amazon S3 (code et Compose) : Dans le code de l'API, il faut retirer l'URL d'endpoint MinIO (endpoint_url) passée au client boto3 (pour qu'il cible les endpoints officiels d'Amazon S3) et fournir les identifiants/région AWS adaptés (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_DEFAULT_REGION ou un rôle IAM). Dans le fichier Compose, on n'a plus besoin du service minio ni de son volume dédié (sauf pour un test local), et on remplace les variables d'environnement pointant vers minio:9000 par la configuration/credentials S3.

Q4.

Pourquoi initialiser() reste nécessaire malgré depends_on : depends_on (même avec service_healthy sur db) ne garantit pas que tous les services dépendants aient terminé leur initialisation applicative (par exemple la création effective du bucket côté stockage objet ou une coupure/redémarrage ponctuel d'un service). initialiser() permet donc à l'API de vérifier/attendre que la base et le stockage soient réellement joignables et de créer la table et le bucket au démarrage.


PARTIE 4


<img width="706" height="147" alt="Capture d&#39;écran 2026-11-29 125020" src="https://github.com/user-attachments/assets/fce35cc8-e9a0-4e27-ab7e-1dcb019e3284" />


Q1.

Ce que montre docker compose config et où disparaît le secret : docker compose config affiche la configuration finale résolue où ${POSTGRES_PASSWORD} est remplacé par la valeur lue dans .env (app_mdp). Le secret n'a pas disparu de la machine (il reste dans .env sur la VM et dans l'environnement/volume), mais il a disparu du fichier docker-compose.yml et donc seulement du dépôt Git (à condition que .env soit bien ignoré).

Q2.

Deux solutions plus sûres qu'un fichier .env dans le cloud :

Un gestionnaire de secrets dédié (par exemple AWS Secrets Manager, HashiCorp Vault, Azure Key Vault ou GCP Secret Manager) offrant le chiffrement, le contrôle d'accès fin et la rotation des secrets.

Les rôles IAM / identités managées de la plateforme cloud (sans secret statique stocké dans un fichier sur le serveur ou le conteneur), combinés à l'injection sécurisée des variables/secrets au moment de l'exécution.
