# Konzolová hra Wordle
***
## Popis problému a zadání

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
Hra pracuje výhradně jen s anglickou slovní zásobou, která je tvořena předem připraveným seznamem slov v poli, nikoliv kompletním slovníkem anglického jazyka. Jde o hru bez ukládání statistik hráče. Program přijímá všechny tipy požadovaného rozsahu, nekontroluje jestli slova dávají smysl či existují a uznává všechny znaky.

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
```csharp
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

Pole `slova` uchovává slovník 5písmenných slov, ze kterých program náhodně vybírá hádáné `tajneSlovo`. Datový typ `string` je pro slova i hráčův `tip` ideální, protože v C# umožňuje přistupovat k jednotlivým znakům (`char`) přímo pomocí indexu. Celočíselné proměnné (datový  typ `int`) slouží k počítání pokusů a výběru pozice pro nápovědu, zatímco logické proměnné (`bool`) řídí stavy aplikace (výhra, konec programu, přepínání režimu a čerpání nápovědy).

**Pozor:** Uživatel při zobrazení nápovědy čísluje písmena ve slově od 1, ale indexy v řetězci začínají nulou. První písmeno slova je tedy uloženo jako `tajneSlovo[0]`, a proto při výpisu nápovědy k indexu přičítáme jedničku (`nahodnyIndex + 1`).

**Příklad uložení tajného slova "APPLE" a porovnání s tipem "PLANT":**

| Pozice písmena (pro hráče) | 1 | 2 | 3 | 4 | 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Index řetězce** | 0 | 1 | 2 | 3 | 4 |
| **`tajneSlovo`** | A | P | P | L | E |
| **`tip` hráče** | P | L | A | N | T |
| **Výsledek** | JINDE (žlutá) | JINDE (žlutá) | JINDE (žlutá) | ŠPATNĚ (šedá) | ŠPATNĚ (šedá) |

### Algoritmus

1. Program zobrazí úvodní obrazovku s názvem hry a čeká na stisk libovolné klávesy.
2. Pole s deseti 5písmenných slov, generátor náhodných čísel a výchozí nastavení (barevný režim).
3. V hlavní smyčce `while` zobrazuje menu a načítá volby pro uživatele (`1`–`4`). Neplatný vstup - chybová hláška s návratem do menu po stisku libovolné klávesy.
4. Při spuštění hry (volba `1`) se náhodně vybere jedno slovo z pole a vynuluje se počítadlo pokusů.
5. V herní smyčce načte hráčův tip (ořízne mezery za a před slovem a převede na velká písmena):
   * Pokud hráč zadá `?`, zkontroluje, zda už nápovědu nepoužil. Pokud ne, odhalí jedno náhodné písmeno a jeho pozici a přičte 1 pokus.
   * Pokud tip nemá přesně 5 znaků, vypíše varování a pokus nepočítá.
   * Platný 5písmenný tip projde znak po znaku cyklem `for` a porovná s tajným slovem.
6. Hra končí uhodnutím celého slova nebo vyčerpáním 6 pokusů. Vypíše výsledek a po stisku klávesy se vrací do hlavního menu.

### Zdrojový kód – Program.cs
Používáme pouze základní konstrukce: proměnné, jednorozměrná pole, podmínky (`if-else`), cykly (`while`, `for`), práce s barvy, textem a konzolí.
```csharp
Console.Clear();
Console.WriteLine("******************************************");
Console.WriteLine("**************** Wordle ******************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.Write("Stiskněte libovolnou klávesu pro vstup do menu:");
Console.ReadKey();

// Slovník 5písmenných slov uložený v poli
string[] slova = {"APPLE", "HOUSE", "TRAIN", "LIGHT", "WORLD","GHOST", "PLANT", "BRAIN", "WATER", "SMILE"};
Random nahoda = new Random(); // Vytvoření generátoru náhodných čísel
bool barevnyRezim = true; // true = barvy, false = text
bool konecProgramu = false;

while (!konecProgramu)
{
    Console.Clear();
    Console.WriteLine("Režim zobrazení: " + (barevnyRezim ? "BAREVNÝ" : "TEXTOVÝ")); // Vypíše do konzole aktuální stav nastavení zobrazení
    Console.WriteLine("1. Hrát hru...");
    Console.WriteLine("2. Změnit zobrazení (Barvy / Text)");
    Console.WriteLine("3. Jak hrát");
    Console.WriteLine("4. Konec");
    Console.Write("Vyberte možnost: ");
    string volba = (Console.ReadLine() ?? "").Trim();  // .Trim() navíc odstraní náhodné mezery před a za vstupem

    if (volba == "1")
    {
        Console.Clear();
        // Zde bude kód hry
        string tajneSlovo = slova[nahoda.Next(slova.Length)].ToUpper(); // Vybere náhodné slovo z pole a převede ho na velká písmena
        int maxPokusu = 6;
        int aktualniPokus = 0;
        bool vyhral = false;
        bool napovedaPouzita = false;
        Console.WriteLine("Tip: Pro nápovědu zadejte '?' (stojí 1 pokus).");

            while (aktualniPokus < maxPokusu && !vyhral) // Hlavní herní smyčka (dokud nevyhrál nebo nedojde k vyčerpání pokusů)
            {
                Console.Write($"Pokus {aktualniPokus + 1}/{maxPokusu}: ");
                // Načte vstup, odstraní mezery, převede na velká písmena a ošetří prázdný vstup
                string tip = Console.ReadLine()?.Trim().ToUpper() ?? ""; 
                    if (tip == "?")
                    {
                        if (napovedaPouzita)
                            {
                                Console.WriteLine("Nápovědu už jste v této hře vyčerpal!");
                            }
                            else
                            {
                                napovedaPouzita = true;
                                aktualniPokus++;
                                int nahodnyIndex = nahoda.Next(tajneSlovo.Length);
                                Console.WriteLine($"NÁPOVĚDA: Na {nahodnyIndex + 1}. pozici je písmeno '{tajneSlovo[nahodnyIndex]}'.");
                            }
                        continue;
                    }
                    if (tip.Length != tajneSlovo.Length)
                    {
                        Console.WriteLine($"Slovo musí mít přesně {tajneSlovo.Length} písmen!");
                    }
                    else  // Když má slovo správnou délku
                    {
                        aktualniPokus++; 
                        if (barevnyRezim) // Pokud je nastaven barevný režim
                        {   
                            for (int i = 0; i < tip.Length; i++) //Cyklus pro vyhodnocení každého písmena ve slově
                            {
                                if (tip[i] == tajneSlovo[i])
                                {
                                    Console.ForegroundColor = ConsoleColor.DarkGreen; //Jestliže je písmeno na správném místě ve slově
                                }
                                else if (tajneSlovo.Contains(tip[i])) //.Contains(): Jestliže písmeno je vtajném slově
                                {
                                    Console.ForegroundColor = ConsoleColor.DarkYellow;
                                }
                                else
                                {
                                    Console.ForegroundColor = ConsoleColor.DarkGray; // Jestliže písmeno ve slově vůbec není
                                }
                                Console.Write($" {tip[i]}"); // Vypíše samotné písmeno nastavenou barvou
                                Console.ResetColor();
                                Console.Write(" ");
                            }
                        } 
                        else // Pokud je nastaven textový režim
                        {
                            for (int i = 0; i < tip.Length; i++) //Cyklus pro vyhodnocení každého písmena ve slově
                            {
                                if (tip[i] == tajneSlovo[i])
                                {
                                    Console.WriteLine($" {tip[i]} - SPRÁVNĚ"); // Jestliže je písmeno na správném místě ve slově
                                }
                                else if (tajneSlovo.Contains(tip[i])) //.Contains(): Jestliže písmeno je vtajném slově
                                {
                                    Console.WriteLine($" {tip[i]} - JINDE");
                                }
                                else
                                {
                                    Console.WriteLine($" {tip[i]} - ŠPATNĚ"); // Jestliže písmeno ve slově vůbec není
                                }
                            }
                        }
                    }
                Console.WriteLine();
                    if (tip == tajneSlovo) // Jestliže hráč uhodl slovo
                    {
                        vyhral = true;
                    }
            }

        Console.WriteLine();
            if (vyhral)
            {
                Console.WriteLine($"Gratulujeme! Uhodli jste slovo {tajneSlovo} na {aktualniPokus}. pokus.");
            }
            else
            {
                Console.WriteLine($"Prohráli jste! Tajné slovo bylo: {tajneSlovo}");
            }
        Console.Write("Stiskněte libovolnou klávesu pro návrat do menu:");
        Console.ReadKey();
    }
    else if (volba == "2")
    {
        barevnyRezim = !barevnyRezim;
    }
    else if (volba == "3")
    {
        Console.Clear();
        Console.WriteLine("=== JAK HRÁT ===");
        Console.WriteLine("Cílem hry je uhodnout tajné 5písmenné slovo na 6 pokusů.");
        Console.WriteLine();
        Console.WriteLine("Vyhodnocení písmen textově po každém pokusu:");
        Console.WriteLine(" SPRÁVNĚ: Písmeno je ve slově a na správném místě.");
        Console.WriteLine(" JINDE: Písmeno ve slově je, ale na jiném místě.");
        Console.WriteLine(" ŠPATNĚ: Písmeno ve slově vůbec není.");
        Console.WriteLine();
        Console.WriteLine("Vyhodnocení písmen barevně po každém pokusu:");
        Console.WriteLine(" ZELENÁ: Písmeno je ve slově a na správném místě.");
        Console.WriteLine(" ŽLUTÁ: Písmeno ve slově je, ale na jiném místě.");
        Console.WriteLine(" ŠEDÁ: Písmeno ve slově vůbec není.");
        Console.WriteLine();
        Console.WriteLine("Speciální funkce:");
        Console.WriteLine(" Zobrazení: V hlavním menu lze přepínat mezi barevným a textovým režimem.");
        Console.WriteLine(" Jak hrát: V hlavním menu lze kliknout na možnost 'Jak hrát' pro zobrazení návodu.");
        Console.WriteLine(" Nápověda: Během hry si můžete odhalit jedno správné písmeno (stojí 1 pokus). Můžete ji použít pouze jednou za hru.");
        Console.WriteLine();
        Console.Write("Stiskněte libovolnou klávesu pro návrat do menu: ");
        Console.ReadKey(); // Počká na stisk jakékoliv klávesy, než se program vrátí zpět do menu.
    }
    else if (volba == "4")
    {
        konecProgramu = true;
    }
    else
    {
        // Zachytí písmena, čísla mimo 1–4 i prázdný vstup
        Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 4.");
        Console.WriteLine("Stiskněte libovolnou klávesu pro návrat do menu: ");
        Console.ReadKey(); // Počká na stisk jakékoliv klávesy, než se program vrátí zpět do menu.
    }
}
Console.Clear();
```

### Uživatelská příručka a ukázka běhu
1. Spusťte konzolový program a stiskněte libovolnou klávesu pro vstup do hlavního menu.
2. V menu vyberte možnost `1` pro spuštění nové hry (případně `2` pro přepnutí mezi barevným a textovým režimem, nebo `3` pro zobrazení pravidel).
3. Zadejte svůj tip – 5písmenné slovo (na velikosti písmen nezáleží). Pokud si nevíte rady, můžete jednou za hru zadat znak `?` pro odhalení jednoho písmene (stojí 1 pokus).
4. Sledujte vyhodnocení jednotlivých písmen a pokuste se slovo uhodnout do 6 pokusů.
5. Po skončení hry stiskněte libovolnou klávesu pro návrat do menu, kde můžete spustit další hru nebo program ukončit volbou `4`.

**Výstup pro hlavní menu:**
<img width="1101" height="167" alt="Snímek obrazovky 2026-12-21 123525" src="https://github.com/user-attachments/assets/2d8c725b-479e-49d6-bd6c-0c1b90d0af7f" />
**Výstup při volbě `1` v hlavním menu:**
<img width="1107" height="103" alt="Snímek obrazovky 2026-12-21 131337" src="https://github.com/user-attachments/assets/862dcc62-8b30-4274-ad22-d56d0f2f8b59" />
**Výstup při volbě `2` v hlavním menu:**
<img width="1092" height="167" alt="Snímek obrazovky 2026-12-21 123601" src="https://github.com/user-attachments/assets/a9eac353-2036-4cff-b32c-53eb2c6d28f0" />
**Výstup při volbě `3` v hlavním menu:**
<img width="1100" height="447" alt="Snímek obrazovky 2026-12-21 123620" src="https://github.com/user-attachments/assets/3632479d-fd4e-481c-b81b-d49696feee6c" />
**Výstup při volbě `4` v hlavním menu:**
<img width="1098" height="70" alt="Snímek obrazovky 2026-12-21 131409" src="https://github.com/user-attachments/assets/dd01c689-6d68-44be-a207-bb08412a74c3" />
**Výstup při zadání slova v barevném režimu:**
<img width="1097" height="203" alt="Snímek obrazovky 2026-12-21 124007" src="https://github.com/user-attachments/assets/4106d6e3-fed4-4e68-b81d-89db33fccee1" />
**Výstup při zadání slova v textovém režimu:**
<img width="1098" height="538" alt="Snímek obrazovky 2026-12-21 123822" src="https://github.com/user-attachments/assets/616b3f74-7f72-49e4-b197-d775b7ce54bd" />
**Výstup po použití `?` pro nápovědu ve hře:**
<img width="1106" height="276" alt="Snímek obrazovky 2026-12-21 124104" src="https://github.com/user-attachments/assets/dcc33158-8053-439e-bb6b-5a010ef75f20" />
**Výstup při chybném vstupu:**
<img width="1111" height="157" alt="Snímek obrazovky 2026-12-21 131047" src="https://github.com/user-attachments/assets/15e50b68-7510-48a3-8c53-b5d8545f9f65" />
**Výstup pro vyhodnocení uhádnutého slova:**
<img width="1091" height="315" alt="Snímek obrazovky 2026-12-21 124026" src="https://github.com/user-attachments/assets/c1c13397-1c0b-4e9a-9634-80d2fbbf55c9" />
**Výstup pří neuhádnutí tajného slova:**
<img width="1110" height="383" alt="Snímek obrazovky 2026-12-21 131211" src="https://github.com/user-attachments/assets/4bff2ce4-8fed-4534-be86-65d58b1cab89" />

### Vyhodnocení etapy a aktualizace plánu

| Oblast | Záznam |
| :--- | :--- |
| **Plán etapy** | Vytvořit základní hratelnou konzolovou verzi hry Wordle pro 5písmenná slova s menu, nápovědou a přepínáním barevného a textového režimu. |
| **Implementace** | Implementována hlavní herní smyčka pro 6 pokusů, slovník 10 slov, ošetření vstupů (`.Trim()`, `.ToUpper()`), nápověda (`?`) a obrazovka s pravidly. |
| **Výsledky testování** | Otestováno na sadě vstupů (správná i chybná délka slova, malá písmena, neplatné volby v menu, opakovaná nápověda). Všechny scénáře proběhly bez pádu aplikace. |
| **Zjištěné problémy a zpětná vazba** | Zjištěno omezení při vyhodnocování duplicitních písmen v tipu (druhé stejné písmeno se obarví žlutě, i když je ve slově jen jednou) a malá slovní zásoba (pouze 10 slov). Zpětná vazba ocenila přehlednost a možnost textového režimu. |
| **Změna původního plánu** | Původní plán rozšiřujeme o možnost volby obtížnosti (délky slova 4, 5 nebo 6 písmen). |
| **Následující krok** | Rozdělení slovníku podle počtu písmen, přidání nabídky výběru délky slova před hrou a zobecnění herní smyčky. |

***

## 2. Etapa
### Co budeme řešit 
Rozdělení slovníku do více sad podle počtu písmen, přidání nabídky pro výběr délky slova (4 až 6 písmen dle výběru) před začátkem hry, úprava "Jak hrát".

### Vstupy a výstupy
| `volbaDelky` | Číslo od `1` do `3` – výběr délky hádaného slova před startem hry (`1` = 4 písmena, `2` = 5 písmen, `3` = 6 písmen). | 

### Datové struktury
```csharp
string[] slova4 = { "BOOK", "TREE", "STAR", "FIRE", "WIND", "MOON", "FISH", "SHIP", "GOLD", "TIME" };
string[] slova5 = { "APPLE", "HOUSE", "TRAIN", "LIGHT", "WORLD", "GHOST", "PLANT", "BRAIN", "WATER", "SMILE" };
string[] slova6 = { "PLANET", "ORANGE", "CASTLE", "FRIEND", "ROCKET", "SUMMER", "WINTER", "BRIDGE", "FOREST", "SILVER" };
string[]? zvolenySlovnik = null;
```
Slovník je nově rozdělen do tří samostatných jednorozměrných polí (`slova4`, `slova5`, `slova6`) podle délky slov. Proměnná `zvolenySlovnik` typu nullable pole (`string[]?`) slouží jako odkaz na sadu slov, kterou si hráč zvolí před začátkem hry – hodnota `null` na začátku indikuje, že výběr ještě neproběhl. Ostatní proměnné a cykly pracují s vlastností `tajneSlovo.Length`, díky čemuž se herní logika i vykreslování automaticky přizpůsobí libovolné zvolené délce bez nutnosti pevných čísel v kódu.

**Příklad uložení tajného slova při volbě délky 6 písmen (`PLANET`):**

| Pozice písmena (pro hráče) | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Index řetězce** | `0` | `1` | `2` | `3` | `4` | `5` |
| **`tajneSlovo`** | `P` | `L` | `A` | `N` | `E` | `T` |

### Rozbor algoritmu (výběr délky slova a zobecnění hry)

Úprava programu ve Fázi 2 spočívá v navazujících krocích:

1. **Rozdělení slovníku podle délky slov:**
   Místo jednoho pevného pole program definuje tři samostatná pole (`slova4`, `slova5`, `slova6`). Před spuštěním samotné hry vytvoříme proměnnou `string[]? zvolenySlovnik = null;`, která zatím neukazuje na žádný slovník (hodnota `null` slouží jako příznak, že hráč ještě neprovedl platný výběr).

```csharp
string[] slova4 = { "BOOK", "TREE", "STAR", "FIRE", "WIND", "MOON", "FISH", "SHIP", "GOLD", "TIME" };
string[] slova5 = { "APPLE", "HOUSE", "TRAIN", "LIGHT", "WORLD", "GHOST", "PLANT", "BRAIN", "WATER", "SMILE" };
string[] slova6 = { "PLANET", "ORANGE", "CASTLE", "FRIEND", "ROCKET", "SUMMER", "WINTER", "BRIDGE", "FOREST", "SILVER" };
```

2. **Vstupní smyčka pro výběr obtížnosti (délky slova):**
   Program vstoupí do cyklu `while (zvolenySlovnik == null)`, který se opakuje tak dlouho, dokud uživatel nezadá platnou volbu:
   * Vypíše nabídku `1` (4 písmena), `2` (5 písmen) a `3` (6 písmen).
   * Načte vstup uživatele a očistí ho od mezer pomocí `.Trim()`.
   * Podmínkou `if - else if` přiřadí do proměnné `zvolenySlovnik` odkaz na odpovídající pole (např. při volbě `"1"` se `zvolenySlovnik` nastaví na `slova4`). Tím se podmínka `zvolenySlovnik == null` stane nepravdivou a cyklus skončí.
   * Pokud uživatel zadá cokoliv jiného (větev `else`), `zvolenySlovnik` zůstane `null`, program vypíše chybovou hlášku a cyklus se spustí znovu.

```csharp
string[]? zvolenySlovnik = null; // Používá se nullable typ, aby bylo možné zkontrolovat, zda byl slovník vybrán
while (zvolenySlovnik == null)
{
    Console.WriteLine("=== VÝBĚR DÉLKY SLOVA ===");
    Console.WriteLine("1. 4 písmena");
    Console.WriteLine("2. 5 písmen");
    Console.WriteLine("3. 6 písmen");
    Console.Write("Vyberte délku slova (1-3): ");
    string volbaDelky = (Console.ReadLine() ?? "").Trim();

    if (volbaDelky == "1") zvolenySlovnik = slova4;
    else if (volbaDelky == "2") zvolenySlovnik = slova5;
    else if (volbaDelky == "3") zvolenySlovnik = slova6;
    else
    {
        Console.Clear();
        Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 3.");
        Console.WriteLine();
    }
}

```

3. **Zobecnění:**
   Z vybraného pole se náhodně vylosuje `tajneSlovo`. Zbytek programu nepoužívá pevné číslo, ale čte aktuální délku přímo z vlastnosti `tajneSlovo.Length`:
   * **Kontrola vstupu:** Podmínka `tip.Length != tajneSlovo.Length` automaticky hlídá 4, 5 nebo 6 znaků podle zvolené sady.
   * **Vykreslování výsledku:** Cyklus `for (int i = 0; i < tip.Length; i++)` projde přesně tolik znaků, kolik má zvolené slovo, a vykreslí barevný nebo 
   * **Nápověda:** Generátor náhodného indexu `nahoda.Next(tajneSlovo.Length)` vybírá pozici písmene přesně v rozsahu délky aktuálního slova.

### Algoritmus
1. Zobrazí úvodní obrazovku s názvem hry a počká na stisk libovolné klávesy.
2. Tři samostatná pole slov podle délky (4, 5 a 6 písmen), generátor náhodných čísel a výchozí nastavení (barevný režim).
3. V hlavní smyčce `while` je menu s volbou pro uživatele (`1`–`4`). Neplatný vstup - chybová hláška a návrat do menu.
4. Při spuštění hry (volba `1`) spustí vnořenou smyčku `while (zvolenySlovnik == null)` a nabídne výběr délky slova (`1` = 4 písmena, `2` = 5 písmen, `3` = 6 písmen). Podle volby na příslušné pole slov, při chybě výběr opakujeme.
5. Ze zvoleného slovníku se vybere náhodně tajné slovo, vynuluje počítadlo pokusů a progam vypíše délku hádaného slova (`tajneSlovo.Length`).
6. V herní smyčce se načítá hráčův tip (ořízne mezery a převede na velká písmena):
   * Pokud hráč zadá `?`, zkontroluje, zda už nápovědu nepoužil. Pokud ne, odhalí jedno náhodné písmeno a pozici, přičteme 1 pokus.
   * Pokud délka tipu neodpovídá délce tajného slova (`tip.Length != tajneSlovo.Length`): hlášení o neplatné volbě a pokus se nepočítá.
   * Platný tip projde znak po znaku cyklem `for` do `tip.Length` (automaticky přizpůsobí 4, 5 i 6 znakům) a porovná s tajným slovem (shoda pozice = zelená / `SPRÁVNĚ`, výskyt jinde = žlutá / `JINDE`, nevyskytuje se = tmavě šedá / `ŠPATNĚ`).
7. Hra končí uhodnutím celého slova nebo vyčerpáním 6 pokusů. Vypíše se výsledek a po stisku klávesy se vrací do hlavního menu.

### Zdrojový kód – Program.cs
```csharp
Console.Clear();
Console.WriteLine("******************************************");
Console.WriteLine("**************** Wordle ******************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.Write("Stiskněte libovolnou klávesu pro vstup do menu:");
Console.ReadKey();

// Slovníky slov uložený v poli
string[] slova4 = { "BOOK", "TREE", "STAR", "FIRE", "WIND", "MOON", "FISH", "SHIP", "GOLD", "TIME" };
string[] slova5 = { "APPLE", "HOUSE", "TRAIN", "LIGHT", "WORLD", "GHOST", "PLANT", "BRAIN", "WATER", "SMILE" };
string[] slova6 = { "PLANET", "ORANGE", "CASTLE", "FRIEND", "ROCKET", "SUMMER", "WINTER", "BRIDGE", "FOREST", "SILVER" };
Random nahoda = new Random(); // Vytvoření generátoru náhodných čísel
bool barevnyRezim = true; // true = barvy, false = text
bool konecProgramu = false;

while (!konecProgramu)
{
    Console.Clear();
    Console.WriteLine("Režim zobrazení: " + (barevnyRezim ? "BAREVNÝ" : "TEXTOVÝ")); // Vypíše do konzole aktuální stav nastavení zobrazení
    Console.WriteLine("1. Hrát hru...");
    Console.WriteLine("2. Změnit zobrazení (Barvy / Text)");
    Console.WriteLine("3. Jak hrát");
    Console.WriteLine("4. Konec");
    Console.Write("Vyberte možnost: ");
    string volba = (Console.ReadLine() ?? "").Trim();  // .Trim() navíc odstraní náhodné mezery před a za vstupem

    if (volba == "1")
    {
        Console.Clear();
        // Nabídka pro výběr délky slova před začátkem hry
        string[]? zvolenySlovnik = null; // Používá se nullable typ, aby bylo možné zkontrolovat, zda byl slovník vybrán
        while (zvolenySlovnik == null)
        {
            Console.WriteLine("=== VÝBĚR DÉLKY SLOVA ===");
            Console.WriteLine("1. 4 písmena");
            Console.WriteLine("2. 5 písmen");
            Console.WriteLine("3. 6 písmen");
            Console.Write("Vyberte délku slova (1-3): ");
            string volbaDelky = (Console.ReadLine() ?? "").Trim();

            if (volbaDelky == "1") zvolenySlovnik = slova4;
            else if (volbaDelky == "2") zvolenySlovnik = slova5;
            else if (volbaDelky == "3") zvolenySlovnik = slova6;
            else
            {
                Console.Clear();
                Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 3.");
                Console.WriteLine();
            }
        }

        Console.Clear();
        // Zde bude kód hry
        string tajneSlovo = zvolenySlovnik[nahoda.Next(zvolenySlovnik.Length)].ToUpper(); // Vybere náhodné slovo z pole a převede ho na velká písmena
        int maxPokusu = 6;
        int aktualniPokus = 0;
        bool vyhral = false;
        bool napovedaPouzita = false;
        Console.WriteLine($"Hádáte slovo na {tajneSlovo.Length} písmen."); // Informace o délce aktuálního slova pro hráče
        Console.WriteLine("Tip: Pro nápovědu zadejte '?' (stojí 1 pokus).");

            while (aktualniPokus < maxPokusu && !vyhral) // Hlavní herní smyčka (dokud nevyhrál nebo nedojde k vyčerpání pokusů)
            {
                Console.Write($"Pokus {aktualniPokus + 1}/{maxPokusu}: ");
                // Načte vstup, odstraní mezery, převede na velká písmena a ošetří prázdný vstup
                string tip = Console.ReadLine()?.Trim().ToUpper() ?? ""; 
                    if (tip == "?")
                    {
                        if (napovedaPouzita)
                            {
                                Console.WriteLine("Nápovědu už jste v této hře vyčerpal!");
                            }
                            else
                            {
                                napovedaPouzita = true;
                                aktualniPokus++;
                                int nahodnyIndex = nahoda.Next(tajneSlovo.Length);
                                Console.WriteLine($"NÁPOVĚDA: Na {nahodnyIndex + 1}. pozici je písmeno '{tajneSlovo[nahodnyIndex]}'.");
                            }
                        continue;
                    }
                    if (tip.Length != tajneSlovo.Length)
                    {
                        Console.WriteLine($"Slovo musí mít přesně {tajneSlovo.Length} písmen!");
                    }
                    else  // Když má slovo správnou délku
                    {
                        aktualniPokus++; 
                        if (barevnyRezim) // Pokud je nastaven barevný režim
                        {   
                            for (int i = 0; i < tip.Length; i++) //Cyklus pro vyhodnocení každého písmena ve slově
                            {
                                if (tip[i] == tajneSlovo[i])
                                {
                                    Console.ForegroundColor = ConsoleColor.DarkGreen; //Jestliže je písmeno na správném místě ve slově
                                }
                                else if (tajneSlovo.Contains(tip[i])) //.Contains(): Jestliže písmeno je vtajném slově
                                {
                                    Console.ForegroundColor = ConsoleColor.DarkYellow;
                                }
                                else
                                {
                                    Console.ForegroundColor = ConsoleColor.DarkGray; // Jestliže písmeno ve slově vůbec není
                                }
                                Console.Write($" {tip[i]}"); // Vypíše samotné písmeno nastavenou barvou
                                Console.ResetColor();
                                Console.Write(" ");
                            }
                        } 
                        else // Pokud je nastaven textový režim
                        {
                            for (int i = 0; i < tip.Length; i++) //Cyklus pro vyhodnocení každého písmena ve slově
                            {
                                if (tip[i] == tajneSlovo[i])
                                {
                                    Console.WriteLine($" {tip[i]} - SPRÁVNĚ"); // Jestliže je písmeno na správném místě ve slově
                                }
                                else if (tajneSlovo.Contains(tip[i])) //.Contains(): Jestliže písmeno je vtajném slově
                                {
                                    Console.WriteLine($" {tip[i]} - JINDE");
                                }
                                else
                                {
                                    Console.WriteLine($" {tip[i]} - ŠPATNĚ"); // Jestliže písmeno ve slově vůbec není
                                }
                            }
                        }
                    }
                Console.WriteLine();
                    if (tip == tajneSlovo) // Jestliže hráč uhodl slovo
                    {
                        vyhral = true;
                    }
            }

        Console.WriteLine();
            if (vyhral)
            {
                Console.WriteLine($"Gratulujeme! Uhodli jste slovo {tajneSlovo} na {aktualniPokus}. pokus.");
            }
            else
            {
                Console.WriteLine($"Prohráli jste! Tajné slovo bylo: {tajneSlovo}");
            }
        Console.Write("Stiskněte libovolnou klávesu pro návrat do menu:");
        Console.ReadKey();
    }
    else if (volba == "2")
    {
        barevnyRezim = !barevnyRezim;
    }
    else if (volba == "3")
    {
        Console.Clear();
        Console.WriteLine("=== JAK HRÁT ===");
        Console.WriteLine("Cílem hry je uhodnout tajné slovo (4 až 6 písmen dle výběru) na 6 pokusů.");
        Console.WriteLine();
        Console.WriteLine("Vyhodnocení písmen textově po každém pokusu:");
        Console.WriteLine(" SPRÁVNĚ: Písmeno je ve slově a na správném místě.");
        Console.WriteLine(" JINDE: Písmeno ve slově je, ale na jiném místě.");
        Console.WriteLine(" ŠPATNĚ: Písmeno ve slově vůbec není.");
        Console.WriteLine();
        Console.WriteLine("Vyhodnocení písmen barevně po každém pokusu:");
        Console.WriteLine(" ZELENÁ: Písmeno je ve slově a na správném místě.");
        Console.WriteLine(" ŽLUTÁ: Písmeno ve slově je, ale na jiném místě.");
        Console.WriteLine(" ŠEDÁ: Písmeno ve slově vůbec není.");
        Console.WriteLine();
        Console.WriteLine("Speciální funkce:");
        Console.WriteLine(" Zobrazení: V hlavním menu lze přepínat mezi barevným a textovým režimem.");
        Console.WriteLine(" Jak hrát: V hlavním menu lze kliknout na možnost 'Jak hrát' pro zobrazení návodu.");
        Console.WriteLine(" Nápověda: Během hry si můžete odhalit jedno správné písmeno (stojí 1 pokus). Můžete ji použít pouze jednou za hru.");
        Console.WriteLine();
        Console.Write("Stiskněte libovolnou klávesu pro návrat do menu: ");
        Console.ReadKey(); // Počká na stisk jakékoliv klávesy, než se program vrátí zpět do menu.
    }
    else if (volba == "4")
    {
        konecProgramu = true;
    }
    else
    {
        // Zachytí písmena, čísla mimo 1–4 i prázdný vstup
        Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 4.");
        Console.WriteLine("Stiskněte libovolnou klávesu pro návrat do menu: ");
        Console.ReadKey(); // Počká na stisk jakékoliv klávesy, než se program vrátí zpět do menu.
    }
}
Console.Clear();
```


### Uživatelská příručka a ukázka běhu
1. Spusťte konzolový program a stiskněte libovolnou klávesu pro vstup do hlavního menu.
2. V menu vyberte možnost `1` pro spuštění nové hry (případně `2` pro přepnutí mezi barevným a textovým režimem, nebo `3` pro zobrazení aktualizovaných pravidel).
3. Zvolte požadovanou délku slova zadáním čísla `1` (4 písmena), `2` (5 písmen) nebo `3` (6 písmen).
4. Zadejte svůj tip odpovídající zvolené délce slova (na velikosti písmen nezáleží). Jednou za hru můžete zadat znak `?` pro odhalení jednoho písmene (stojí 1 pokus).
5. Sledujte vyhodnocení jednotlivých písmen a pokuste se slovo uhodnout do 6 pokusů. Po skončení hry se stiskem klávesy vraťte do menu.

**Výstup menu pro výběr délky slov:**
<img width="1101" height="160" alt="Snímek obrazovky 2026-12-22 084834" src="https://github.com/user-attachments/assets/a307c204-b6b9-45ee-9afd-4b5dde6eeb64" />
**Výstup při volbě `1` v menu pro 4 písmena:**
<img width="1101" height="150" alt="Snímek obrazovky 2026-12-22 084610" src="https://github.com/user-attachments/assets/a4412100-4ea5-4cd1-b7a4-57e4c7b1d089" />
**Výstup při volbě `2` v menu pro 5 písmen:**
<img width="1095" height="107" alt="Snímek obrazovky 2026-12-22 085014" src="https://github.com/user-attachments/assets/33bb8393-6eae-445a-92b8-cb36239ba699" />
**Výstup při volbě `3` v menu pro 6 písmena:**
<img width="1082" height="97" alt="Snímek obrazovky 2026-12-22 085100" src="https://github.com/user-attachments/assets/8ad29dc9-65d8-444f-a311-b1db9125fbee" />
**Výstup při neplatné volbě v menu pro výběr délky slov:**
<img width="1086" height="180" alt="Snímek obrazovky 2026-12-22 092311" src="https://github.com/user-attachments/assets/81e4a3dc-5593-42d9-844d-3fbd82c91fae" />
**Výstup při neplatném tipu:**
<img width="1092" height="202" alt="Snímek obrazovky 2026-12-22 084928" src="https://github.com/user-attachments/assets/0cd49d0f-fee6-4a0d-9e4b-412945963bde" />

### Vyhodnocení etapy a aktualizace plánu
| Oblast | Záznam |
| :--- | :--- |
| **Plán etapy** | Rozdělit slovník podle počtu písmen (4, 5 a 6), přidat nabídku pro výběr délky slova před hrou a zobecnit vykreslování i kontrolu vstupů. |
| **Implementace** | Vytvořena tři pole slov (`slova4`, `slova5`, `slova6`), přidána vstupní smyčka pro výběr délky pomocí `string[]?` a všechny kontroly, nápovědy i cykly mají dynamickou délku `tajneSlovo.Length`. |
| **Výsledky testování** | Otestovány všechny tři úrovně délky slova (4, 5 i 6 písmen), zadávání slov nesprávné délky, neplatné volby při výběru. Vykreslování i vyhodnocení se správně přizpůsobilo. |
| **Zjištěné problémy a zpětná vazba** | Zachyceno varování kompilátoru CS8600 při inicializaci proměnné na `null` (vyřešeno pomocí nullable typu `string[]?`) a upravena hláška při chybném výběru délky. Stále přetrvává omezení u duplicitních písmen a omezení slovníku. |
| **Změna původního plánu** | Možní přidám něco k problému duplicitních písmen. |
| **Následující krok** | Modifikace hry: klasický režim, hra na čas, hard mode. |

***

## 3. Etapa
### Co budeme řešit
* **Výběr herního módu před startem hry:** Hráč si po zvolení délky slova vybírá ze tří variant obtížnosti a pravidel (Klasický mód, Hard Mode, Hra na čas).
* **Hard Mode:** Vynucení dodržování odhalených indicií – všechna již nalezená zelená písmena (na přesných pozicích) i žlutá písmena (kdekoli ve slově) musí být použita v každém dalším pokusu. Porušení pravidla neodečte pokus, ale vyžaduje opravu tipu.
* **Hra na čas:** Zavedení časového limitu 60 sekund na uhodnutí slova pomocí `DateTime.Now`. Před každým tahem se zobrazuje zbývající čas a při jeho vypršení hra automaticky končí.

### Vstupy a výstupy
| Vstup | Popis |
| :--- | :--- |
| `volbaModu` | Číslo od `1` do `3` – výběr herního módu (`1` = Klasický, `2` = Hard Mode, `3` = Hra na čas). |

**Výstupem** je nabídka výběru herního módu a následně aktivní režim (barvy či text) zobrazený ve hře. U **Hry na čas** program před každým pokusem vypisuje zbývající počet sekund (`[Zbývající čas: X s]`). U **Hard Modu** vypisuje konkrétní varování při nedodržení odhalených písmen (např. chybějící písmeno na konkrétní pozici). Na konci hry program rozlišuje tři stavy: výhru, prohru vyčerpáním pokusů a prohru vypršením časového limitu.

```csharp
string herniMod = "";
char[] znamePozice = new char[tajneSlovo.Length];
string zlutaPismena = "";
int casovyLimitSekund = 60;
DateTime casStartu = DateTime.Now;
bool casVyprsel = false;
```

* **`herniMod` (`string`):** Uchovává zvolený režim (`"1"`, `"2"` nebo `"3"`). Prázdný řetězec `""` na začátku slouží jako podmínka pro opakování výběrové smyčky při chybném zadání.
* **`znamePozice` (`char[]`):** Jednorozměrné pole znaků o délce tajného slova pro **Hard Mode**. Na indexech, kde hráč již uhodl správné písmeno (nebo použil nápovědu), je uložen příslušný znak; neuhodnuté pozice mají výchozí hodnotu `'\0'`.
* **`zlutaPismena` (`string`):** Textový řetězec uchovávající bez duplicit všechna písmena, která byla v předchozích tazích vyhodnocena jako přítomná ve slově na jiné pozici.
* **`casStartu` (`DateTime`):** Časové razítko okamžiku spuštění samotné hry, ze kterého se odečítáním od aktuálního času (`DateTime.Now`) počítá zbývající časový limit.

### Rozbor algoritmu (herní módy)
1. **Klasický mód:**
2. **Hard Mode:**
   Pokud je aktivní `herniMod == "2"`, program po zadání slova se správnou délkou provede dvě kontroly ještě předtím, než přičte pokus:
   * **Kontrola přesných pozic (zelená):** Projde pole `znamePozice` od indexu `0` do `tajneSlovo.Length - 1`. Pokud na indexu `i` není prázdný znak `'\0'` a zároveň `tip[i] != znamePozice[i]`, nastaví příznak chyby, upozorní hráče na konkrétní pozici a příkazem `continue` vrátí hráče na začátek zadávání bez ztráty pokusu.
   * **Kontrola obsažených písmen (žlutá):** Projde všechny znaky v řetězci `zlutaPismena` a pomocí metody `.Contains()` ověří, zda je každý z nich obsažen v novém tipu. Při chybě opět vypíše varování a vrátí hráče k novému zadání.
   * **Ukládání nových indicií:** Při vyhodnocení platného pokusu (i při použití nápovědy `?`) program průběžně zapisuje nově odhalená písmena na přesné pozici do `znamePozice[i]` a písmena jinde ve slově přidává do `zlutaPismena`.

3. **Hra na čas:**
   Pokud je aktivní `herniMod == "3"`, program při spuštění hry uloží aktuální čas do `casStartu`. V každém průchodu herní smyčkou vypočítá uplynulý čas pomocí `(DateTime.Now - casStartu).TotalSeconds`. Kontrola probíhá dvakrát:
   * **Před zadáním tipu:** Vypíše zbývající sekundy (pokud je čas `<= 0`, ukončí hru příkazem `break`).
   * **Ihned po odeslání tipu (`Console.ReadLine()`):** Ověří, zda limit nevypršel během psaní slova na klávesnici. Pokud ano, tip se již nevyhodnotí a hra končí prohrou na čas.

### Algoritmus
1. Zobrazíme úvodní obrazovku a po stisku klávesy vstoupíme do hlavního menu.
2. V hlavní smyčce načteme volbu uživatele (`1`–`4`).
3. Při spuštění hry (volba `1`) nejprve v cyklu načteme délku slova (`4`, `5` nebo `6` písmen) a následně ve druhém cyklu zvolíme herní mód (`1` = Klasický, `2` = Hard Mode, `3` = Hra na čas).
4. Náhodně vylosujeme tajné slovo, inicializujeme pole `znamePozice`, řetězec `zlutaPismena` a uložíme počáteční čas `casStartu`.
5. V herní smyčce (dokud zbývají pokusy, hráč nevyhrál a nevypršel čas):
   * V módu *Hra na čas* zkontrolujeme a vypíšeme zbývající čas.
   * Načteme hráčův tip a v módu *Hra na čas* znovu ověříme, zda čas nevypršel během psaní.
   * Pokud hráč zadá `?`, vyhodnotíme nápovědu (v *Hard Modu* uložíme odhalené písmeno do `znamePozice`).
   * Zkontrolujeme délku slova. V *Hard Modu* navíc ověříme dodržení všech zelených i žlutých písmen; při porušení pravidel pokus nepočítáme.
   * Vyhodnotíme tip písmeno po písmenu (barevně nebo textově) a aktualizujeme odhalená písmena pro další tahy v *Hard Modu*.
6. Po skončení smyčky vypíšeme výsledek hry (výhra, prohra na pokusy, nebo vypršení času) a vrátíme se do menu.

```csharp
Console.Clear();
Console.WriteLine("******************************************");
Console.WriteLine("**************** Wordle ******************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.WriteLine("******************************************");
Console.Write("Stiskněte libovolnou klávesu pro vstup do menu:");
Console.ReadKey();

// Slovníky slov uložený v poli
string[] slova4 = { "BOOK", "TREE", "STAR", "FIRE", "WIND", "MOON", "FISH", "SHIP", "GOLD", "TIME" };
string[] slova5 = { "APPLE", "HOUSE", "TRAIN", "LIGHT", "WORLD", "GHOST", "PLANT", "BRAIN", "WATER", "SMILE" };
string[] slova6 = { "PLANET", "ORANGE", "CASTLE", "FRIEND", "ROCKET", "SUMMER", "WINTER", "BRIDGE", "FOREST", "SILVER" };
Random nahoda = new Random(); // Vytvoření generátoru náhodných čísel
bool barevnyRezim = true; // true = barvy, false = text
bool konecProgramu = false;

while (!konecProgramu)
{
    Console.Clear();
    Console.WriteLine("Režim zobrazení: " + (barevnyRezim ? "BAREVNÝ" : "TEXTOVÝ")); // Vypíše do konzole aktuální stav nastavení zobrazení
    Console.WriteLine("1. Hrát hru...");
    Console.WriteLine("2. Změnit zobrazení (Barvy / Text)");
    Console.WriteLine("3. Jak hrát");
    Console.WriteLine("4. Konec");
    Console.Write("Vyberte možnost: ");
    string volba = (Console.ReadLine() ?? "").Trim();  // .Trim() navíc odstraní náhodné mezery před a za vstupem

    if (volba == "1")
    {
        Console.Clear();
        // Nabídka pro výběr délky slova před začátkem hry
        string[]? zvolenySlovnik = null; // Používá se nullable typ, aby bylo možné zkontrolovat, zda byl slovník vybrán
        while (zvolenySlovnik == null)
        {
            Console.WriteLine("=== VÝBĚR DÉLKY SLOVA ===");
            Console.WriteLine("1. 4 písmena");
            Console.WriteLine("2. 5 písmen");
            Console.WriteLine("3. 6 písmen");
            Console.Write("Vyberte délku slova (1-3): ");
            string volbaDelky = (Console.ReadLine() ?? "").Trim();

            if (volbaDelky == "1") zvolenySlovnik = slova4;
            else if (volbaDelky == "2") zvolenySlovnik = slova5;
            else if (volbaDelky == "3") zvolenySlovnik = slova6;
            else
            {
                Console.Clear();
                Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 3.");
                Console.WriteLine();
            }
        }

        // Výběr herního módu (Klasický, Hard Mode, Hra na čas)
        Console.Clear();
        string herniMod = "";

        while (herniMod == "")
        {
            Console.WriteLine("=== VÝBĚR HERNÍHO MÓDU ===");
            Console.WriteLine("1. Klasický mód (bez omezení)");
            Console.WriteLine("2. Hard Mode (odhalená písmena musí být v dalších tipech)");
            Console.WriteLine("3. Hra na čas (limit 60 sekund na uhodnutí)");
            Console.Write("Vyberte mód (1-3): ");
            string volbaModu = (Console.ReadLine() ?? "").Trim();

            if (volbaModu == "1" || volbaModu == "2" || volbaModu == "3")
            {
                herniMod = volbaModu;
            }
            else
            {
                Console.Clear();
                Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 3.");
            }
        }

        Console.Clear();
        // Zde bude kód hry
        string tajneSlovo = zvolenySlovnik[nahoda.Next(zvolenySlovnik.Length)].ToUpper(); // Vybere náhodné slovo z pole a převede ho na velká písmena
        int maxPokusu = 6;
        int aktualniPokus = 0;
        bool vyhral = false;
        bool napovedaPouzita = false;
        // Pomocné proměnné pro Hard Mode a Hru na čas
        char[] znamePozice = new char[tajneSlovo.Length]; // Ukládá zelená písmena na přesných pozicích
        string zlutaPismena = ""; // Ukládá všechna dosud nalezená žlutá písmena
        int casovyLimitSekund = 60;
        DateTime casStartu = DateTime.Now;
        bool casVyprsel = false;

        Console.WriteLine($"Hádáte slovo na {tajneSlovo.Length} písmen."); // Informace o délce aktuálního slova pro hráče
        if (herniMod == "2") Console.WriteLine("Mód: HARD MODE (musíte použít všechna odhalená písmena)."); 
        if (herniMod == "3") Console.WriteLine($"Mód: HRA NA ČAS (máte {casovyLimitSekund} sekund)."); 
        Console.WriteLine("Tip: Pro nápovědu zadejte '?' (stojí 1 pokus).");

            while (aktualniPokus < maxPokusu && !vyhral && !casVyprsel) // Hlavní herní smyčka (dokud nevyhrál nebo nedojde k vyčerpání pokusů nebo nevyprší čas)
            {
                if (herniMod == "3")
                {
                    double uplynulo = (DateTime.Now - casStartu).TotalSeconds;
                    int zbyva = casovyLimitSekund - (int)uplynulo;
                    if (zbyva <= 0)
                    {
                        casVyprsel = true;
                        break;
                    }
                    Console.WriteLine($"[Zbývající čas: {zbyva} s]");
                }

                Console.Write($"Pokus {aktualniPokus + 1}/{maxPokusu}: ");
                // Načte vstup, odstraní mezery, převede na velká písmena a ošetří prázdný vstup
                string tip = Console.ReadLine()?.Trim().ToUpper() ?? ""; 
                if (herniMod == "3" && (DateTime.Now - casStartu).TotalSeconds >= casovyLimitSekund)
                {
                    casVyprsel = true;
                    Console.WriteLine("\nČas vypršel ještě před odesláním slova!");
                    break;
                }

                if (tip == "?")
                {
                    if (napovedaPouzita)
                        {
                            Console.WriteLine("Nápovědu už jste v této hře vyčerpal!");
                        }
                        else
                        {
                            napovedaPouzita = true;
                            aktualniPokus++;
                            int nahodnyIndex = nahoda.Next(tajneSlovo.Length);
                            Console.WriteLine($"NÁPOVĚDA: Na {nahodnyIndex + 1}. pozici je písmeno '{tajneSlovo[nahodnyIndex]}'.");
                            znamePozice[nahodnyIndex] = tajneSlovo[nahodnyIndex];
                        }
                    continue;
                }
                if (tip.Length != tajneSlovo.Length)
                {
                    Console.WriteLine($"Slovo musí mít přesně {tajneSlovo.Length} písmen!");
                    continue; // Přeskočí zbytek smyčky a pokračuje dalším pokusem
                }
                //  Validace pravidel pro Hard Mode před vyhodnocením pokusu
                if (herniMod == "2")
                {
                    bool poruseniHardModu = false;
                    // 1. Kontrola zelených písmen (musí být na stejné pozici)
                    for (int i = 0; i < tajneSlovo.Length; i++)
                    {
                        if (znamePozice[i] != '\0' && tip[i] != znamePozice[i])
                        {
                            Console.WriteLine($"HARD MODE: Na {i + 1}. pozici musí být písmeno '{znamePozice[i]}'!");
                            poruseniHardModu = true;
                        }
                    }
                    // 2. Kontrola žlutých písmen (musí být obsažena kdekoli ve slově)

                    for (int i = 0; i < zlutaPismena.Length; i++)
                    {
                        if (!tip.Contains(zlutaPismena[i]))
                        {
                            Console.WriteLine($"HARD MODE: Slovo musí obsahovat již odhalené písmeno '{zlutaPismena[i]}'!");
                            poruseniHardModu = true;
                        }
                    }

                    if (poruseniHardModu)
                    {
                        continue; // Pokus se nepočítá, hráč musí zadat slovo znovu
                    }
                }
        
                aktualniPokus++; 
                if (barevnyRezim) // Pokud je nastaven barevný režim
                {   
                    for (int i = 0; i < tip.Length; i++) //Cyklus pro vyhodnocení každého písmena ve slově
                    {
                        if (tip[i] == tajneSlovo[i])
                        {
                            Console.ForegroundColor = ConsoleColor.DarkGreen; //Jestliže je písmeno na správném místě ve slově
                            znamePozice[i] = tip[i]; // Uložení zeleného písmene pro Hard Mode
                        }
                        else if (tajneSlovo.Contains(tip[i])) //.Contains(): Jestliže písmeno je vtajném slově
                        {
                            Console.ForegroundColor = ConsoleColor.DarkYellow;
                            if (!zlutaPismena.Contains(tip[i])) zlutaPismena += tip[i]; // Uložení žlutého písmene
                        }
                        else
                        {
                            Console.ForegroundColor = ConsoleColor.DarkGray; // Jestliže písmeno ve slově vůbec není
                        }
                        Console.Write($" {tip[i]}"); // Vypíše samotné písmeno nastavenou barvou
                        Console.ResetColor();
                        Console.Write(" ");
                    }
                } 
                else // Pokud je nastaven textový režim
                {
                    for (int i = 0; i < tip.Length; i++) //Cyklus pro vyhodnocení každého písmena ve slově
                    {
                        if (tip[i] == tajneSlovo[i])
                        {
                            Console.WriteLine($" {tip[i]} - SPRÁVNĚ"); // Jestliže je písmeno na správném místě ve slově
                            znamePozice[i] = tip[i];
                        }
                        else if (tajneSlovo.Contains(tip[i])) //.Contains(): Jestliže písmeno je vtajném slově
                        {
                            Console.WriteLine($" {tip[i]} - JINDE");
                            if (!zlutaPismena.Contains(tip[i])) zlutaPismena += tip[i];
                        }
                        else
                        {
                            Console.WriteLine($" {tip[i]} - ŠPATNĚ"); // Jestliže písmeno ve slově vůbec není
                        }
                    }
                }
                
            Console.WriteLine();
                if (tip == tajneSlovo) // Jestliže hráč uhodl slovo
                {
                    vyhral = true;
                }
            }

        Console.WriteLine();
            if (vyhral)
            {
                Console.WriteLine($"Gratulujeme! Uhodli jste slovo {tajneSlovo} na {aktualniPokus}. pokus.");
            }
            else if (casVyprsel)
            {
                Console.WriteLine($"Prohráli jste! Vypršel čas. Tajné slovo bylo: {tajneSlovo}");
            }
            else
            {
                Console.WriteLine($"Prohráli jste! Tajné slovo bylo: {tajneSlovo}");
            }
        Console.Write("Stiskněte libovolnou klávesu pro návrat do menu:");
        Console.ReadKey();
    }
    else if (volba == "2")
    {
        barevnyRezim = !barevnyRezim;
    }
    else if (volba == "3")
    {
        Console.Clear();
        Console.WriteLine("=== JAK HRÁT ===");
        Console.WriteLine("Cílem hry je uhodnout tajné slovo (4 až 6 písmen dle výběru) na 6 pokusů.");
        Console.WriteLine();
        Console.WriteLine(" KLASICKÝ MÓD: Standardní pravidla bez dalších omezení.");
        Console.WriteLine(" HARD MODE: Všechna odhalená písmena (zelená i žlutá) musíte použít v dalších tipech.");
        Console.WriteLine(" HRA NA ČAS: Na uhodnutí slova máte časový limit 60 sekund.");
        Console.WriteLine();
        Console.WriteLine("Vyhodnocení písmen textově po každém pokusu:");
        Console.WriteLine(" SPRÁVNĚ: Písmeno je ve slově a na správném místě.");
        Console.WriteLine(" JINDE: Písmeno ve slově je, ale na jiném místě.");
        Console.WriteLine(" ŠPATNĚ: Písmeno ve slově vůbec není.");
        Console.WriteLine();
        Console.WriteLine("Vyhodnocení písmen barevně po každém pokusu:");
        Console.WriteLine(" ZELENÁ: Písmeno je ve slově a na správném místě.");
        Console.WriteLine(" ŽLUTÁ: Písmeno ve slově je, ale na jiném místě.");
        Console.WriteLine(" ŠEDÁ: Písmeno ve slově vůbec není.");
        Console.WriteLine();
        Console.WriteLine("Speciální funkce:");
        Console.WriteLine(" Zobrazení: V hlavním menu lze přepínat mezi barevným a textovým režimem.");
        Console.WriteLine(" Jak hrát: V hlavním menu lze kliknout na možnost 'Jak hrát' pro zobrazení návodu.");
        Console.WriteLine(" Nápověda: Během hry si můžete odhalit jedno správné písmeno (stojí 1 pokus). Můžete ji použít pouze jednou za hru.");
        Console.WriteLine();
        Console.Write("Stiskněte libovolnou klávesu pro návrat do menu: ");
        Console.ReadKey(); // Počká na stisk jakékoliv klávesy, než se program vrátí zpět do menu.
    }
    else if (volba == "4")
    {
        konecProgramu = true;
    }
    else
    {
        // Zachytí písmena, čísla mimo 1–4 i prázdný vstup
        Console.WriteLine("Neplatná volba! Zadejte číslo 1 až 4.");
        Console.WriteLine("Stiskněte libovolnou klávesu pro návrat do menu: ");
        Console.ReadKey(); // Počká na stisk jakékoliv klávesy, než se program vrátí zpět do menu.
    }
}
Console.Clear();
```

### Uživatelská příručka a ukázky běhu
1. Spusťte program a stiskem libovolné klávesy přejděte do hlavního menu.
2. Zadejte `1` pro spuštění hry.
3. Vyberte délku hádaného slova (`1` = 4 písmena, `2` = 5 písmen, `3` = 6 písmen).
4. Vyberte herní mód zadáním čísla `1` až `3`:
   * **1 – Klasický mód:** Hrajete podle standardních pravidel bez časového či jiného omezení.
   * **2 – Hard Mode:** Každé písmeno, které již bylo označeno zeleně nebo žlutě (včetně písmena z nápovědy), musíte v dalších tipech znovu použít (zelená na stejném místě, žlutá kdekoli ve slově).
   * **3 – Hra na čas:** Na uhodnutí slova máte přesně 60 sekund. Sledujte odpočet před každým pokusem.
5. Zadáváním slov (nebo `?` pro nápovědu) se pokuste uhodnout tajné slovo do 6 pokusů. Po skončení hry se libovolnou klávesou vraťte do menu.

**Výstup po kliknutí na "Jak hrát":**
<img width="1088" height="525" alt="Snímek obrazovky 2026-12-23 095704" src="https://github.com/user-attachments/assets/501de359-722f-44ff-9e48-8f5dad9f8d7a" />
**Výstup menu pro výběr herního módu:**
<img width="1096" height="146" alt="Snímek obrazovky 2026-12-23 094808" src="https://github.com/user-attachments/assets/803fa07a-b7ff-4e5b-917e-38115f28be0d" />
**Výstup při volbě `1` v menu pro klasický mód:**
<img width="1092" height="177" alt="Snímek obrazovky 2026-12-23 094836" src="https://github.com/user-attachments/assets/ccb06d70-176b-4bec-87b7-ec0e62432295" />
**Výstup při volbě `2` v menu pro Hard Mode:**
<img width="1102" height="131" alt="Snímek obrazovky 2026-12-23 094904" src="https://github.com/user-attachments/assets/dde05b2d-61af-43f5-977a-1e1f601930f8" />
**Výstup při volbě `3` v menu pro hru na čas:**
<img width="1098" height="253" alt="Snímek obrazovky 2026-12-23 095745" src="https://github.com/user-attachments/assets/046284aa-5537-4ccf-94b5-2fe95ac97e4e" />
**Výstup při neplatné volbě v menu pro výběr herního módu:**
<img width="1098" height="152" alt="Snímek obrazovky 2026-12-23 095920" src="https://github.com/user-attachments/assets/15344ffb-eb98-4d6c-8285-3cfd1ed9b342" />
**Výstup při neplatném tipu v Hard Mode:**
<img width="1102" height="232" alt="Snímek obrazovky 2026-12-23 095621" src="https://github.com/user-attachments/assets/44c3243f-e514-47d9-8372-c1dabd8ab6ce" />
**Výstup při vypršení času v hře na čas:**
<img width="1096" height="507" alt="Snímek obrazovky 2026-12-23 095855" src="https://github.com/user-attachments/assets/c2fb752a-e78d-452b-b716-b4a77e2809ee" />

### Vyhodnocení etapy a možnosti budoucího rozšíření
| Oblast | Záznam |
| :--- | :--- |
| **Plán etapy** | Rozšířit hru o výběr ze tří herních módů (Klasický mód, Hard Mode a Hra na čas) a zapracovat jejich pravidla do herní smyčky. |
| **Implementace** | Přidána nabídka výběru módu před hrou, implementována kontrola povinných písmen pro Hard Mode pomocí pole `znamePozice` a řetězce `zlutaPismena` a zaveden 60sekundový odpočet pomocí `DateTime.Now`. |
| **Výsledky testování** | Otestovány všechny tři herní módy – ověřeno blokování neplatných tahů v Hard Modu (bez odečtu pokusu), zahrnutí písmene z nápovědy do povinných indicií i ukončení hry při vypršení časového limitu. |
| **Zjištěné problémy a zpětná vazba** |  Stále přetrvává omezení u duplicitních písmen a omezení slovníku. |
| **Návrhy na budoucí vylepšení** | <ul><li>**Načítání slovníku z externího souboru (`.txt`):** Rozšíření slovní zásoby na stovky slov a kontrola, zda hráč zadává existující slovo.</li><li>**Statistiky a historie her:** Ukládání počtu odehraných her, úspěšnosti a série výher (win streak) do souboru.</li><li>**Přesné vyhodnocení duplicitních písmen:** Úprava algoritmu porovnávání tak, aby správně počítal přesný výskyt opakujících se písmen ve slově i v Hard Modu.</li><li>**Nastavitelná obtížnost časového limitu:** Přizpůsobení limitu podle délky slova (např. 45 s pro 4 písmena, 60 s pro 5 písmen, 75 s pro 6 písmen).</li></ul> |

***
