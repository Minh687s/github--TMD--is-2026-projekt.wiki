# Konzolová hra Wordle
***
## 1. Popis problému a zadání

***

Hra Wordle spočívá v hádání slova na omezený počet pokusů. Po každém tipu hráč získá zpětnou vazbu (barevnou či textovou) o tom, která písmena se ve slově nacházejí a zda jsou na správné pozici. Hra nabízí různé délky slov, modifikace hry, vysvětlení jak hrát a zobrazení nápovědy.
Cílem projektu je vytvořit konzolovou aplikaci v C#, která tuto hru simuluje. Program bude postupně rozšiřován od jednoduchého funkčního modelu až po interaktivní hru s různými vizuálním zpracováním, doplňky a herními režimy.

### Požadavky na výslednou aplikaci

* Základní verze hry bude pracovat s 5písmenným slovem a 6 pokusy; později bude možné volit délku slova (4, 5, nebo 6 písmen).
* Hráč si na začátku vybere alespoň ze dvou režimů zobrazení výsledků – barevně, nebo textově (slovy).
* Uživatel bude moci zadávat jednotlivé tipy na slovo prostřednictvím klávesnice.
* Program bude automaticky vyhodnocovat zadané slovo a určovat správnost jednotlivých písmen i jejich pozic.
* Během hry bude možné využít nápovědu, která hráči pomůže, ale zároveň ho bude stát jeden pokus.
* Pokročilá verze umožní výběr z více herních variant: klasický režim, Hard Mode (povinné využití již uhodnutých písmen) a hru na čas.
* Hlavní menu bude nabízet přehledný návod „Jak hrát“, který uživateli vysvětlí pravidla.
* Program bude kontrolovat vstupy (např. délku a platnost zadaného slova) a umožní opakované spuštění nové hry bez ukončení aplikace.

## Omezení 
Hra pracuje výhradně jen s anglickou slovní zásobou, která je tvořena předem připraveným seznamem slov v poli, nikoliv kompletním slovníkem anglického jazyka. Jde o hru bez ukládání statistik hráče. 

***

## Etapy vývoje projektu

1. Etapa: Základní hratelná verze (MVP): Implementace klasického režimu (5 písmen, 6 pokusů), volba režimu zobrazení výsledků (barevně nebo textově), možnost využít nápovědu za cenu jednoho pokusu a možnost kliknout na „Jak hrát“ z hlavního menu.
2. Etapa: Rozšíření délky slov: Přidání možnosti zvolit si před hrou délku hádaného slova (4, 5, nebo 6 písmen) a úprava herní plochy i vyhodnocování pro různé délky.
3. Etapa: Herní modifikace: Doplnění speciálních herních variant – Hard Mode (povinné využití již uhodnutých písmen v dalších tazích) a hra na čas.

***

## 1. Etapa  
### Co budeme řešit
Návrh hlavního menu a herní smyčky, načtení a náhodný výběr anglického slova ze seznamu, kontrolu uživatelského vstupu (správná délka, pouze písmena), algoritmus porovnání tipu s tajným slovem (včetně správného ošetření opakujících se písmen ve slově), přepínání mezi barevným a textovým výpisem a logiku nápovědy (odhalení písmene a odečtení pokusu).

### Vstupy a výstupy

| Vstup | Popis |
| :--- | :--- |
| **libovolná klávesa** | Potvrzení přechodu z úvodní obrazovky, návratu z pravidel nebo ukončení hry do menu. |
| `volba` | Číslo od `1` do `4` – výběr akce v hlavním menu (hrát, přepnout zobrazení, pravidla, konec). |
| `tip` | Textový řetězec o délce 5 znaků (slovo) pro hádání, nebo znak `?` pro vyvolání nápovědy. |

Výstupem je v hlavním menu stav nastavení zobrazení (BAREVNÝ / TEXTOVÝ) a nabídka možností. Během samotné hry je výstupem vyhodnocení zadaného slova po jednotlivých písmenech – v barevném režimu jsou písmena vypsána vedle sebe (zelená = správné místo, žlutá = písmeno je ve slově jinde, tmavě šedá = písmeno ve slově není), v textovém režimu je každé písmeno vypsáno na nový řádek se slovním označením (SPRÁVNĚ, JINDE, ŠPATNĚ). Na konci hry program vypíše výsledek (gratulaci nebo odhalení tajného slova).

### Datové struktury
string[] slova = {"APPLE", "HOUSE", "TRAIN", "LIGHT", "WORLD", "GHOST", "PLANT", "BRAIN", "WATER", "SMILE"};
string tajneSlovo;
string tip;
int maxPokusu = 6;
int aktualniPokus = 0;
int nahodnyIndex;
bool barevnyRezim = true;
bool konecProgramu = false;
bool vyhral = false;
bool napovedaPouzita = false;
```

Pole `slova` uchovává slovník 5písmenných slov, ze kterých program náhodně vybírá hádáné `tajneSlovo`. Datový typ `string` je pro slova i hráčův `tip` ideální, protože v C# umožňuje přistupovat k jednotlivým znakům (`char`) přímo pomocí indexu. Celočíselné proměnné (`int`) slouží k počítání pokusů a výběru pozice pro nápovědu, zatímco logické proměnné (`bool`) řídí stavy aplikace (výhra, konec programu, přepínání režimu a čerpání nápovědy).

**Pozor:** Uživatel při zobrazení nápovědy čísluje písmena ve slově od 1, ale indexy v řetězci začínají nulou. První písmeno slova je tedy uloženo jako `tajneSlovo[0]`, a proto při výpisu nápovědy k indexu přičítáme jedničku (`nahodnyIndex + 1`).

**Příklad uložení tajného slova `APPLE` a porovnání s tipem `PLANT`:**

| Pozice písmena (pro hráče) | 1 | 2 | 3 | 4 | 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Index řetězce** | `0` | `1` | `2` | `3` | `4` |
| **`tajneSlovo`** | `A` | `P` | `P` | `L` | `E` |
| **`tip` hráče** | `P` | `L` | `A` | `N` | `T` |
| **Výsledek** | JINDE (žlutá) | JINDE (žlutá) | JINDE (žlutá) | ŠPATNĚ (šedá) | ŠPATNĚ (šedá) |

***

## 2. Etapa
### Co budeme řešit 
Rozdělení slovníku do více sad podle počtu písmen, přidání nabídky pro výběr délky slova před začátkem hry a zobecnění vykreslování herního plánu i kontroly vstupů tak, aby kód nepočítal s pěti znaky, ale přizpůsobil se zvolené délce.

***

## 3. Etapa
### Co budeme řešit
Ukládání historie dosud odhalených písmen a jejich pozic pro kontrolu pravidel v Hard Modu (validace, zda hráč v novém tipu použil všechny dříve zjištěné indicie), měření času pomocí časovače (Stopwatch) v konzolovém prostředí a vyhodnocení prohry při vypršení časového limitu.
***
