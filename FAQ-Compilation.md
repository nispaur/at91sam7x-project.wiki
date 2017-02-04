# `make` a échoué

## Link error

Erreur typique du style:
```
Linking: main.elf
sys/reset.o: In function `rstloop':
/Users/nispaur/wdir/at91sam7x-project/sys/reset.S:162: undefined reference to `_main'
collect2: error: ld returned 1 exit status
make: *** [main.elf] Error 1
``` 

Problème: le linker ne trouve pas la fonction `_main` appelée par la routine `rstloop` [`reset.S:162`](src/reset.S) dans les objets à link au programme.

Cause: 
* Fonction demandée manquante (ici, reset appelle la procédure **_main** qui n'existe pas == erreur)

Solution:
* Votre programme doit **toujours** contenir une fonction principale `_main:`
* Pour changer le nom de la fonction principale, éditer le branch final de fonction `_start` dans [`reset.S:162`](../src/reset.S) :

> **Note:**
> Voir la page wiki sur le Makefile et le fichier `src/README.md` pour plus d'informations.
