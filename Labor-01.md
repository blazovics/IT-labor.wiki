# Labor 1

## Ismerkedés a példa-projekttel
1. Töltsük le a projektet és nyissuk meg a Visual Studio 2022 segítségével.

2. Fordítsuk, majd futtassuk a projektet. Próbálgassuk, hogy van-e benne hiba.

3. Adjunk hozzá egy teszt projektet. TODO 

4. Adjunk hozzá egy új tesztesetet. TODO

5. Futtassuk le a teszteket és javítsuk ki a kódot

6. Keressük meg az exe-t, mert az a kész termékünk

7. Hozzunk létre egy Github-hoz köthető repót és klónozzuk le a laborgépre a Git GUI segítségéve
> Akit zavar a UI, használhatja a Git Bash-t is. 

> A Powershell vagy a sima CMD azért nem szerencsés, mert az authentikációnál nem mindig partnerek.

Másoljuk bele a projektet és push-soljuk
(Itt meg lehet kérdezni, hogy az exe-vel akkor mi lesz? Nem fejlesztő sapkában vagyunk, hanem a terméket kell odaadni.)

Hozzunk létre egy Actions workflow-t a main-en, ami push esetén lefordítja az alkalmazást, lefuttatja teszteket, és csinál belőle egy product-ot.