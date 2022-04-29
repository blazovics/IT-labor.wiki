# Labor 1

## Ismerkedés a példa-projekttel
1. Töltsük le a projektet <a href=res/UltimateApp.zip>innen</a> és nyissuk meg a Visual Studio 2022 segítségével.

2. Fordítsuk le, majd futtassuk a projektet. Próbálgassuk, hogy van-e benne hiba.

6. Keressük meg az .exe-t, mert az a kész termékünk.

> A Visual Studio-ban a `projekt`-en jobb klikkelve a menüben ki tudjuk választani a `Open Folder in File Explorer` elemet. Ez megmutatja, hogy hol van a projektünk.

## A projekt verziókezelése

### Repository a Github-on

7. Hozzunk létre a Github-on repository-t valami idevágó névvel, pl.: __IT-Automation__

8. A láthatósága mindegy, hiszen csak a Githubbal fogjuk megosztani
    
9. Ha bejelöljük, hogy hozzon létre egy Readme.md fájt, akkor automatikusan a `main` branch lesz a default, ami megkönnyíti a későbbi munkát.
    
10. A .gitignore template-nél érdemes kiválasztani a _**VisualStudio**_-ot
    
11. Az alul lévő _Create Repository_ gombbal fejezzük be a folyamatot.

    <img src="res/git_setup.png" alt="git_setup" style="width:70%;"/>

### A repository klónozása

> Akit zavar a UI, használhatja a Git Bash-t is. 
> A Powershell vagy a sima CMD azért nem szerencsés, mert az authentikációnál nem mindig partnerek.

Klónozzuk le az újonnan létrehozott repository-nkat a laborgépre a Git GUI segítségével

12. Először is szerezzük meg a megfelelő url-t, a **<>Code** fülön megnyomva a zöld _Code_ gombot a lenyíló menüben ki tudjuk másolni a vágólapra az url-t.

    <img src="res/git_clone.png" alt="git_setup" style="width:50%;"/>

9.  Ezután nyissuk meg a Git GUI-t majd az megjelenő ablakban válasszuk ki a _Clone Existing Repository_-t.

    <img src="res/git_gui_clone.png" alt="git_setup" style="width:50%;"/>

10. A `Source Location`-nek állítsuk be az imént kimásolt url-t. A `Target Location`-nek pedig a `C:\Work\IT-Automation`-t. Majd kattintsunk a `Clone`-ra.

11. A megjelenő ablakban válasszuk a ki a felső menüsorból a `Branch` elemet és azon a belül a `Create..` funkciót.

12. Az új `local branch` neve legyen `main`

> Erre azért van szükség mert korábban minden _fő_ szálat a git-en master-nak hívnak. Ez is jött létre lokálisan a repository-hoz. Ezt a névkonvenciót ugyanakkor a git szeretné megváltoztatni, így a Github előre menekült és az ott létrehozott fő szálat már `main`-nek hívják. Viszont az a probléma, hogy csak akkor fogjuk tudni kényelmesen feltölteni a lokális fő szálat a távoli fő szálba, ha mindkettőt ugyanúgy hívják. Mivel a Githubon már létrehoztuk a main szálat létre kell hozni egy lokális branch-et is amit main-nek hívnak.

17. Másoljuk bele a megjavított projektet az imént létrehozott `IT-Automation` mappába. Annak a mappának a __tartalmát__ másoljuk át, ahol az `UptimateApp` projekt, illetve az `.sln` fájl van.

> A Visual Studio-ban a `projekt`-en jobb klikkelve a menüben ki tudjuk választani a `Open Folder in File Explorer` elemet. Ez megmutatja, hogy hol van a projektünk.

18. `stage`-eljük a változtatásokat

    <img src="res/git_gui_stage.png" alt="git_setup" style="width:50%;"/>

11. Ezután `commit`-oljuk valami értelmes üzenetettel.

    <img src="res/git_gui_commit.png" alt="git_setup" style="width:50%;"/>

12.  Majd `push`-oljuk a `remote/master` branch-re. A Mind a kétszer kattintsunk a `Push` gombra.

15. A felugró ablakban adjuk meg a Github felhasználónevünket majd a `Personal Access Token`-ünket jelszó helyett.

