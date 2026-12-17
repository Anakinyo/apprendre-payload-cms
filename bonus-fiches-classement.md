# Bonus : des fiches de classement numerotees par mission

Ce premier inventaire prolonge le suivi des missions. Chaque dossier a sa propre
fiche, rattachee directement a une mission de classement ou de classement et
elimination, independamment des journees de travail.

## Les champs

- Mission : une mission compatible deja creee.
- Numero de fiche : automatique si laisse vide a la creation, modifiable ensuite.
- Numero d'ordre : independant du numero de fiche ; initialise avec celui-ci si vide.
- Type de classement : W ou 1926.
- Série obligatoire et sous-série facultative.
- Description.
- Objet facultatif, choisi dans les entrées rattachées à la série ou à la sous-série sélectionnée.
- Date de début et date de fin, à saisir au format AAAA si elles sont connues.

Les dates extrêmes restent exprimées en années. Les libellés W et 1926
sont des choix de saisie : ils ne generent pas de cote reglementaire, ne
prechargent pas un cadre officiel et ne valident pas le classement a la place
de la personne qui realise la mission.

## Préparer les séries et sous-séries

Depuis l’espace de travail, ouvrir **Administration**, puis **Classement → Séries et sous-séries**. Choisir W ou 1926, saisir le code si disponible et le libellé, puis laisser la série parente vide pour créer une série. Pour créer une sous-série, choisir sa série parente dans le même plan. Une série « X - Fonds exemple » et une sous-série « 2 - Dossiers publics » donnent le code `2X` sur l’étiquette. Les libellés complets restent dans le back-office.

Par exemple, on peut créer « Affaires générales » puis « Police administrative » dans le plan Cadre 1926. Les termes sont à renseigner selon le plan utilisé pour la mission.

Dans une fiche, le type de classement détermine les séries proposées. La série détermine les sous-séries proposées. Le serveur vérifie aussi cette cohérence lorsque la fiche est créée via l’API. Un même nom peut exister dans les deux plans.

En création comme en modification d’un terme, **Enregistrer** revient à la liste. **Enregistrer et créer un nouvel élément** sauvegarde la saisie puis ouvre un formulaire vide. Les objets de classement proposent les mêmes actions grâce au composant Payload `VocabularySaveButtons`.

La liste affiche séparément les plans W et 1926. Cliquer sur le nom d’un terme pour le modifier. Les sous-séries sont en retrait sous leur série parente. **Vue tableau** ouvre la liste habituelle de Payload, avec ses filtres et actions de gestion. **Vue hiérarchique** revient à l’arborescence.

## Un compteur propre a chaque mission

La mission porte le champ `nextClassificationNumber`, affiche comme
« Prochain numero de fiche », initialise a 1. Pour reprendre un inventaire a 40,
modifier ce champ dans la mission puis creer une fiche sans saisir son numero.

Le hook de la collection `classification-records` lit ce compteur, attribue le
numero, puis avance le compteur dans la meme transaction SQLite. Si la creation
echoue, l'ensemble de la transaction est annule. L'adaptateur SQLite existant
serialise les transactions d'ecriture dans ce processus.

Une cle unique `mission:numero` protege aussi la base. Deux missions peuvent
chacune avoir une fiche 1 ; deux fiches de la meme mission ne le peuvent pas.
Une saisie manuelle de numero plus eleve avance le compteur. Une suppression
ne le fait pas reculer. Une reprise manuelle du compteur sur un numero deja
utilise produit une erreur et ne remplace jamais la fiche existante.

Le numero d'ordre sert au tri, puis le numero de fiche departage les egalites.
Modifier le contenu ou l'ordre ne renumerote pas la fiche. Une fiche existante
ne peut pas etre deplacee vers une autre mission dans ce premier jet.

## Parcours utilisateur

Ouvrir une mission de classement, puis « Nouvelle fiche » dans la section
« Fiches de classement ». La mission est deja choisie dans l'ecran de saisie
en chaine. Renseigner les champs puis cliquer sur « Enregistrer et continuer ».
Le suivi de mission affiche les fiches par ordre, par pages de 25. Dans
l’administration, le haut du formulaire d’une mission affiche les 25
premières fiches rattachées lorsque l’inventaire existe. Le lien sous le
tableau ouvre le suivi avec toutes les pages et l’impression des étiquettes.
Chaque numéro de fiche ouvre son formulaire. Le tableau affiche dans l’ordre
le numéro, le type de classement, la série, la sous-série, l’objet, la
description et les dates de début et de fin. Les en-têtes peuvent
passer sur plusieurs lignes pour laisser plus de place à la description.
Sur téléphone, faire défiler le tableau horizontalement.

Le menu **Colonnes** permet d’afficher, de masquer et de déplacer les
colonnes de l’inventaire. Le navigateur mémorise ce choix pour les missions.
Les colonnes **Client** et **Mission** ouvrent directement les fiches liées,
y compris lorsqu’elles sont sélectionnées dans la liste globale.

