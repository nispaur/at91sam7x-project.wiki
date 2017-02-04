
Guide de démarrage rapide
=========================

# Téléchargement

1. Télécharger la dernière version depuis [Moodle][moodle] ou [la page de release sur github][latestrelease]
2. Décompresser le projet 
3. Normalement le projet devrait avoir l'aborescence suivante:

```
.
├── Makefile
├── README.md
├── at91sam7x256-ram.ld
├── dashboard.gdbinit
├── gdbinit.d
│   ├── armdebug
│   ├── macros
│   └── piomodule.py
├── olimex
│   ├── AT91SAM7X256.h
│   ├── bits.h
│   └── chip.h
├── openocd
│   └── sam7x256.cfg
├── openocd.cfg
├── openocd.log
├── src
│   └── README.md
└── sys
    ├── board.h
    ├── carte.inc
    ├── debug
    │   ├── adc.c
    │   ├── aic.c
    │   ├── can.c
    │   ├── dbgu.c
    │   ├── emac.c
    │   ├── pio.c
    │   ├── pit.c
    │   ├── pmc.c
    │   ├── pwm.c
    │   ├── rtt.c
    │   ├── spi.c
    │   ├── ssc.c
    │   ├── timer.c
    │   ├── twi.c
    │   ├── usart.c
    │   └── wdt.c
    ├── irqHandler.S
    ├── lowlevel.c
    └── reset.S
```


# Utilisation
Placer dans le dossier `src/` les sources du programme (fichiers *.c ou .S).

> **Note:**
>  Votre programme doit **toujours** contenir une fonction principale `_main`. 
>  Pour changer le nom de la fonction principale, éditer le branch final de fonction `_start` dans [`sys/reset.S`][reset] :

```asm
 _start:
    ; [...]
    str   r0, [r12, #AIC_ICCR]
    str   r0, [r12, #AIC_EOICR]
    
    ; Demasquer les interruptions
    mrs   r1, CPSR
    bic   r1, r1, #0x80
    msr   CPSR, r1
    
    ; Branchement vers la fonction principale (éditer ici)
    b     _main 
```

# Compilation

## Sources assembleur ARM (.S)

Par défaut, le Makefile compile et link toutes les sources assembleur (fichiers .S) présentes dans src/. Pour changer ce comportement, modifier les variables `ASRCARM` du [`Makefile`][makefile]:

```Makefile
# Fichier reset.S, indispensable au démarrage de la carte
ASRCARM = sys/reset.S

# Compile automatiquement tous les fichiers .S présents dans src/ (commenté ici)
# ASRCARM += $(wildcard src/*.S)

# Selection manuelle, ici uniquement src/{fileX,fileY,fileZ}.c
ASRCARM += $(addprefix src/, fileX.c fileY.c fileZ.c)
```

## Sources C

Idem, en éditant la variable `SRC` du [`Makefile`][makefile]:

```Makefile
# Compile automatiquement tous les fichiers .c dans src/
# SRC += $(wildcard src/*.c) 

# Selection manuelle, compile uniquement src/{fileX,fileY,fileZ}.c
SRC += $(addprefix src/, fileX.c fileY.c fileZ.c)
```

Une fois le [`Makefile`][makefile] configuré, produire l'executable avec la commande 
    
    make

> Pour plus d'informations concernant la compilation et l'execution du programme, consulter le manuel utilisateur de GDB Dashboard et les autres pages du wiki.

[Moodle]: https://moodle.univ-tlse3.fr/
[latestrelease]: https://github.com/nispaur/at91sam7x-project/releases/latest
[reset]: ../sys/reset.S
[makefile]: ../Makefile
