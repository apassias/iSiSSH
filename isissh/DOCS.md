# iSiSSH Studio · canal bêta

Essayer sur une VM de test, après sauvegarde complète. Ne pas utiliser sur une installation critique. Ce paquet doit être construit par Home Assistant lors de l’installation. Il nécessite Internet.

1. Active le mode avancé dans ton profil. Va dans Paramètres → Personnes → Utilisateurs. Ouvre ton utilisateur administrateur et copie son identifiant de 32 caractères.
2. Dans la configuration de l’application, renseigne cet identifiant dans `owner_id`. Ne fournis ni mot de passe ni jeton. Laisse `autonomous` désactivé. Enregistre, démarre et ouvre l’interface via Home Assistant. Aucun port à publier.
3. Vérifie que le terminal fonctionne. Pour utiliser Codex, lis les risques ci-dessous. Si tu acceptes ces droits, active `autonomous`, enregistre et redémarre l’application. Choisis Connexion à Codex et termine l’authentification sur ton propre appareil.
4. Ouvre Discussions Codex puis Nouvelle discussion. Pour un premier essai, demande « Lance ha-dev check sans rien modifier ». Le bouton + des onglets ouvre une deuxième discussion. Évite les modifications simultanées du même fichier. Fermer un onglet détache la session Codex. Arrêter l’application coupe ses processus.

## Droits et précautions

Dès l’installation le conteneur peut modifier /homeassistant et appeler l’API Core. Le mode autonome autorise Codex à exécuter des commandes sans confirmation dans le conteneur. Il peut lire des secrets, transmettre du contenu au service de modèle et commander des équipements réels. Les consignes de prudence fournies au modèle ne constituent pas une barrière technique. Réserve l’application à un administrateur de confiance. Pour révoquer ces droits, désinstalle l’application.

La passerelle sauvegarde une partie des fichiers de configuration au lancement de Codex et conserve dix archives dans /data/backups. Ces fichiers peuvent contenir des secrets. Les bases de données et fichiers cachés sont exclus. Aucune restauration automatique. Conserve une sauvegarde indépendante.

En cas d’accès refusé, vérifie le compte connecté, son ID et la présence des en-têtes utilisateur Ingress dans ta version du Supervisor. En cas d’échec de construction ou de démarrage, consulte les journaux du Supervisor et de l’application. Ne partage jamais de jeton ou de clé.

## Discussions Codex

Une fois connecté, ouvre Discussions Codex ou Chats. Choisis une discussion récente de /homeassistant ou touche Nouvelle discussion. Les discussions ouvertes ont chacune un onglet. Les brouillons texte sont enregistrés par navigateur. « Bas » revient à la réponse la plus récente. Modèle permet de choisir le modèle et le niveau de raisonnement pour la prochaine tâche.

Joindre accepte la galerie, la caméra et les fichiers. Sélection multiple selon le navigateur. Les pièces ne sont transférées qu'à l'envoi, pour un maximum de 32 Mio cumulés. Les images JPEG, PNG, GIF et WebP sont aussi fournies comme images locales à Codex. Les documents et les autres formats sont référencés par leur chemin. Les fichiers envoyés restent sous /data/attachments et peuvent figurer dans les sauvegardes. N'envoie pas de secrets. Les données utilisées par le modèle peuvent être transmises à son fournisseur.

Tu peux envoyer un complément pendant une tâche lancée dans le chat. Les terminaux A et B restent indépendants. Attends la fin d'une tâche de terminal avant de reprendre sa discussion dans le chat. Le redémarrage de l’application interrompt les tâches en cours.

## Reprise et dictée

Dans Chats, retrouve les onglets ouverts et les sessions récentes de Codex A et B du dossier /homeassistant. Le chat complète la liste de Codex à partir des 120 journaux locaux les plus récents. Recherche un titre ou envoie /resume seul dans le chat pour ouvrir la liste. Sélectionne le fil puis écris la suite. Attends que la tâche du terminal soit terminée.

Dicter utilise le service vocal français du navigateur, qui peut transmettre le son à son fournisseur. L’écoute reprend après un silence tant que la discussion reste visible. Une courte coupure est possible à la relance. Stop rend le brouillon modifiable. Seul Envoyer le transmet à Codex. Si le micro est indisponible dans Companion, ouvre Home Assistant en HTTPS dans Chrome et autorise le microphone.

## Onglets et affichage

Utilise le + à droite des onglets pour lancer une autre discussion. Chats permet de reprendre une discussion existante. Chaque tâche lancée dans le chat dispose de son propre compteur. La croix masque la discussion sans arrêter la tâche. Dans Chats, sélectionne Reprendre pour retrouver le brouillon. Seul Arrêter demande une interruption à Codex. Une mise à jour ou un arrêt de l’application interrompt les tâches.

Le menu ☰ ouvre les connexions SSH et SFTP et les deux terminaux avancés. Scinder affiche le dernier autre onglet utilisé ou propose un second volet. Unifier revient à un seul volet. Le bouton ⛶ masque les barres d’iSiSSH et demande le plein écran au navigateur. Si Home Assistant refuse cette demande, ses propres barres restent visibles. Réduire revient à la vue normale.

Les onglets, positions de lecture, choix de modèle et brouillons texte sont enregistrés dans /data/workspaces par propriétaire et par navigateur. Ils peuvent figurer dans les sauvegardes. Évite les secrets. Les pièces non envoyées restent en mémoire uniquement, il faut les sélectionner à nouveau après rechargement. Effacer les données du navigateur fait perdre le lien avec cet espace. L’historique des discussions envoyées reste disponible dans Chats.

Dans Chats, ferme d’abord l’onglet concerné, puis utilise ••• sur une discussion inactive sans brouillon pour la renommer ou l’archiver. Archives permet de la restaurer. La suppression définitive exige de saisir SUPPRIMER et concerne aussi les sous-discussions sur le serveur. Vérifie que le fil est inactif sur les autres appareils et dans les terminaux avant toute suppression.

## Statistiques

Le bouton Stats reste accessible en plein écran. Le panneau affiche les mesures Linux accessibles à iSiSSH, l’espace du volume /homeassistant, les débits réseau du conteneur et le nombre de tâches lancées dans le chat. Les graphiques conservent jusqu’à 60 mesures, renouvelées toutes les trois secondes quand le panneau est ouvert. Le calcul du CPU et des débits commence à la deuxième mesure. Une valeur indisponible est représentée par un tiret.

## Activité du serveur

Sélectionne la jauge CPU, RAM ou Disque pour voir la courbe et le pic mesurés depuis l’ouverture de Stats, sur les 60 derniers relevés au maximum. Le premier point apparaît dès qu’une valeur est disponible. La réception et l’émission concernent iSiSSH. Ouvre « À propos des mesures » pour le détail.
