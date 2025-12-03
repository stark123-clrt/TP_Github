# TP2 – Création et résolution d’un conflit de merge avec Git

Ce TP explique comment provoquer volontairement un conflit Git, l’observer et le résoudre dans un dépôt existant.

## Étapes du TP2

1. **Vérifier l’état du dépôt**
   - Utiliser `git status` pour s’assurer que le dépôt est propre.
   - Si des modifications sont présentes, les committer ou utiliser `git stash` pour les mettre de côté.

2. **Créer la première branche `conflit-a`**
   - `git checkout -b conflit-a`
   - Modifier le fichier `code.py` (exemple : `print("Version A du code")`).
   - Committer la modification :
     ```bash
     git add code.py
     git commit -m "Modification version A"
     ```

3. **Retourner sur la branche principale `main`**
   - `git checkout main`

4. **Créer la deuxième branche `conflit-b`**
   - `git checkout -b conflit-b`
   - Modifier le fichier `code.py` différemment (exemple : `print("Version B du code")`).
   - Committer la modification :
     ```bash
     git add code.py
     git commit -m "Modification version B"
     ```

5. **Fusionner la branche `conflit-a` dans `main`**
   - `git checkout main`
   - `git merge conflit-a`
   - La fusion fonctionne sans conflit.

6. **Fusionner la branche `conflit-b` dans `main`**
   - `git merge conflit-b`
   - Un conflit apparaît dans `code.py`.

7. **Observer le conflit**
   - Ouvrir `code.py` pour voir les marqueurs de conflit :
     ```
     <<<<<<< HEAD
     print("Version A du code")
     =======
     print("Version B du code")
     >>>>>>> conflit-b
     ```

8. **Résoudre le conflit**
   - Choisir une version finale (exemple : `print("Version finale du code après résolution du conflit")`).
   - Enregistrer le fichier, puis :
     ```bash
     git add code.py
     git commit -m "Résolution du conflit entre conflit-a et conflit-b"
     git push origin main
     ```

## Résultat

Le conflit est résolu et la version finale du fichier est présente sur la branche principale.
