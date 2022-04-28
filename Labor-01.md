# Labor 1

## Ismerkedés a példa-projekttel
1. Töltsük le a projektet és nyissuk meg a Visual Studio 2022 segítségével.

2. Fordítsuk le, majd futtassuk a projektet. Próbálgassuk, hogy van-e benne hiba.

6. Keressük meg az .exe-t, mert az a kész termékünk.

> A Visual Studio-ban a `projekt`-en jobb klikkelve a menüben ki tudjuk választani a `Open Folder in File Explorer` elemet. Ez megmutatja, hogy hol van a projektünk.

## A projekt verziókezelése

### Repository a Github-on

7. Hozzunk létre a Github-on repository-t valami idevágó névvel, pl.: __IT-Automation__

    1. A láthatósága mindegy, hiszen csak a Githubbal fogjuk megosztani
    
    2. Ha bejelöljük, hogy hozzon létre egy Readme.md fájt, akkor automatikusan a `main` branch lesz a default, ami megkönnyíti a későbbi munkát.
    
    2. A .gitignore template-nél érdemes kiválasztani a _**VisualStudio**_-ot
    
    4. Az alul lévő _Create Repository_ gombbal fejezzük be a folyamatot.

        <img src="res/git_setup.png" alt="git_setup" style="width:70%;"/>

### A repository klónozása

> Akit zavar a UI, használhatja a Git Bash-t is. 
> A Powershell vagy a sima CMD azért nem szerencsés, mert az authentikációnál nem mindig partnerek.

8. Klónozzuk le az újonnan létrehozott repository-nkat a laborgépre a Git GUI segítségével

    1. Először is szerezzük meg a megfelelő url-t, a **<>Code** fülön megnyomva a zöld _Code_ gombot a lenyíló menüben ki tudjuk másolni a vágólapra az url-t.

        <img src="res/git_clone.png" alt="git_setup" style="width:50%;"/>

    2.  Ezután nyissuk meg a Git GUI-t majd az megjelenő ablakban válasszuk ki a _Clone Existing Repository_-t.

        <img src="res/git_gui_clone.png" alt="git_setup" style="width:50%;"/>

    3. A `Source Location`-nek állítsuk be az imént kimásolt url-t. A `Target Location`-nek pedig a `C:\Work\IT-Automation`-t. Majd kattintsunk a `Clone`-ra.

9. Másoljuk bele a megjavított projektet az imént létrehozott `IT-Automation` mappába

> A Visual Studio-ban a `projekt`-en jobb klikkelve a menüben ki tudjuk választani a `Open Folder in File Explorer` elemet. Ez megmutatja, hogy hol van a projektünk.

10. `stage`-eljük a változtatásokat

    <img src="res/git_gui_stage.png" alt="git_setup" style="width:50%;"/>

11. Ezután `commit`-oljuk valami értelmes üzenetettel.

    <img src="res/git_gui_commit.png" alt="git_setup" style="width:50%;"/>

12.  Majd `push`-oljuk a `remote/master` branch-re. A Mind a kétszer kattintsunk a `Push` gombra.

13. A felugró ablakban adjuk meg a Github felhasználónevünket majd a `Personal Access Token`-ünket jelszó helyett.

## Github authentication

A Github meglehetősen komolyan veszi az autentikációt, így előfordulhat, hogy nem fogja hagyni a `push`-t.

Ebben az esetben a `Git Bash`, illetve a `Git GUI` megjelenít egy ablakot, ahová be tudjuk írni a felhasználónevünket és a jelszavunkat.

Ez azonban nem fog működni. A jelszó helyett ugyanis egy `Personal Access Token`-re van szükségünk, amit ezen a linken lehet generáltatni https://github.com/settings/tokens.

<img src="res/github_pac.png" alt="git_setup" style="width:80%;"/>

> El lehet is lehet ide navigálni a jobb felső sarokban lévő avatarunkra kattintva, majd itt a `Settings`-et kiválasztva a megjelenő oldal bal sávjának alján a `<> Developer settings`-re kattintva. 

1. Válasszuk ki itt a `Generate new token` feliratú gombot

2. A megjelenő oldalon adjunk valami "nevet" a tokenünknek és állítsuk be a `scope`-ot, hogy minden `repo` műveletet végre lehessen vele hajtani.

<img src="res/github_new_pac.png" alt="git_setup" style="width:80%;"/>

3. Az oldal alján pedig kattintsunk a zöld `Generate token` gombra.

4. Megjelenő oldalon másoljuk ki a generált tokent egy biztos helyre (pl egy .txt-be), mert később már nem tudjuk elolvasni.

<img src="res/github_save_pac.png" alt="git_setup" style="width:80%;"/>

Most már meg tudjuk adni jelszó helyett a tokenünket.

## Github actions használata

Hozzunk létre egy Actions workflow-t a main-en, ami push esetén lefordítja az alkalmazást és csinál belőle egy product-ot.

## 

3. Adjunk hozzá egy teszt projektet. TODO 

4. Adjunk hozzá egy új tesztesetet. TODO

5. Futtassuk le a teszteket és javítsuk ki a kódot