## Github authentication

A Github meglehetősen komolyan veszi az autentikációt, így előfordulhat, hogy nem fogja hagyni a `push`-t.

Ebben az esetben a `Git Bash`, illetve a `Git GUI` megjelenít egy ablakot, ahová be tudjuk írni a felhasználónevünket és a jelszavunkat.

Ez azonban nem fog működni. A jelszó helyett ugyanis egy `Personal Access Token`-re van szükségünk, amit ezen a linken lehet generáltatni https://github.com/settings/tokens.

<img src="res/github_pac.png" alt="git_setup" style="width:80%;"/>

> El lehet is lehet ide navigálni a jobb felső sarokban lévő avatarunkra kattintva, majd itt a `Settings`-et kiválasztva a megjelenő oldal bal sávjának alján a `<> Developer settings`-re kattintva. 

22. Válasszuk ki itt a `Generate new token` feliratú gombot

2. A megjelenő oldalon adjunk valami "nevet" a tokenünknek és állítsuk be a `scope`-ot, hogy minden `repo` műveletet végre lehessen vele hajtani.

<img src="res/github_new_pac.png" alt="git_setup" style="width:80%;"/>

24. Az oldal alján pedig kattintsunk a zöld `Generate token` gombra.

4. Megjelenő oldalon másoljuk ki a generált tokent egy biztos helyre (pl egy .txt-be), mert később már nem tudjuk elolvasni.

<img src="res/github_save_pac.png" alt="git_setup" style="width:80%;"/>

Most már meg tudjuk adni jelszó helyett a tokenünket.

## Github actions használata

Hozzunk létre a Githubon a repository-hoz egy Actions workflow-t a main-en, ami push esetén lefordítja az alkalmazást és csinál belőle egy product-ot.

26. Váltsunk a repository-nkon belül az `Actions` tab-ra és azon belül válasszuk ki a `.NET` Github action-t a hozzá tartozó `Configure˙ gomb megnyomásával. 

<img src="res/github_workflow.png" alt="git_setup" style="width:100%;"/>

27. A workflow nevét hagyjuk meg `dotnet.yml`-nek, majd kattintsunk a zöld `Start commit` majd a `Commit new file` gombra.

<img src="res/github_create_workflow.png" alt="git_setup" style="width:100%;"/>

> Most ha átváltunk a megint az `Actions` tab-ra, akkor látjuk, hogy már van egy `.NET workflown`-k, ami le is futott.

<img src="res/github_workflow_status.png" alt="git_setup" style="width:100%;"/>

28. Ha rákattintunk a `Create dotnet.yml` feliratra, akkor a lefutott `workflow` részleteit láthatjuk

<img src="res/github_workflow_status_detail.png" alt="git_setup" style="width:100%;"/>

Megint egy csak egy újabb panelt kapunk, ami összegzi a `workflow` folyamatában futó `job`-ok eredményét. Ebben a `workflow`-ban csak egy `job` van, amt `build`-nek hívnak és egy zöld pipa jelzi, hogy minden rendben végbement a végrehajtásakor. 

29. Ha rákattintunk a `build` feliratra, akkor egy újabb részletező oldalra jutunk. Ami a `job` részfeladatainak végrehajtását mutatja.

30. Vizsgáljuk meg részletesen, hogy mit is csinál ez a `workflow`. Ehhez menjünk vissza a `Actions` fő oldalára és kattintsunk a `Crete dotnet.yml` elemnél a `...`-ra, majd a `View workflow file`-ra.

<img src="res/github_workflow_file.png" alt="git_setup" style="width:100%;"/>

Ez a fájl fog megjelenni:

```yml
name: .NET

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v2
      with:
        dotnet-version: 5.0.x
    - name: Restore dependencies
      run: dotnet restore
    - name: Build
      run: dotnet build --no-restore
    - name: Test
      run: dotnet test --no-build --verbosity normal

