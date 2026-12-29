# kit25-git
Giti harjutus, k2surea kohandamine ja Docker Desktop

## Ajalugu

```text
* c938da6 Lisan Avatari ja Titanicu
* e9f15a9 Lisan uue filmi
* fb8c3aa Muudan pealkirja rebase harus
* 24ba9f7 Uuendan pealkirja main harus
*   01680e5 Lahendan filmide pealkirja merge konflikti
|\  
| * 171a37c Muudan filmide pealkirja harus
* | ba54992 Muudan filmide pealkirja main harus
|/  
* 407ce3f Taiendan filmide nimekirja
* 2e9270d Lisan filmide nimekirja
* 261547b Esimene commit
```

Merge'i puhul on Giti ajaloo graafis näha harude lahknemine ja taasühinemine eraldi merge commit'i kaudu. Rebase'i puhul paigutatakse haru commit'id main haru viimase commit'i järele, mistõttu jääb ajalugu sirgjoonelisemaks ja eraldi merge commit'i ei teki. Käsk git reflog näitab kohaliku Giti viidete muutumise ajalugu, sealhulgas commit'e, harude vahetamist, merge'i ja rebase'i toiminguid.

## Terminal

### Starship ja FiraCode Nerd Font

Paigaldasin Starshipi ning seadistasin selle Bashis automaatselt käivituma. Starship muudab terminali informatiivsemaks, kuvades aktiivse kausta ja Giti haru nime.

Paigaldasin FiraCode Nerd Font Mono fondi ning seadistasin selle terminalis ja Visual Studio Codes. VS Codes aktiveerisin ka ligatuurid.

### Proovitud käsurea tööriistad

- **eza** – võimaldab kuvada faile ja kaustu koos värvide, ikoonide, Giti oleku ning puuvaatega.
- **bat** – kuvab faili sisu koos reanumbrite ja süntaksi esiletõstmisega.

Minu jaoks oli kõige kasulikum eza, sest see muudab failide ja kaustade vaatamise mugavamaks ning annab nende kohta parema visuaalse ülevaate. Samuti meeldis mulle bat, kuna reanumbrid ja värviline esiletõstmine muudavad failide lugemise lihtsamaks.

### .bashrc seadistus

```bash
eval "$(starship init bash)"
alias ls='eza --icons'
alias bcat='bat --paging=never'
```

### Mis on Nerd Font ja ligatuur?

Nerd Font on programmeerimisfont, millele on lisatud erinevaid ikoone ja sümboleid. Tänu sellele saab terminalis kuvada näiteks Giti harude ja failitüüpide ikoone.

Ligatuur ühendab mitu järjestikust märki visuaalselt üheks sümboliks. Näiteks `!=` kuvatakse kujul ≠ ja `->` noole kujul. Faili tegelik sisu seejuures ei muutu.

### Terminali kuvatõmmis

![Kohandatud terminal](terminal.png)