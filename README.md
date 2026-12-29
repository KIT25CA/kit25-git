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

## Ökosüsteem

### GitHub CLI

Kasutasin GitHub CLI tööriista oma repositooriumi haldamiseks käsurealt. Lõin issue, uue haru ja commit'i ning Pull Request'i filmide nimekirja täiendamiseks.

- [Issue #1](https://github.com/KIT25CA/kit25-git/issues/1)
- [Pull Request #2](https://github.com/KIT25CA/kit25-git/pull/2)

### GitHubi alternatiivid

| Platvorm | Kirjeldus | Self-hosted |
|---|---|---|
| GitLab | DevOps-platvorm, mis sisaldab Giti, CI/CD ja turvalisuse tööriistu. | Jah |
| Gitea | Kerge ja avatud lähtekoodiga Giti platvorm, mis vajab vähe serveriressursse. | Jah |
| Codeberg | Mittetulunduslik Giti majutusteenus, mis põhineb Forgejo tarkvaral. | Codebergi ennast mitte, kuid Forgejo tarkvara saab ise paigaldada. |
| Bitbucket | Atlassiani Giti platvorm, mis integreerub hästi Jira ja teiste Atlassiani tööriistadega. | Jah, Bitbucket Data Center |

GitLab erineb GitHubist selle poolest, et pakub terviklikku DevOps-keskkonda koos integreeritud CI/CD tööriistadega. Gitea on aga lihtsam ja väiksema ressursivajadusega lahendus, mida saab paigaldada oma serverisse.

Ettevõte võib eelistada self-hosted lahendust, sest see annab suurema kontrolli andmete, kasutajaõiguste ja turvalisuse üle. Samuti võimaldab see hoida konfidentsiaalseid andmeid ettevõtte sisevõrgus. Sellise lahenduse puhul vastutab ettevõte ise serveri hoolduse, uuendamise ja varundamise eest.

**Kasutatud allikad:**

- [GitLab](https://about.gitlab.com/)
- [Gitea](https://about.gitea.com/)
- [Codeberg](https://codeberg.org/)
- [Bitbucket](https://bitbucket.org/)
- [Git Hosting](https://git-scm.com/tools/hosting)

### Graafiline Giti klient

Proovisin Visual Studio Code'i Source Control paneeli ja selle Graph vaadet. Graafilises vaates sain jälgida commit'ide ajalugu, harude lahknemist ja ühendamist ning Pull Request'i ühendamist.

Minu arvates on graafiline klient Giti ajaloo ja failimuudatuste vaatamiseks mugavam kui käsurida, sest annab parema visuaalse ülevaate. Käsurida võimaldab aga Giti toiminguid täpsemalt juhtida.

## Docker

Docker Desktop oli minu arvutis juba paigaldatud. Kontrollisin WSL-i seadistust ning veendusin, et kasutusel on WSL 2. Uuendasin Docker Desktopi, kontrollisin Dockeri versiooni ning käivitasin testkonteineri.

### Dockeri versiooni kontrollimine

Käsk: `docker --version`

```text
Docker version 29.10.2, build 57d3ebd
```

### Testkonteineri käivitamine

Käsk: `docker run hello-world`

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
d5e71e642bf5: Download complete
Digest: sha256:8c1bdbe92e92a6c632bd8ece95b3547a40c7607df1e44fd91f649a030a4abdd1
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

Test õnnestus. Docker laadis Docker Hubist alla hello-world konteineripildi, lõi selle põhjal konteineri ning käivitas selle edukalt. Docker on valmis järgnevateks praktilisteks ülesanneteks.