**Réordonner les fiches** classe tout l’inventaire de la mission par codes
de série et de sous-série, puis par position de l’objet dans le guide.
Au sein d’un même objet, les dates passent avant la description. Pour les
fiches sans objet, la description passe avant les dates. Les fiches sans objet suivent les fiches avec objet
dans la même série ou sous-série.
Pendant la saisie, noter le numéro de fiche sur un post-it posé sur le
dossier. Quand la saisie est terminée, cliquer sur **Réordonner les fiches**.
La cote calculée apparaît sous le numéro de fiche. Par exemple, la fiche 32
peut recevoir la cote `2X1`. Retrouver le post-it 32, ranger le dossier à sa
cote, puis retirer le post-it. Le numéro d’ordre indique la position dans
l’inventaire. Après un ajout, relancer le réordonnancement pour attribuer
les cotes manquantes. Après une correction de description, de dates ou
de classement, relancer le même bouton. Si le nouveau tri change des cotes,
vérifier la liste des anciennes et nouvelles cotes puis confirmer.
Le numéro de fiche reste la référence pour retrouver le dossier pendant
son déplacement ou son réétiquetage.

Dans **Administration → Fiches de classement**, la liste globale utilise
aussi des colonnes plus étroites pour les numéros, le plan et les années.
Les libellés des en-têtes vont à la ligne entre les mots. Les flèches de tri
se trouvent sous chaque libellé. Payload continue de gérer le tri, les filtres
et le choix des colonnes.

### Enchainer les dossiers

Apres confirmation du serveur, le formulaire prepare la fiche suivante :
numero enregistre + 1, memes selections, description et numero d'ordre,
mais dates de début et de fin vides. Le curseur revient sur la date de
début. La date de début peut être saisie seule. Si une date de fin est
indiquée, elle doit être égale ou postérieure à la date de début. La case
**Sans date** vide et grise les champs, et l’inventaire et les étiquettes
affichent **SD** pour une fiche sans date.

Une erreur conserve tous les champs. Le bouton est bloque pendant l'envoi ;
le serveur refuse un numero deja utilise. Si la connexion est interrompue
apres l'enregistrement, verifier la mission avant de choisir un autre numero.
Les valeurs reprises restent seulement en memoire dans cet ecran : recharger
la page ne restaure pas un brouillon. Un avertissement protege une saisie
modifiee lors de la fermeture ou du retour vers la mission.

Le formulaire classique de l'administration reste disponible pour creer une
fiche ponctuelle et corriger une fiche existante. La saisie en chaine reutilise
la meme API et les memes validations, sans modifier la base de donnees.

Dans l’administration, **Enregistrer** sauvegarde la fiche et revient à l’inventaire de sa mission. **Enregistrer et créer une nouvelle fiche** reprend la mission, le type de classement, la série, la sous-série et l’objet après la sauvegarde. Le numéro de fiche et le numéro d’ordre augmentent chacun de 1 à partir des valeurs enregistrées. Saisir la description et les dates disponibles.

Dans l’inventaire, cliquer sur un en-tête trie les fiches de la mission
avant de les répartir en pages. Cliquer de nouveau inverse le sens.
**Revenir à l’ordre de classement** rétablit l’ordre enregistré.

Si un champ obligatoire manque ou si les dates sont incohérentes, la fiche
reste ouverte. Le serveur valide les dates aussi pour les requêtes API.
L’administration et la saisie en chaîne gardent le message visible jusqu’à
la prochaine tentative d’enregistrement.

Dans le formulaire de l’administration, le sélecteur **Mission** permet de chercher par nom de client. Les choix affichent le client en premier, suivi de la date et de l’intitulé de la mission. Par exemple, « Mairie du Moulin · 12/03/2026 · Classement des délibérations ». Le nom affiché se met à jour si le client est renommé.

### Construire cette saisie dans le fil rouge

1. La page serveur `src/app/(frontend)/missions/[id]/classement/page.tsx`
   verifie la connexion et le type de mission, puis charge les vocabulaires
   autorises et le prochain numero.
2. Le composant React `src/components/ClassificationEntryForm.tsx` conserve
   les champs dans un etat local. Changer un parent vide les niveaux enfants,
   pour eviter de conserver une selection appartenant a une autre branche.
3. Le bouton envoie une requete POST a `/api/classification-records`.
   Les validations de la collection restent la reference, y compris lorsqu'un
   utilisateur contourne les controles du navigateur.
4. Uniquement apres une reponse reussie, copier l'etat, remplacer le numero
   par celui retourne + 1 et vider les deux annees. Une erreur laisse l'etat intact.

Le champ Payload de type `ui` `classificationInventory` permet d'afficher
l'inventaire dans le formulaire de mission. Il réutilise le même tableau que
le suivi de mission. La requête sélectionne les fiches par identifiant de
mission, avec les droits de la personne connectée. Après avoir référencé le
composant dans la collection `Missions`, lancer `pnpm generate:importmap`.