```

### A Github .yml fájl felépítése

Ahogy előadáson is elhangzott, a leginkább deklaratív leírókkal szeretnek a DevOps rendszerekben dolgozni. Ez az eset se kivétel. A `Github actions workflow`-kat deklaratív leírókkal definiáljuk. Leírjuk, hogy mit szeretnénk 

A Worflow neve legyen `.NET`. Más neve is lehetne, nem befolyásolja érdemben a végrehajtást.
```yml
name: .NET
```

A `workflow`-k általában egy esemény hatására hajtódnak végre, amit az `on` kulcsszóval vezetünk be.
Ezt itt most tovább specifikáljuk, hogy `push`, illetve `pull_request` esetén mely branch-ek legyenek figyelembe véve. 
Az itteni példában csak a `main` branch-en történő változások indítják el ezt a `workflow`-t. 

```yml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
```

31. Töröljük ki a `pull_request` ágat, mert nem lesz most rá szükség. Ehhez rá kell kattintani a jobb oldalon lévő ceruza ikonra.

Miután definiáltuk, hogy mikor szeretnénk a `workflow`-t végrehajtani, meg kell mondani, hogy mit szeretnénk végrehajtani.

Látható, hogy ez a folyamat egy darab `build`-re keresztelt `job`-ot tartalmaz, ami egy `ubuntu-latest` entitáson fog futni.
Ez az entitás minden egyes alkalommal létrejön és a futás végén megszűnik.

```yml
jobs:
  build:

    runs-on: ubuntu-latest
```

Az egyes lépések, amiket a `steps` kulcsszó után definiálunk egyfelől rendelkezhetnek egy egyedi névvel (`name`), illetve hivatkozhatnak egy máshol definiált leíróra, ami az adott lépést bontja kisebb részekre. Ilyen leírókat mi is írhatunk, illetve használhatunk mások által megírtakat, nem csupán azt, amit a Github biztosít.


```yml
    steps:
    # A projektünk letöltése egy git checkout segítségével a frissen létrehozott virtuális gépre
    - uses: actions/checkout@v3
    #.NET környezet létrehozása a frissen létrehozott virtuális gépen
    - name: Setup .NET
      uses: actions/setup-dotnet@v2
      with:
        dotnet-version: 5.0.x
    # Az esetleges .NET-es függőségek kezelése
    - name: Restore dependencies
      run: dotnet restore
    # A projekt lefordítása
    - name: Build
      run: dotnet build --no-restore
    # A tesztek lefuttatása (nincs teszt, így nem csinál semmit)
    - name: Test
      run: dotnet test --no-build --verbosity normal
```

Bővítsük a workflow-t egy olyan lépéssel, ami kipublikálja az alkalmazásunkat.

33. Ehhez használjuk a `Github Marketplace`-en elérhető `Create Release` Github Action-t. 
https://github.com/marketplace/actions/create-release

34. A `Use latest version` gombra kattintva, a felugró ablakból ki tudjuk másolni a használtához szükséges kódot, amit a `.yml` fájlunk végére illeszthetünk.

```yml
- name: Create Release
  uses: ncipollo/release-action@v1.10.0
```

Ha elolvassuk az action-höz tartozó Readme-t (https://github.com/ncipollo/release-action), akkor látható, hogy ez ugyanakkor még nem elég.

Azt is meg kell modani, hogy hol van a _termék_, azaz hol van az elkészült alkalmazás. (Azért nem .exe, mert Linux-on nincs kiterjesztése a futtatható állományoknak.)
Továbbá még kell egy token, amivel elérjük majd a github repository-nkat. Ez azért kell, mert oda fogjuk feltölteni az elkészült `artifact`-ot. Illetve egy `tag` is kell, hogy _verziószámozhassuk_ a kész `release`-t. Ezeket az _extra_ paramétereket a `with` kulcsszó után kell megadnunk. 

35. Fentieknek megfelelően az alábbi kóddal egészítsük ki a lépést.

```yml
- name: Create Release
  uses: ncipollo/release-action@v1.10.0
  with:
    tag: "1.0"
    token: ${{ secrets.GITHUB_TOKEN }}
    artifacts: "./UltimateApp/bin/Release/netcoreapp3.1/UltimateApp" 
