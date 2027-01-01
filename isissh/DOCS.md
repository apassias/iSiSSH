# iSiSSH Studio · canal bêta

Essayer sur une VM de test, après sauvegarde complète. Ne pas utiliser sur une installation critique. Ce paquet doit être construit par Home Assistant lors de l’installation. Il nécessite Internet.

1. Active le mode avancé dans ton profil. Va dans Paramètres → Personnes → Utilisateurs. Ouvre ton utilisateur administrateur et copie son identifiant de 32 caractères.
2. Dans la configuration de l’application, renseigne cet identifiant dans `owner_id`. Ne fournis ni mot de passe ni jeton. Laisse `autonomous` désactivé. Enregistre, démarre et ouvre l’interface via Home Assistant. Aucun port à publier.
3. Vérifie que le terminal fonctionne. Pour utiliser Codex, lis les risques ci-dessous. Si tu acceptes ces droits, active `autonomous`, enregistre et redémarre l’application. Choisis Connexion à Codex et termine l’authentification sur ton propre appareil.
4. Ouvre Codex A. Pour un premier essai, demande « Lance ha-dev check sans rien modifier ». Codex B ouvre une deuxième session. Évite les modifications simultanées du même fichier. Fermer un onglet détache la session Codex. Arrêter l’application coupe ses processus.

## Droits et précautions

Dès l’installation le conteneur peut modifier /homeassistant et appeler l’API Core. Le mode autonome autorise Codex à exécuter des commandes sans confirmation dans le conteneur. Il peut lire des secrets, transmettre du contenu au service de modèle et commander des équipements réels. Les consignes de prudence fournies au modèle ne constituent pas une barrière technique. Réserve l’application à un administrateur de confiance. Pour révoquer ces droits, désinstalle l’application.

La passerelle sauvegarde une partie des fichiers de configuration au lancement de Codex et conserve dix archives dans /data/backups. Ces fichiers peuvent contenir des secrets. Les bases de données et fichiers cachés sont exclus. Aucune restauration automatique. Conserve une sauvegarde indépendante.

En cas d’accès refusé, vérifie le compte connecté, son ID et la présence des en-têtes utilisateur Ingress dans ta version du Supervisor. En cas d’échec de construction ou de démarrage, consulte les journaux du Supervisor et de l’application. Ne partage jamais de jeton ou de clé.
