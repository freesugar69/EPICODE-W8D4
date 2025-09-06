# Guida Operativa GameShell

Questa guida documenta i livelli completati nel gioco GameShell, un gioco per imparare i comandi Linux. Ogni livello include l'obiettivo della missione e i passi eseguiti per completarla.

## Missione 1: Raggiungere la cima della torre principale del castello
**Obiettivo:** Vai alla cima della torre principale del castello.

**Passi:**
1. `pwd` - Mostra la directory corrente (/home/kali/Desktop/gameshell.1/World)
2. `ls` - Elenca le directory: Castle Forest Garden Mountain Stall
3. `cd /home/kali/Desktop/gameshell.1/World/Castle/Main_tower/First_floor/Second_floor/Top_of_the_tower` - Naviga alla cima della torre
4. `gsh check` - Verifica il completamento della missione

## Missione 2: Andare nella cantina del castello
**Obiettivo:** Vai nella cantina del castello. Obiettivo secondario: Capire la differenza tra `cd -` e `cd ..`.

**Passi:**
1. `ls` - Elenca le directory dalla posizione corrente
2. `cd` - Torna alla directory iniziale
3. `ls` - Elenca: Castle Forest Garden Mountain Stall
4. `cd Castle` - Entra nel castello
5. `ls` - Elenca: Cellar Great_hall Main_building Main_tower Observatory
6. `cd Cellar` - Entra nella cantina
7. `gsh check` - Verifica il completamento

## Missione 3: Tornare al punto di partenza e andare nella sala del trono con due comandi
**Obiettivo:** Torna al punto di partenza e vai nella sala del trono usando solo due comandi.

**Passi:**
1. `cd` - Torna al punto di partenza
2. `cd /home/kali/Desktop/gameshell.1/World/Castle/Main_building/Throne_room` - Vai direttamente alla sala del trono
3. `gsh check` - Verifica il completamento

## Missione 4: Costruire una capanna nella foresta e un baule al suo interno
**Obiettivo:** Costruisci una "Hut" nella foresta e poi un "Chest" nella capanna.

**Passi:**
1. `ls` - Elenca: Kings_quarter
2. `cd` - Torna al punto di partenza
3. `ls` - Elenca: Castle Forest Garden Mountain Stall
4. `cd Forest` - Entra nella foresta
5. `mkdir Hut` - Crea la directory Hut
6. `cd Hut` - Entra nella Hut
7. `mkdir Chest` - Crea la directory Chest
8. `gsh check` - Verifica il completamento

## Missione 5: Eliminare tutti i ragni nella cantina, lasciando i pipistrelli
**Obiettivo:** Torna nella cantina ed elimina tutti i ragni. Lascia i pipistrelli soli: appaiono sullo stemma del castello e si dice che portino fortuna.

**Passi:**
1. `cd` - Torna al punto di partenza
2. `ls` - Elenca: Castle Forest Garden Mountain Stall
3. `cd /home/kali/Desktop/gameshell.1/World/Castle/Cellar` - Vai alla cantina
4. `ls` - Elenca: barrel_of_apples bat_1 bat_2 spider_1 spider_2 spider_3
5. `rm spider_1 && rm spider_2 && rm spider_3` - Elimina i ragni
6. `ls` - Verifica: barrel_of_apples bat_1 bat_2
7. `gsh check` - Verifica il completamento

## Missione 6: Raccogliere tutte le monete nel giardino e metterle nel baule
**Obiettivo:** Raccogli tutte le monete che trovi nel giardino davanti al castello e mettile nel tuo baule nella capanna nella foresta.

**Passi:**
1. `cd /home/kali/Desktop/gameshell.1/World/Garden` - Vai al giardino
2. `ls` - Elenca: coin_1 coin_2 coin_3 Flower_garden Maze Shed
3. `mv coin_1 coin_2 coin_3 /home/kali/Desktop/gameshell.1/World/Forest/Hut/Chest` - Sposta le monete nel baule
4. `gsh check` - Verifica il completamento

## Missione 7: Raccogliere tutte le monete nascoste nel giardino
**Obiettivo:** Raccogli tutte le monete nascoste nel giardino davanti al castello e mettile nel tuo baule (nella capanna nella foresta). Obiettivo secondario: Impara ad usare il tasto "Tab" per andare più veloce.

**Passi:**
1. `ls -A` - Elenca tutti i file, inclusi quelli nascosti: .20481_coin_3 .43595_coin_1 .44572_coin_2 Flower_garden Maze Shed
2. `mv .20481_coin_3 .43595_coin_1 .44572_coin_2 /home/kali/Desktop/gameshell.1/World/Forest/Hut/Chest` - Sposta le monete nascoste nel baule
3. `gsh check` - Verifica il completamento

## Missione 8: Eliminare tutti i ragni nella cantina usando pattern
**Obiettivo:** Elimina tutti i ragni che strisciano nella cantina. Di nuovo, non disturbare i pipistrelli.

**Passi:**
1. `cd /home/kali/Desktop/gameshell.1/World/Castle/Cellar` - Vai alla cantina
2. `ls` - Elenca numerosi file spider e bat
3. `ls -A` - Conferma la lista
4. `rm *spider*` - Elimina tutti i file contenenti "spider" usando wildcard
5. `ls -A` - Verifica: solo pipistrelli e barrel_of_apples
6. `gsh check` - Verifica il completamento

## Missione 9: Eliminare i ragni nascosti nella cantina
**Obiettivo:** I ragni si sono fatti furbi: hanno trovato un modo per nascondersi. Elimina tutti i ragni che si nascondono nella cantina senza disturbare i pipistrelli.

**Passi:**
1. `ls -A` - Elenca tutti i file, inclusi nascosti: numerosi .spider e bat
2. `rm .*spider*` - Elimina tutti i file nascosti contenenti "spider"
3. `ls -A` - Verifica: solo pipistrelli e barrel_of_apples
4. `gsh check` - Verifica il completamento

## Missione 10: Copiare gli stendardi nella sala grande nel baule
**Obiettivo:** Ti sei preso una cotta per i quattro stendardi nella sala grande del castello. Poiché rubarli non passerebbe inosservato, metti una copia (stesso nome, stesso contenuto) di ciascuno nel tuo baule.

**Passi:**
1. `cd /home/kali/Desktop/gameshell.1/World/Castle/Great_hall` - Vai alla sala grande
2. `ls` - Elenca: 31572_decorative_shield 53884_stag_head 64289_suit_of_armour standard_1 standard_2 standard_3 standard_4
3. `cp standard_1 /home/kali/Desktop/gameshell.1/World/Forest/Hut/Chest` - Copia standard_1
4. `cp standard_2 /home/kali/Desktop/gameshell.1/World/Forest/Hut/Chest` - Copia standard_2
5. `cp standard_3 /home/kali/Desktop/gameshell.1/World/Forest/Hut/Chest` - Copia standard_3
6. `cp standard_4 /home/kali/Desktop/gameshell.1/World/Forest/Hut/Chest` - Copia standard_4
7. `gsh check` - Verifica il completamento

## Note Generali
- Comandi utili appresi: cd, ls, pwd, mkdir, rm, mv, cp, gsh goal, gsh check, wildcards (*, ?), file nascosti (ls -A)
