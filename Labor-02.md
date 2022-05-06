# Labor 2

Folytassuk onnan, ahol a legutóbbi laboron félbehagytuk. A projektet <a href=res/UltimateApp2.zip>innen</a> letölthetjük, ha nem lenne meg. 

Nem igazán jó, hogy a `main` branch-re dolgozunk, mert a félkész kódnak nem ott a helye. 

## `main` branch protection

Állítsuk be, hogy közvetlenül a `main` branch-re nem lehessen push-olni. 

1. Ehhez menjünk a Github repository-nknál a 
Settings > Branches > Branch Protection Rules szekcióhoz és kattintsunk az `Add Rule` feliratú gombra.

<img src="res/github_branch_protection_rule.png" alt="git_setup" style="width:70%;"/>

2. A `Branch protection rule` panelen először is adjuk meg, hogy melyik branch-et szeretnénk megvédeni (a `main`-t) és jelöljük be a képen is látható 3 felső checkbox-ot.

<img src="res/github_branch_protection_rule_main.png" alt="git_setup" style="width:70%;"/>

## `dev` branch 

Két lehetőségünk van, hogy a `dev` branch-et létrehozzuk: klónozzuk és a lokális gépen módosítjuk, vagy a GitHub felületén készítjük el.

### A - klónozással
1. Klónozzuk le a korábban létrehozott repository-nkat. 

2. Váltsunk át `main` branch-re. Ebből fogunk leágazni.

5. Készítsünk egy új branch-et `dev` névvel, amin a fejlesztés fog történni. Ehhez a Git Gui-n válasszuk ki a `Branch`-menüpont `Create` elemét. Felugró ablakban adjuk meg az új branch nevét: `dev`. Majd kattintsunk a `Create` gombra. Ezután `push`-oljuk föl a változtatásunkat

### B - GitHub felületen

1. A `Code` fülön nyissuk le a `main` branch menüjét és ott hozzuk létre az új branch-et. Ehhez a keresőmezőbe írjuk be a `dev` nevet, majd kattintsunk rá a `Create branch: dev from 'main'` feliratra.

<img src="res/github_dev_branch.png" alt="git_setup" style="width:40%;"/>

Ha minden jól ment, akkor a GitHub webes felületén is látjuk már a `dev` branchet

## új workflow

1. Nevezzük át a `dotnet.yml` workflow-t `dev-dotnet.yml`-re. Ezt a fájl editálása nézetben egyszerűen megtehetjük.

> Erre azért van szükség, mivel ezek a fájlok is verziókezelve vannak, így egy merge-nél conflict-hoz vezet, ha branch-enként eltérő a tartalmuk.

__Mostantól a `dev` branch-en dolgozzunk!__

2. Módosítsuk a `dev_dotnet.yml` workflow-t, hogy csak a `dev` branch-en történő push-okra fusson le

```yml
on:
  push:
    branches: [ dev ]
```

## teszt report létrehozása

3. Adjunk hozzá egy teszt reporter-t, hogy ne kelljen a workflow logjában kotorászni. Ez egy szép összesítést készít az lefuttatott tesztek alapján.

```yml
- name: Publish Test
  uses: dorny/test-reporter@v1
  with:
    name: Test Results on dev
    path: ./TestResults/*.trx
    reporter: dotnet-trx
```

Ez jónak tűnik, de van egy problémája, ami a workflow alapviselkedéséből fakad: Csak akkor fut le, ha az előző lépés azaz ha a tesztelés sikeres volt. De nekünk pont nem ez kell.

4. Adjuk hozzá az alábbi kulcsszót ```if: always()``` és értéket. 

Ezzel lehet elérni, hogy minden esetben, ha elindítják ez a workflow-t, akkor ez a `step` lefusson.

```yml
- name: Publish Test
  uses: dorny/test-reporter@v1
  if: always()
  with:
    name: Test Results on dev
    path: ./TestResults/*.trx
    reporter: dotnet-trx
```

5. Futtassuk le a workflow-t.

Hibát kapunk, mert a 'TestResults' mappa, amire hivatkozunk a `path`-nál nem létezik, ugyanis a `dotnet test` parancsnak meg kell mondani, ha report-ot szeretnénk csináltatni.

6. Egészítsük ki a `dotnet test` parancsot a következő paraméterekkel `--logger trx --results-directory "TestResults"`

```yml
- name: Test
    run: dotnet test --no-restore --verbosity normal --logger trx --results-directory "TestResults"
```

Most már generálódik report, amit az `Actions` fülön belül tudunk megnézni.

<img src="res/github_workflow_test_summary.png" alt="git_setup" style="width:70%;"/>

## Code coverage vizsgálata 

A tesztek lefutása nem sokat jelent. Azt is fontos tudnunk, hogy mekkora részét fedik le a kódunknak

