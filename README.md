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