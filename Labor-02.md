# Labor 2

1. Ne engedjük meg, hogy a közvetlenül a `main` branch-re pusholjanak.

Settings > Branches > Branch Protection Rules and click 'Add Rule'.

<img src="res/github_branch_protection_rule.png" alt="git_setup" style="width:70%;"/>

<img src="res/github_branch_protection_rule_main.png" alt="git_setup" style="width:70%;"/>

3. klónozzuk a korábban létrehozott repositorynkat. Vagy innen töltsük le a korábbi verziót.

2. Készítsünk egy új branch-et, amin a fejlesztés fog történni

Git Gui > Branch > Create

Felugró ablakban adjuk meg az új branch nevét: `dev`
Majd kattintsunk a `Create` gombra
Ezután `push`-oljuk föl a változtatásunkat

Ha minden jól ment, akkor a github webes felületén is látjuk már a `dev` branchet

2. Módosítsuk a dotnet.yml workflow-t, hogy csak a `dev` branch-en történő push-okra fusson le

```yml
on:
  push:
    branches: [ dev ]
```

Adjunk hozzá egy teszt reporter-t, hogy ne kelljen a workflow logjában kotorászni

```yml
- name: Publish Test
        uses: dorny/test-reporter@v1
        with:
          name: Test Results on dev
          path: ./TestResults/*.trx
          reporter: dotnet-trx
```

Igen, de ez csak akkor fut le, ha az előző lépés sikeres volt, azaz ha tesztelés sikeres volt. De nekünk pont nem ez kell.

Adjuk hozzá az alábbi kulcsszót ```if: always()``` és értéket 

```yml
- name: Publish Test
        uses: dorny/test-reporter@v1
        if: always()
        with:
          name: Test Results on dev
          path: ./TestResults/*.trx
          reporter: dotnet-trx
```

Még mindig nem jó, mert a TestResults mappa, amire hivatkozunk a `path`-nál nem létezik, ugyanis a `dotnet test` parancsnak meg kell mondani, ha reportot szeretnénk csináltatni.

3. Egészítsük ki a parancsot az alábbi paraméterekkel
`--logger trx --results-directory "TestResults"`