```

36. Mentsük el a módosítást és nézzük meg, hogy mi lesz az eredménye, hiszen le fog futni, mert `push` történt.

Nem sikerült az `artifact` létrehozása, mert a `Release` mappát nem érte el a `step`. 
Nem is érhette, hiszen Debug módban fordította le a `Build` step a kódot.

37. Módosítsuk a `Build` parancsot, hogy `Release` módban készüljön el az alkalmazás.

Ehhez meg kell nézni, hogy a `Build` lépésnél a `run` kulcsszó után álló `dotnet build` parancsot hogyan kell paraméterezni. https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-build

Még mindig nem működik a release. `Error 403: Resource not accessible by integration`

Annak ellenére, hogy megadtuk, a tokent, nem kapunk hozzáférést a fájlhoz. Engedélyezzük!

38. A repository `Settings` tab-ját kiválasztva, a jobb oldalon nyissuk le az `Actions` elemet és válasszuk ki a `General` opciót.

<img src="res/github_actions_permission.png" alt="git_setup" style="width:100%;"/>

39. A `Workflow permissions` szekcióban válasszuk ki a `Read and write permissions` lehetőséget és mentsük el a beállításokat a `Save` gombbal.

<img src="res/github_workflow_permissions.png" alt="git_setup" style="width:100%;"/>

Most már legenerálódik a Release, amit a repository-nk `Code` tabján meg is találunk.

<img src="res/github_release.png" alt="git_setup" style="width:100%;"/>

## Tesztelés - Házi feladat

A kódunk attól, hogy Continous Delivery megoldással automatizáltan le tudjuk fordítani és a végeredményt el tudjuk küldeni a megrendelőnek, továbbra is __hibás__.

A hibákat elsősorban tesztek írásával és a tesztlefedettség maximalizálásával tudjuk kiküszöbölni.

40. Térjünk vissza a Visual Studio-hoz és adjunk hozzá a meglévő `Solution`-ünkhöz (`Add to Solution` opció) egy `MSTest Test Project` teszt projektet `UltimateAppTest` névvel.

27. .NET frameworknek válasszuk a `.NET Core 3.1`-t


5. Nevezzük át a létrehozott `UnitTest1.cs`-ben a `namespace`-t `UltimateApp.Test`-re, illetve a tesztelő osztálynak is adhatunk valami értelmes nevet.

4. Állítsunk be egy referenciát az `UltimateAppTest` projektről az `UltimateApp`-ra. Jobbklikk a teszt projekten > `Add project reference` segítségével.

4. Végül adjunk hozzá egy új tesztesetet, ami leteszteli az összeadás műveletét. 

```c#
namespace UltimateApp.Test
{
    [TestClass]
    public class CalculatorTest
    {
        [TestMethod]
        public void TestMethod1()
        {
        }

        [TestMethod]
        public void AddTest()
        {
            int? retVal = Calculator.calculate(2, 3, Operation.Add);
            Assert.AreEqual(5, retVal);
        }
    }
}
```

44. `stage`-eljük, majd `commit`-oljuk a változtatásokat

45. Mivel a repository tartalmát az `actions` megváltozatta, így `push` előtt `fetch`-eljük a `repository`-t, majd `merge`-eljük az `origin\main` branch tartalmát a `main` branch-be.

46. Valamiért nem futnak le a tesztjeink. Ez azért van, mert `5.0.x` .NET framework van beállítva a workflow fájlban. Módosítsuk `3.1.x`-re 

```yml
    - name: Setup .NET
      uses: actions/setup-dotnet@v2
      with:
        dotnet-version: 3.1.x
```

Még mindig nem az igazi, mivel a teszteléshez Debug build kell, mi viszont Release build-et gyártunk, illetve a Test step-nél nem kérünk fordítást. 

47. Módosítsuk a teszt paramétereit az alábbira: `--no-build`-ről `--no-restore`-ra.

```yml
    - name: Test
      run: dotnet test --no-restore --verbosity normal
```

Most már lefut a teszt, csak `Release` nem generálódik, mivel ilyen `tag`-gel már létezik release. Ezt a későbbiekben fogjuk megoldani.

44. Adjunk hozzá további teszteseteket, amik egyenként letesztelik a többi műveletet is.

5. Futtassuk le a teszteket és javítsuk ki a kódot.

