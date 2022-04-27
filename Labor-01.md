# Labor 1

## Ismerkedés a példa-projekttel
1. Töltsük le a projektet és nyissuk meg a Visual Studio 2022 segítségével.

2. Fordítsuk, majd futtassuk a projektet. Próbálgassuk, hogy van-e benne hiba.

3. Adjunk hozzá egy teszt projektet. TODO 

4. Adjunk hozzá egy új tesztesetet. TODO

5. Futtassuk le a teszteket és javítsuk ki a kódot

6. Keressük meg az .exe-t, mert az a kész termékünk

7. Hozzunk létre a Github-on repository-t valami idevágó névvel, pl.: __IT-Automation__

    1. A láthatósága mindegy, hiszen csak a Githubbal fogjuk megosztani
    
    2. Ha bejelöljük, hogy hozzon létre egy Readme.md fájt, akkor automatikusan a `main` branch lesz a default, ami megkönnyíti a későbbi munkát.
    
    2. A .gitignore template-nél érdemes kiválasztani a _**VisualStudio**_-ot
    
    4. Az alul lévő _Create Repository_ gombbal fejezzük be a folyamatot.

        <img src="res/git_setup.png" alt="git_setup" style="width:70%;"/>

8. Klónozzuk le az újonnan létrehozott repository-nkat a laborgépre a Git GUI segítségével

    1. Először is szerezzük meg a megfelelő url-t, a **<>Code** fülön megnyomva a zöld _Code_ gombot a lenyíló menüben ki tudjuk másolni a vágólapra az url-t.

        <img src="res/git_clone.png" alt="git_setup" style="width:50%;"/>

    2.  Ezután nyissuk meg a Git GUI-t majd az megjelenő ablakban válasszuk ki a _Clone Existing Repository_-t.

        <img src="res/git_gui_clone.png" alt="git_setup" style="width:50%;"/>

    3. A `Source Location`-nek állítsuk be az imént kimásolt url-t. A `Target Location`-nek pedig a `C:\Work\IT-Automation`-t. Majd kattintsunk a `Clone`-ra.



> Akit zavar a UI, használhatja a Git Bash-t is. 
> A Powershell vagy a sima CMD azért nem szerencsés, mert az authentikációnál nem mindig partnerek.

Másoljuk bele a projektet és push-soljuk
(Itt meg lehet kérdezni, hogy az exe-vel akkor mi lesz? Nem fejlesztő sapkában vagyunk, hanem a terméket kell odaadni.)

Hozzunk létre egy Actions workflow-t a main-en, ami push esetén lefordítja az alkalmazást, lefuttatja teszteket, és csinál belőle egy product-ot.