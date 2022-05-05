# Labor 2

Folytassuk onnan, ahol a legutóbbi laboron félbehagytuk.

Nem igazán jó, hogy a `main` branch-re dolgozunk, mert a félkész kódnak nem ott a helye. 

## `main` branch protection

Állítsuk be, hogy közvetlenül a `main` branch-re nem lehessen push-olni. 

1. Ehhez menjünk a Github repository-nknál a 
Settings > Branches > Branch Protection Rules szekcióhoz és kattintsunk az `Add Rule` feliratú gombra.

<img src="res/github_branch_protection_rule.png" alt="git_setup" style="width:70%;"/>

A `Branch protection rule` panelen először is adjuk meg, hogy melyik branch-et szeretnénk megvédeni (a `main`-t) és jelöljük be a képen is látható 3 felső checkbox-ot.

<img src="res/github_branch_protection_rule_main.png" alt="git_setup" style="width:70%;"/>

## `dev` branch 

Két lehetőségünk van, hogy a `dev` branch-et létrehozzuk: klónozzuk és a lokális gépen módosítjuk, vagy a GitHub felületén készítjük el.

### klónozással
3. Klónozzuk le a korábban létrehozott repository-nkat. 

4. Váltsunk át `main` branch-re. Ebből fogunk leágazni.

2. Készítsünk egy új branch-et `dev` névvel, amin a fejlesztés fog történni. Ehhez a Git Gui-n válasszuk ki a `Branch`-menüpont `Create` elemét. Felugró ablakban adjuk meg az új branch nevét: `dev`. Majd kattintsunk a `Create` gombra. Ezután `push`-oljuk föl a változtatásunkat

### GitHub felületen

2. A `Code` fülön nyissuk le a `main` branch menüjét és ott hozzuk létre az új branch-et. Ehhez a keresőmezőbe írjuk be a `dev` nevet, majd kattintsunk rá a `Create branch: dev from 'main'` feliratra.

<img src="res/github_dev_branch.png" alt="git_setup" style="width:40%;"/>

Ha minden jól ment, akkor a GitHub webes felületén is látjuk már a `dev` branchet

## új workflow

2. Nevezzük át a `dotnet.yml` workflow-t `dev-dotnet.yml`-re. Ezt a fájl editálása nézetben egyszerűen megtehetjük.

> Erre azért van szükség, mivel ezek a fájlok is verziókezelve vannak, így egy merge-nél conflict-hoz vezet, ha branch-enként eltérő a tartalmuk.

__Mostantól a `dev` branch-en dolgozzunk!__

2. Módosítsuk a `dev_dotnet.yml` workflow-t, hogy csak a `dev` branch-en történő push-okra fusson le

```yml
on:
  push:
    branches: [ dev ]
```

### teszt report létrehozása

3 Adjunk hozzá egy teszt reporter-t, hogy ne kelljen a workflow logjában kotorászni. Ez egy szép összesítést készít az lefuttatott tesztek alapján.

```yml
- name: Publish Test
  uses: dorny/test-reporter@v1
  with:
    name: Test Results on dev
    path: ./TestResults/*.trx
    reporter: dotnet-trx
```

Ez jónak tűnik, de van egy problémája, ami a workflow alapviselkedéséből fakad: Csak akkor fut le, ha az előző lépés azaz ha a tesztelés sikeres volt. De nekünk pont nem ez kell.

2. Adjuk hozzá az alábbi kulcsszót ```if: always()``` és értéket. 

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

2. Futtassuk le a workflow-t.

Hibát kapunk, mert a 'TestResults' mappa, amire hivatkozunk a `path`-nál nem létezik, ugyanis a `dotnet test` parancsnak meg kell mondani, ha report-ot szeretnénk csináltatni.

3. Egészítsük ki a `dotnet test` parancsot a következő paraméterekkel `--logger trx --results-directory "TestResults"`

```yml
- name: Test
    run: dotnet test --no-restore --verbosity normal --logger trx --results-directory "TestResults"
```

Most már generálódik report, amit az `Actions` fülön belül tudunk megnézni.

<img src="res/github_workflow_test_summary.png" alt="git_setup" style="width:70%;"/>

### Code coverage vizsgálata 

A tesztek lefutása nem sokat jelent. Azt is fontos tudnunk, hogy mekkora részét fedik le a kódunknak

Ebben tud segítséget nyújtani a codecov (https://about.codecov.io/) szolgáltatása, ami ezt a problémát is megoldja. 

Külön előnye, hogy teljes mértékben kompatibilis a GitHub-bal.

Hogy meg tudjuk vizsgálni a teszt lefedettséget, ki kell egészítenünk a teszt projektünk-et a coverlet NuGet package-dzsel (https://github.com/coverlet-coverage/coverlet/blob/master/Documentation/MSBuildIntegration.md)

#### Package hozzáadása a Visual Studio-ban

3. `fetch`-eljük a `dev` branch-et, mivel a workflow fájlt már párszor módosítottuk.

3. `merge`-eljük a távoli `dev` branch-et a lokális `dev` branch-be.

4. Nyissuk meg a projektet a Visual Studio-val és jelöljük ki a __Test Project__-et.

4. A `Project` menüben válasszuk ki a `Manage Nuget Packages...` menüpontot

5. A felugró ablakban válasszuk a `Browse` fület és a keresőmezőbe írjuk be a `coverlet` szöveget.

5. A megjelenő package-ek közül válasszuk ki a `coverlet.msbuil`-et és a jobb oldali panelen kattinsunk az `Install` gombra.

6. Build-eljük le, különben a git nem veszi észre...

### Package hozzáadása GitHub-on

1. A forráskód nézetben keressük ki a __Test Project__ `csproj` projektfájlját

1. Egészítsük ki az alábbi kódrészlettel az `<ItemGroup>` tag-et.

```xml
    <PackageReference Include="coverlet.msbuild" Version="3.1.2">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
```

#### Teszteljük a teszt lefedettség mérést

Egészítsük ki a teszt-et, hogy legyen code coverage reportunk a `coverlet` segítségével

1. Adjuk hozzá a következő paramétereket a `dotnet test` parancshoz:  `/p:CollectCoverage=true /p:CoverletOutputFormat=opencover`

```yml
- name: Test
  run: dotnet test --no-restore --verbosity normal --logger trx --results-directory "TestResults" /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
```

2. Adjuk hozzá a tesztelés után a `codecov` integrációs lépést

```yml
- uses: codecov/codecov-action@v2
  with:
    flags: unittests
    name: codecov-umbrella
    fail_ci_if_error: true
    verbose: true
```

3. Probáljuk ki, hogy mit csinál a workflow. Sikeres futás esetén nézzük meg https://about.codecov.io/ weboldalon, hogy mi lett az eredmény. Ehhez elősz

Issue ha nem ok build

.github/ultimate_issue_template.md issue template


<img src="res/github_workflow_permissions_pull.png" alt="git_setup" style="width:70%;"/>

Ne felejtsük el elmenteni.

2. Most futtassuk le ismét a workflow-t a `dev` branch-en.

Látható, hogy létrejött egy új `Pull request` a repository-ban. A neki megfelelő fület megnyitva, a részleteit is láthatjuk. 

A Codecov integrációnak köszönhetően, a tesztlefedettségi analízist is megkapjuk. Illetve, a tesztekek futási eredményeit is meg tudjuk nézni.

3. Ha mindent jónak találunk, kattintsuk a `Merge pull request` gombra.

A commit után menjünk át a `Code` fülre és nézzük meg, hogy legenerálódott a legújabb __Release__.