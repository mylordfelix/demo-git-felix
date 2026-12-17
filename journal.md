\# Journal – TP 04 : Maîtriser les fusions



\## Étape 3 – Ma prédiction

14h40 : Avant de lancer le merge, je pense que Git ne va pas créer de commit de fusion. Depuis que j'ai créé feature-a, je n'ai rien fait sur main, donc il n'y a rien à « mélanger ».



Ce que montre git lg après la fusion :

\* 83b0c06 (HEAD -> main, feature-a) Ajoute une ligne sur feature-a

\* 9b14f70 Ajoute fichier.txt



Prédiction confirmée : Git a affiché « Fast-forward » et l'historique est resté en ligne droite.



\## Étape 4 – Pourquoi pas de commit de fusion ?

Comme main n'avait aucun nouveau commit de son côté, Git n'avait rien à fusionner : il a juste fait avancer main jusqu'au dernier commit de feature-a. D'ailleurs, dans le git lg, main et feature-a pointent sur le même commit.



\## Étape 6 – Combien de parents ?

Cette fois, le commit de fusion a bien 2 parents. Je l'ai vérifié avec git cat-file -p HEAD, qui affiche deux lignes « parent » :

\- 42393c8 : le dernier commit de main

\- e7c7d6f : le dernier commit de feature-b



C'est logique : les deux branches avaient chacune avancé de leur côté, donc Git ne pouvait plus simplement déplacer main. Il a dû créer un commit qui relie les deux.



\## Étape 7 – Mon graphe après la fusion --no-ff

\*   6eeceec (HEAD -> main) Merge branch 'feature-b'

|\\

| \* e7c7d6f (feature-b) Un commit sur feature-b

\* | 42393c8 Un commit sur main, sur un autre fichier

|/

\* 83b0c06 (feature-a) Ajoute une ligne sur feature-a

\* 9b14f70 Ajoute fichier.txt



J'obtiens bien la forme attendue. En lisant de bas en haut, feature-b part de main au niveau du |/, chaque branche a son propre commit, puis les deux se rejoignent dans le commit de fusion au niveau du |\\.

\## Étape 9 – Le conflit

Message exact de Git :

CONFLICT (content): Merge conflict in fichier.txt



Contenu de fichier.txt pendant le conflit :

<<<<<<< HEAD

version main

=======

version C

>>>>>>> feature-c

ligne 2

ligne 3

ligne 4

travail B



\## Étape 10 – Résolution

J'ai voulu commiter sans faire git add, et Git a refusé :

error: Committing is not possible because you have unmerged files.

fatal: Exiting because of an unresolved conflict.



Le fichier apparaît avec un « U » (unmerged). En fait, git add sert à dire à Git « ce conflit est réglé ». Tant que je ne l'ai pas fait, la fusion reste bloquée.



La commande qui termine la fusion : git commit (ou git merge --continue, qui fait la même chose).

\## Étape 11 – Le graphe final

\*   2a084df (HEAD -> main) Merge branch 'feature-c'

|\\

| \* ac01882 (feature-c) Modifie la ligne 1 sur feature-c

\* | 2fde2a3 Modifie la ligne 1 sur main

|/

\*   6eeceec Merge branch 'feature-b'

|\\

| \* e7c7d6f (feature-b) Un commit sur feature-b

\* | 42393c8 Un commit sur main, sur un autre fichier

|/

\* 83b0c06 (feature-a) Ajoute une ligne sur feature-a

\* 9b14f70 Ajoute fichier.txt



Le commit de fusion 2a084df a deux parents : 2fde2a3 (main) et ac01882 (feature-c). On voit aussi l'avance rapide en bas, où l'historique reste en ligne droite.

# TP 05

## Étape 3
- Prédiction : je lirai [origin/main] entre crochets. Ça désigne la branche main du dépôt GitHub (origin), que mon main local suit depuis le push -u.

PS C:\Users\babou\Documents\demo-git-felix> git remote -v
origin  https://github.com/mylordfelix/demo-git-felix.git (fetch)
origin  https://github.com/mylordfelix/demo-git-felix.git (push)

PS C:\Users\babou\Documents\demo-git-felix> git branch -vv
  feature-a 83b0c06 Ajoute une ligne sur feature-a
  feature-b e7c7d6f Un commit sur feature-b
  feature-c ac01882 Modifie la ligne 1 sur feature-c
* main      603d203 [origin/main] Ajoute le journal du TP

## Étape 7
- Prédiction (14h02) : je pense que ce sera une avance rapide. Depuis mon dernier push, je n'ai rien commité en local, et seul GitHub a avancé. Git va donc juste déplacer main sur le nouveau commit. (14h03)
PS C:\Users\babou\Documents\demo-git-felix> git pull
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.01 KiB | 114.00 KiB/s, done.
From https://github.com/mylordfelix/demo-git-felix
   7051b31..4133a94  main       -> origin/main
Updating 7051b31..4133a94
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
- Résultat : Fast-forward, prédiction confirmée.

Sortie de git pull :
From https://github.com/mylordfelix/demo-git-felix
   7051b31..4133a94  main       -> origin/main
Updating 7051b31..4133a94
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)

- Résultat : Fast-forward, prédiction confirmée.

## Étape 8
- Prédiction : après git fetch, le nouveau commit sera sur origin/main mais pas encore sur main. Fetch télécharge les commits sans les fusionner dans ma branche.

git log --oneline --all --graph (haut du graphe) :
* 2461e8e (origin/main, origin/HEAD) Update README.md
* 4133a94 (HEAD -> main) Update README.md
* 7051b31 Ajoute le README

- Prédiction confirmée : le commit est arrivé sur origin/main, mais main n'a pas bougé. Il faut un pull (ou un merge) pour l'intégrer.