Ebben tud segítséget nyújtani a codecov (https://about.codecov.io/) szolgáltatása, ami ezt a problémát is megoldja. 

Külön előnye, hogy teljes mértékben kompatibilis a GitHub-bal.

Hogy meg tudjuk vizsgálni a teszt lefedettséget, ki kell egészítenünk a teszt projektünk-et a coverlet NuGet package-dzsel (https://github.com/coverlet-coverage/coverlet/blob/master/Documentation/MSBuildIntegration.md)

### A - Package hozzáadása a Visual Studio-ban

1. `fetch`-eljük a `dev` branch-et, mivel a workflow fájlt már párszor módosítottuk.

2. `merge`-eljük a távoli `dev` branch-et a lokális `dev` branch-be.

4. Nyissuk meg a projektet a Visual Studio-val és jelöljük ki a __Test Project__-et.

4. A `Project` menüben válasszuk ki a `Manage Nuget Packages...` menüpontot

5. A felugró ablakban válasszuk a `Browse` fület és a keresőmezőbe írjuk be a `coverlet` szöveget.

5. A megjelenő package-ek közül válasszuk ki a `coverlet.msbuil`-et és a jobb oldali panelen kattinsunk az `Install` gombra.

6. Build-eljük le, különben a git nem veszi észre...

### B - Package hozzáadása GitHub-on

1. A forráskód nézetben keressük ki a __Test Project__ `csproj` projektfájlját

2. Egészítsük ki az alábbi kódrészlettel az `<ItemGroup>` tag-et.

```xml
    <PackageReference Include="coverlet.msbuild" Version="3.1.2">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
```

## Teszteljük a teszt lefedettség mérést

Egészítsük ki a `dev_dotnet.yml`-ben teszt-et, hogy legyen code coverage reportunk a `coverlet` segítségével

1. Adjuk hozzá a következő paramétereket a `dotnet test` parancshoz:  `/p:CollectCoverage=true /p:CoverletOutputFormat=opencover`

```yml
- name: Test
  run: dotnet test --no-restore --verbosity normal --logger trx --results-directory "TestResults" /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
```

2. Adjuk hozzá a workflow-nkhoz a tesztelés után a `codecov` integrációs lépést

```yml
- uses: codecov/codecov-action@v2
  with:
    flags: unittests
    name: codecov-umbrella
    fail_ci_if_error: true
    verbose: true
```

3. Probáljuk ki, hogy mit csinál a workflow. Sikeres futás esetén nézzük meg https://about.codecov.io/ weboldalon, hogy mi lett az eredmény. Ehhez először jelentkezzünk be a GitHub felhasználónkkal, majd megfelelő (elvileg egyetlen) repository-t kiválasztva, a `Commits` fülön a megfelelő `commit`-ot kiválasztva láthatjuk az elemzés eredményét.

## Issue létrehozása

Ha nem fut le minden teszt, akkor hozzunk létre egy Issue-t

Ehhez ezt az action-t fogjuk használni: https://github.com/JasonEtco/create-an-issue

1. Hozzunk létre először is egy új fájlt a repository-nk `.github/` mappáján belül `ultimate_issue_template.md` néven. Ehhez a GitHub webes felületén használjuk egyszerűen az `Add file` > `Create new file` funkciót. 

Ez a fájl lesz a sablon az issue-nkhoz.

2. Másoljuk be az alábbi tartalmat. 

```md
---
title: Test failed
assignees: [github userneved]
labels: bug
---
One or more test failed on dev by {{ payload.sender.login }}'s commit.
{{ date | date('dddd, MMMM Do') }}
```
3. A `[github userneved]` helyére írd be a saját GitHub felhasználód nevét!

4. Egészítsük ki a `dev_dotnet.yml`-t az alábbi lépéssel. Szigorúan a `dotnet test` után!

```yml
- name: Create an Issue
  if: failure()
  uses: JasonEtco/create-an-issue@v2
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  with:
    filename: .github/ultimate_issue_template.md 
```

Figyeljük meg, hogy ez a lépés csak `failure` esetén fut le.

5. Próbáljuk ki, hogy működik-e. Rontsuk el valahogy a tesztünket.

## A Release generálás 

Az előző labor végén azért romlott el a Release generálás, mert a `tag`, ami a verziószámot adta nem változott. Ezt elegánsan megfelelő verziószám menedzsmenttel lehetne megoldani. Itt egy "fapadosabb", de a célnak megfelelő megoldást fogunk használni.

1. Menjünk át a `main` branch-re és módosítsuk az ott lévő `dotnet.yml`-t.

2. Módosítsuk a `Create Release` nevű step-ben a `tag`-et az alábbira

```yml
tag: 1.1.${{github.run_number}}
```

Ez hozzá fogja fűzni a verzióhoz azt a számot, ahányszor lefutott a `main` branch-re ez a workflow. 

Mivel a módosítás is egy `push` volt, így meg is nézhetjük az eredményt `Code` fülön.

## Pull Request generálása

Ha a `dev` branch-en minden szépen lefutott, akkor jó lenne, ha ezek a változások átmennének a `main`-re és létrejöhetne egy Release. 

Ehhez `pull request`-et fogunk használni, ami akkor fog létrejönni, ha az összes teszt sikeresen lefutott.

1. Mielőtt nekilátnánk állítsuk be a `Workflow permissions`-ben, hogy `pull request`-et is létre tudjon hozni. Ehhez a repository `Settings` tab-ját kiválasztva, a jobb oldalon nyissuk le az `Actions` elemet és válasszuk ki a `General opciót` majd pipáljuk be az `Allow GitHub Actions to create and approve pull requests` checkbox-ot.

<img src="res/github_workflow_permissions_pull.png" alt="git_setup" style="width:70%;"/>

2. Ne felejtsük el elmenteni.

3. Egészítsük ki a `dev` branch-en a `dev_dotnet.yml` workflow-t az alábbi lépéssel

```yml
- name: Pull request
  uses: repo-sync/pull-request@v2
  with:
    destination_branch: "main"
    github_token: ${{ secrets.GITHUB_TOKEN }}
```

4. Futtassuk le ismét a workflow-t a `dev` branch-en.

Látható, hogy létrejött egy új `Pull request` a repository-ban. A neki megfelelő fület megnyitva, a részleteit is láthatjuk. 

A Codecov integrációnak köszönhetően, a tesztlefedettségi analízist is megkapjuk. Illetve, a tesztekek futási eredményeit is meg tudjuk nézni.

5. Ha mindent jónak találunk, kattintsuk a `Merge pull request` gombra.

A commit után menjünk át a `Code` fülre és nézzük meg, hogy legenerálódott a legújabb __Release__.