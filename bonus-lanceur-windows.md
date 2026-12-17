# Bonus : ouvrir l'application par double-clic sous Windows

Ce bonus concerne l'utilisation quotidienne d'une application deja installee.
Il ne remplace pas le premier chapitre : Node.js, les dependances, le fichier
`.env` et la base locale doivent etre prepares au prealable.

## Utilisation quotidienne

1. Ouvrir le dossier du projet.
2. Double-cliquer sur **Lancer application.cmd**.
3. Attendre l'ouverture du navigateur, puis se connecter avec son compte habituel.

Le serveur reste en arriere-plan. Fermer le navigateur ne l'arrete pas.
Pour l’arrêter, enregistrer son travail puis choisir **Arrêter l’application**
dans **Détails de l’application**, ou double-cliquer sur
**Arreter application.cmd**. **Lancer application.cmd** permet de le rouvrir.
Un nouveau double-clic reutilise le serveur demarre par ce lanceur, sans creer
une seconde instance. Apres un redemarrage de Windows, relancer le fichier.
L'application reste accessible seulement sur cet ordinateur, a
`http://127.0.0.1:3000`, pas depuis un telephone. Aucun abonnement n'est ajoute.

Pour un acces plus pratique : clic droit sur le fichier, **Afficher plus
d'options > Envoyer vers > Bureau (creer un raccourci)**. Creer un raccourci,
ne pas deplacer le fichier seul : il utilise le dossier `scripts` du projet.

## Premiere preparation et mises a jour

Sur un nouveau poste Windows, installer Git, Node.js et pnpm, puis cloner le
dépôt applicatif dans la session Windows qui l’utilisera. Pour un dépôt privé,
ce compte Git doit disposer d'un accès en lecture. Le premier clone permet
de vérifier que l'accès fonctionne. Le lanceur n'installe aucun de ces outils.

Dans le dossier cloné, préparer la configuration locale et installer les
dépendances.

```powershell
pnpm install --frozen-lockfile
Copy-Item .env.example .env
```

Dans `.env`, remplacer le secret fourni en exemple. Sur une installation neuve,
lancer `pnpm dev`, ouvrir `http://127.0.0.1:3000/admin` et créer le premier
compte. Cette étape initialise aussi le schéma SQLite. Arrêter avec **Ctrl+C**,
exécuter `pnpm build`, puis double-cliquer sur **Lancer application.cmd**.
Pour transférer des données existantes, suivre la procédure du
[chapitre 11](11-espace-de-travail-local.md) avant de démarrer sur le nouveau poste.

Dans **Détails de l’application**, renseigner **Dossier de sauvegarde** avec
le chemin complet d’un dossier existant en dehors du projet. Pour utiliser
un dossier synchronisé par Google Drive ou OneDrive, copier son chemin depuis
l’Explorateur Windows. Le chemin est enregistré sur ce poste.

Pour une mise à jour courante, enregistrer son travail puis cliquer sur
**Vérifier la mise à jour**. L’application affiche les nouveautés et les
éventuels fichiers requis. Renseigner leur chemin, puis choisir
**Installer la version**. L’application vérifie les fichiers, prépare la
compilation, arrête le serveur et
vérifie la sauvegarde de la base et des pièces jointes dans le dossier configuré.
Elle applique ensuite les migrations SQLite avant de relancer le serveur.
Une version peut aussi livrer une mise à jour des données, par exemple pour
compléter un catalogue de référence. Elle porte un numéro enregistré dans
SQLite et s’exécute une seule fois par base.
L’absence de dossier ou l’échec de la sauvegarde bloque la mise à jour.
La page se recharge après le redémarrage et affiche la version installée.
Internet est nécessaire
à cette opération. Le bouton est réservé à la version lancée par le raccourci
Windows.

Pour passer d’un ancien lanceur au lanceur avec migrations, exécuter une
fois `git pull --ff-only` dans le projet, puis cliquer sur **Mettre à jour**.
En cas d’erreur pendant la migration, SQLite annule la transaction et le
lanceur remet en service la compilation précédente.

## Comment le lanceur fonctionne

Le fichier `.cmd` appelle `scripts/launch-local.ps1` avec Windows PowerShell.
Le script verifie les prerequis, demarre Next.js sur l'adresse locale uniquement,
attend une reponse du serveur puis ouvre le navigateur par defaut.

Un verrou empeche les lancements simultanes. Le numero du processus et son heure
de demarrage permettent de reconnaitre le serveur deja lance. Si le port 3000
est occupe par un autre serveur, le lanceur s'arrete sans tuer ce processus.
Les journaux et cet etat temporaire restent dans `.local-launcher`, exclu de Git.
Ils ne contiennent pas une sauvegarde de la base de donnees.

Il s'agit d'un **lanceur**, pas d'un executable autonome : Node.js et les fichiers
du projet restent necessaires. L'option PowerShell `ExecutionPolicy Bypass`
ne s'applique qu'a cette execution, sans modifier la politique globale du PC.
N'executer que des scripts dont on connait la provenance ; une politique de
securite d'entreprise peut interdire leur execution.

## En cas de probleme

- Node.js introuvable : suivre le bonus d'installation du premier chapitre.
- Installation incomplete : verifier `.env`, les dependances et `pnpm build`.
- Port occupé : utiliser **Arreter application.cmd** pour le serveur du
  projet, ou **Ctrl+C** si ce serveur a été lancé dans un terminal.
- Serveur en erreur : lire `.local-launcher/server-error.log` et `server.log`.
- Mise à jour en erreur : lire le message affiché dans la page, puis consulter
  `.local-launcher/update.log` pour le détail technique.

Un echec laisse la fenetre ouverte pour lire le message. Le lanceur ne reinstalle
rien, n'effectue aucune migration et ne change ni les comptes ni les donnees.