Pour verifier ce parcours seul, executer `pnpm test:e2e --grep "chains records"`.
Le scenario cree deux fiches dans la base de test, controle les annees vides,
la reprise des autres valeurs et simule une erreur avant de reessayer.
Il controle ensuite la recherche de mission et son compteur de fiches.

Dans le tableau de bord, l'onglet Missions recherche le client, l'intitule,
le contact, le lieu ou le libelle du type de mission. Un filtre par type peut
etre combine avec la recherche. Le tableau affiche le client, le type,
la date de creation et, pour le classement, le nombre reel de fiches.
Ce nombre n'est pas deduit du prochain numero : une mission commencant a 40
avec deux fiches en affiche bien deux, pas quarante et une.

## Imprimer les etiquettes des boites

Dans la mission, la zone « Fiches de classement » propose « Imprimer les
etiquettes ». Elle produit un PDF calibre pour le format **Avery L7165** :
une feuille A4 de huit etiquettes, en deux colonnes et quatre lignes
(99,1 x 67,7 mm). Ce format est aussi disponible dans les modeles Word et
chez plusieurs fabricants compatibles.

Laisser « De la fiche » et « A la fiche » vides imprime toutes les fiches de
la mission. Pour reimprimer une partie, saisir les deux bornes incluses, par
exemple 103 et 144. Le PDF ne contient alors que les fiches dont le numero est
compris entre 103 et 144, avec huit emplacements par feuille.

Ouvrir le PDF et imprimer en A4, a taille reelle (100 %). Faire un premier essai
sur papier ordinaire et le superposer a une feuille d'etiquettes a contre-jour.
Pour une autre planche A4 de deux colonnes et quatre lignes, ouvrir
« Dimensions de la planche ». Saisir la largeur et la hauteur des etiquettes,
les marges gauche et haute, puis les ecarts entre les etiquettes, en millimetres.
Les descriptions longues sont abregees sur l'etiquette.

Le formulaire transmet la plage et le gabarit au serveur. Celui-ci valide que
la grille tient sur la feuille, puis lit les fiches de la mission dans l'ordre
de leurs numeros. Le generateur convertit les millimetres en points PDF et
place chaque etiquette a sa position sur une page A4.

Les fiches restent modifiables et supprimables par les utilisateurs connectes.
**Exporter la liste au format Word** télécharge l’inventaire complet de
la mission. Le document comprend un sommaire, une page par titre de série
et les descriptions et dates par sous-série. Il utilise l’ordre automatique
du classement et affiche les cotes attribuées. Si une cote manque ou ne
correspond plus au tri, réordonner les fiches et vérifier les changements
proposés avant de télécharger le document. Word permet
d’actualiser les numéros de page du sommaire.

## Installation et tests

Sur une installation existante, arreter le serveur puis executer :

```powershell
pnpm upgrade:classification
pnpm upgrade:classification-hierarchy
pnpm upgrade:classification-schemes
pnpm upgrade:classification-codes
pnpm upgrade:classification-dates
pnpm upgrade:mission-labels
pnpm generate:types
pnpm generate:importmap
pnpm test:unit
pnpm test:int
pnpm test:e2e
pnpm build
pnpm start
```

La reprise cree une sauvegarde SQLite avant d'ajouter les tables. Elle peut
etre relancee sans remettre a 1 les compteurs deja modifies. Sur une installation
neuve, Payload cree directement le schema.

La migration de la hiérarchie met à niveau les anciennes installations. Celle des plans sauvegarde la base, rattache les termes existants à W et copie dans Cadre 1926 les séries et sous-séries déjà utilisées par des fiches de ce plan. Les anciens niveaux 3 et 4 restent consultables sur les fiches concernées.

Pour charger un plan 1926 depuis un guide Word, fournir son chemin à la
commande de mise à niveau après avoir arrêté l’application.

```powershell
pnpm upgrade:classification-objects "C:\exemples\Guide 1926.docx"
```

Dans le guide d’exercice, écrire par exemple « Série X – Fonds exemple »
puis « Sous-Série 2X – Dossiers publics ». L’en-tête « Sous-Série X –
Registres divers » crée une sous-série rattachée à X avec un code propre
vide à la création. Une série peut être suivie directement de la suivante.
Sous un en-tête, ajouter des puces Word dans l’ordre souhaité. Chaque puce
devient un objet du dernier en-tête et reçoit une position utilisable pour
le tri. Les paragraphes ordinaires servent aux notes du guide. L’import
se déroule dans une transaction, réutilise les termes et objets de même
libellé et préserve leurs identifiants. Un conflit de code annule l’import.

Dans Payload, le champ calculé `displayLabel` sert de titre dans les
sélecteurs. Le code est unique par plan et par parent. Les étiquettes
lisent les codes des termes, ce qui économise de la place sur le PDF.
Le bouton de mise à jour Windows signale cette évolution de schéma.
Appliquer la commande ci-dessus et recompiler avant de relancer.

Les tests vérifient les deux plans, le refus d’un troisième niveau, la conservation des données pendant la migration et les deux destinations après la création d’un terme. Pour les parcours navigateur, exécuter `pnpm test:e2e --grep "classification record|chains records"`.
