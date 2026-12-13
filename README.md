# 🤖 Praktické používanie Google Gemini

Pripravil som praktický repozitár k online kurzu [Google Gemini AI I. Začiatočník](https://www.vita.sk/online-kurz-google-gemini-ai-i-zaciatocnik/). Ukazujem v ňom, ako používať Gemini na tvorbu textov, analýzu podkladov, rešerš a opakované pracovné úlohy. Súčasťou sú samostatné cvičenia, vzorové dáta a prompt na prenos kontextu medzi asistentmi.

## 📌 Čo je Google Gemini

Google Gemini je AI asistent na prácu s textom, obrázkami, súbormi a ďalšími podkladmi. Na webe sa dá používať bez inštalácie. Dostupnosť ďalších funkcií závisí od zariadenia, typu účtu a nastavení organizácie. Odpoveď je pracovný návrh, nie náhrada kontroly faktov ani rozhodnutia človeka.

## 🔀 Základný pracovný postup

```text
CIEĽ + KONTEXT + VSTUPY + OBMEDZENIA + FORMÁT + KONTROLA
```

Namiesto „Zhrň objednávky“ je užitočnejšie zadať: „Z priloženého CSV spočítaj schválené objednávky podľa oddelenia. Vráť tabuľku so sumami v eurách a vypíš ID vyradených riadkov. Chýbajúce hodnoty označ, nenahrádzaj ich nulou.“ Výsledok sa dá skontrolovať proti zdrojovým riadkom. Ak nesedí súčet, opravte najprv výpočet namiesto prepisovania celej odpovede.

## 🧩 Ako prispôsobiť prácu v Gemini

| Možnosť | Na čo slúži | Príklad |
| --- | --- | --- |
| Prompt | Jednorazová úloha s vlastnými vstupmi | Skrátiť návrh e-mailu bez zmeny termínu |
| Šablóna promptu | Prenosné zadanie s vymeniteľným vstupom | Spracovať mesačný prehľad objednávok z nového CSV |
| Gem | Vlastný asistent s opakovateľnými pokynmi | Kontrolovať rovnaké položky v každom redakčnom podklade |
| Pripojená služba | Použitie povoleného zdroja, ak ho účet sprístupňuje | Pracovať s konkrétnym dokumentom na Disku namiesto kopírovania celej zložky |

## 🎯 Praktické oblasti použitia Gemini

1. Pripraviť osnovu článku, e-mail alebo interné oznámenie
2. Zhrnúť dokument a vypísať otvorené otázky na overenie
3. Skontrolovať tabuľku a vysvetliť rozdiel medzi súčtami
4. Pripraviť plán rešerše a porovnať dôveryhodnosť zdrojov
5. Spracovať poznámky z porady na úlohy, termíny a zodpovednosti
6. Vysvetliť nejasný text alebo prvok na obrázku
7. Pripraviť pracovný checklist a uložiť opakovateľný postup do šablóny alebo Gemu
8. Preniesť vybraný pracovný kontext z ChatGPT alebo Claude bez celej histórie

## ⌨️ Používateľské rozhranie Gemini

![Snímka používateľského rozhrania Gemini so 16 označenými prvkami](ai_obrazky/gemini_pouzivatelske_rozhranie.png)

*Snímka z prezentácie. Údaje účtu, história konverzácií a poloha sú skryté.*

![Mapa rozhrania Google Gemini z prezentácie](ai_obrazky/gemini_mapa_rozhrania.png)

Mapa z [prezentácie](materials/google_gemini_i_zaciatocnik.pdf) rozdeľuje rozhranie na päť častí: ľavý panel, čet, nástroje, prepojené aplikácie a prácu s odpoveďou.

### Ľavý panel: konverzácie, Gems a nastavenia

| Prvok | Čo robí a kedy sa hodí |
| --- | --- |
| Nový čet | Otvorí samostatnú konverzáciu. Hodí sa pri zmene témy, keď nechcete pokračovať v zadaní z otvoreného četu |
| Nedávne konverzácie | Umožňujú nájsť a znovu otvoriť rozpracovaný čet. Napríklad sa vrátite k osnove článku a nadviažete na už dohodnutú štruktúru |
| Gems | Sprístupňujú vlastných asistentov pre opakované úlohy. Napríklad môžete mať Gem, ktorý po každej porade vypíše rozhodnutia a otvorené úlohy v rovnakom formáte |
| Nastavenia, aktivita a pomocník | Slúžia na správu nastavení a dostupnej histórie alebo na overenie, prečo niektorá funkcia na účte nie je dostupná |

### Čet: vstupný riadok, model a prílohy

| Prvok | Čo robí a kedy sa hodí |
| --- | --- |
| Vstupný riadok | Sem patrí zadanie, potrebný kontext, obmedzenia a požadovaný formát. Pri dlhšom zadaní sa oplatí oddeliť vstupné údaje od pokynov |
| Výber modelu | Ak je prepínač dostupný, umožňuje prispôsobiť model úlohe. Pri krátkom prepise môže byť dôležitejšia rýchlosť, pri analýze viacerých podkladov dôkladnosť |
| Prílohy a multimodalita | K textovému zadaniu môžete pridať napríklad fotku, PDF alebo tabuľku. Uveďte, čo má Gemini v prílohe nájsť a o ktoré údaje sa má pri odpovedi oprieť |
| Hlas a Gemini Live | Hlasový vstup slúži na nadiktovanie zadania. Gemini Live sa hodí na priebežný rozhovor, napríklad pri nácviku prezentácie, ak ho zariadenie a účet podporujú |

### Nástroje a prepojené aplikácie

| Prvok | Čo robí a kedy sa hodí |
| --- | --- |
| Canvas | Pracovná plocha na tvorbu a úpravu obsahu. Hodí sa napríklad pri postupnej úprave dlhšieho textu alebo kódu |
| Deep Research | Pomáha pripraviť plán rešerše a spracovať zistenia z viacerých zdrojov. Pred spustením skontrolujte rozsah a po dokončení otvorte kľúčové citácie |
| Google aplikácie | Prepojené služby ako Gmail, Disk, Dokumenty alebo Tabuľky môžu podľa účtu sprístupniť relevantné podklady. Napríklad zhrniete povolený dokument z Disku bez kopírovania celej zložky |

### Práca s odpoveďou

1. Spresnite výsledok ďalším pokynom, napríklad skráťte iba úvod a ponechajte pôvodné fakty
2. Overte čísla v podklade, dátumy v pôvodnom dokumente a citácie otvorením zdroja
3. Skopírujte, exportujte alebo zdieľajte iba skontrolovaný výsledok a len s určenými príjemcami

Dostupnosť prvkov závisí od zariadenia, účtu a nastavení organizácie. Rozloženie a názvy v aplikácii sa môžu líšiť od snímok v prezentácii.

### Základné klávesové skratky

| Funkcia | Microsoft Windows | macOS |
|---|---|---|
| Otvorenie nového četu | `Ctrl + Shift + O` | Overte v ponuke Gemini |
| Vyhľadávanie v četoch | `Ctrl + Shift + K` | Overte v ponuke Gemini |
| Otvorenie alebo zatvorenie bočného panela | `Ctrl + \` | Overte v ponuke Gemini |
| Prechod do vstupného poľa | `Shift + Esc` | Overte v ponuke Gemini |
| Spustenie alebo zastavenie diktovania | `Ctrl + Shift + D` | Overte v ponuke Gemini |
| Prepnutie modelu | `Ctrl + Shift + M` | Overte v ponuke Gemini |
| Zobrazenie klávesových skratiek | `Ctrl + /` | Otvorte ponuku Gemini |

### Práca vo vstupnom poli Gemini

| Funkcia | Microsoft Windows | macOS |
|---|---|---|
| Odoslanie správy | `Enter` | `Enter` |
| Nový riadok bez odoslania | `Shift + Enter` | `Shift + Enter` |
| Zrušenie aktuálnej akcie podľa stavu vstupného poľa | `Esc` | Overte v ponuke Gemini |

**Poznámka:** Skratky pre Windows vychádzajú zo snímky ponuky webovej aplikácie [Google Gemini](https://gemini.google.com/). Na macOS si skratky aplikácie overte priamo v ponuke **Klávesové skratky** (*Keyboard shortcuts*). Kombinácie so `Ctrl` nenahrádzajte automaticky klávesom `Cmd`. Dostupnosť môže závisieť od prehliadača, rozloženia klávesnice a účtu.

## 💳 Tarify Google Gemini a ceny na Slovensku

Mesačné ceny pre osobné účty v eurách podľa [slovenského cenníka Google Gemini](https://gemini.google/sk/subscriptions/?hl=sk), overené 13. 12. 2026.

| Tarifa | Mesačná cena | Čo dáva zmysel |
| --- | ---: | --- |
| Gemini bez predplatného | 0 € | Začať s četom, promptmi a bežnými úlohami, ak základné limity stačia |
| Google AI Plus | 4,99 € | Najlacnejší platený krok, ak pri pravidelnej práci narážate na bezplatné limity. Google uvádza dvojnásobné limity oproti bezplatnej tarife a 400 GB úložiska |
| Google AI Pro | 21,99 € | Na každodennú prácu s dokumentmi, rešeršami a aplikáciami Google, keď už Plus nestačí. Google uvádza štvornásobné limity oproti bezplatnej tarife a 5 TB úložiska |
| Google AI Ultra 5× | 99,99 € | Pri náročnej tvorbe alebo práci vo veľkom objeme, ak limity Pro pravidelne brzdia prácu |
| Google AI Ultra 20× | 219,99 € | Pri vysokom objeme práce, ak nestačí ani Ultra 5× a vyššie limity sa preukázateľne oplatia |

**Moje odporúčanie:** Osobne používam **Google AI Pro s 5 TB úložiska za 9,99 € mesačne**. Pri výbere zohľadňujem aj možnosti a výhody, ktoré mám k dispozícii ako študent a lektor. Ak ste študent, lektor alebo učiteľ, overte si ponuku pre svoj účet. Suma 9,99 € je cena zobrazená na mojom účte, nie bežná cena pre každého.

![Profil používateľa s označením Pro; e-mail je skrytý](ai_obrazky/google_ai_pro_profil.png)

![Google AI Pro s 5 TB za 9,99 € mesačne na osobnom účte](ai_obrazky/google_ai_pro_osobna_tarifa.png)

**Ak vyberáte tarifu bez individuálnej ponuky:** Začal by som bezplatnou tarifou. Ak chýba len viac priestoru na bežnú prácu v Gemini, zvolil by som Plus. Pro by som vybral pri každodennej práci s dokumentmi alebo rešeršami, ak sa limity Plus opakovane míňajú. Ultra má zmysel až po zmeraní toho, koľko práce kvôli limitom Pro skutočne stojí.

Pred objednaním skontrolujte cenu po prihlásení, prípadnú akciu a dostupnosť funkcií. Osobné tarify nezamieňajte s [firemným Google Workspace](https://workspace.google.com/intl/sk/pricing.html) ani s [účtovaním Gemini API](https://ai.google.dev/gemini-api/docs/pricing).

## 🧪 Praktické cvičenia

| Cvičenie | Zadanie | Kontrola výsledku |
| --- | --- | --- |
| [Inštalácia a prvé použitie](cvicenie_01_instalacia_a_prve_pouzitie.md) | Navrhnúť postup 15-minútovej porady a spresniť ho druhým pokynom | Tri kroky, súčet 15 minút a žiadne vymyslené mená |
| [Prompty a kontrola](cvicenie_02_prompty_a_kontrola.md) | Porovnať všeobecné zadanie s presným zadaním pre e-mail | Predmet a telo správy, správny čas, žiadny vymyslený odkaz |
| [Prílohy, rešerš a Gems](cvicenie_03_prilohy_vyskum_a_gems.md) | Spracovať [vzorové objednávky](cvicenia/objednavky_vzor.csv) a vyskúšať opakovateľné pravidlá | Súčet 100 € a vyradené záznamy O003 a O005 |
| [Tvorba článku](cvicenie_04_tvorba_clanku.md) | Pripraviť osnovu, úvod, SEO návrhy a kontrolu textu | Odlišné kapitoly a označené tvrdenia na overenie |
| [Export a import](cvicenie_05_export_a_import.md) | Preniesť [fiktívny kontext](cvicenia/kontext_vzor.md) pomocou [importného promptu](priklady_prompty_import_kontextu.md) | Zachované pravidlo pre predmet e-mailu bez vymysleného termínu |

## 🔒 Bezpečnosť a prenositeľnosť

### Ochrana údajov a kontrola výstupu

1. Používajte účet určený pre daný typ práce a overte si, čo na ňom povoľuje organizácia
2. Neposielajte heslá, prístupové tokeny, osobné údaje klientov ani neverejné zmluvy
3. Pred nahratím súboru skontrolujte aj skryté hárky, komentáre, metadáta a prípadné identifikátory v názve súboru
4. Pri práci s prepojenou službou použite len podklady potrebné na úlohu a nezdieľajte výsledok automaticky
5. Sumy overte zo vstupov, citácie otvorte a dôležité závery potvrďte z pôvodného zdroja
6. Pri rozšíreniach tretích strán skontrolujte vydavateľa a rozsah oprávnení, najmä prístup k histórii a obsahu stránok

**Príklad:** Na porovnanie nákladov podľa oddelenia stačí kópia CSV s anonymnými identifikátormi, cenou a stavom objednávky. Mená objednávateľov, ich e-maily a interné poznámky pri výpočte netreba.

### Prenos práce medzi asistentmi

1. Uchovávajte zadania a pravidlá v čitateľnom Markdown alebo obyčajnom texte, dáta v samostatnej prílohe
2. Pred prenosom oddeľte trvalé pokyny, aktuálny stav projektu a jednorazové požiadavky
3. Preneste len schválený súhrn, nie celý archív, ak úloha nepotrebuje históriu
4. Pri prenose Gemu uložte samostatne jeho pokyny a podklady, pretože prílohy, prepojenia a oprávnenia sa neprenesú samotným skopírovaním textu
5. Ak natívny import nie je dostupný, vložte schválený súhrn do nového četu a nepovažujte to za trvalé uloženie pamäte
6. Po prenose zopakujte jedno zadanie na rovnakom vstupe a porovnajte kritériá výsledku, nie doslovné znenie odpovede

**Príklad:** Asistent má zachovať pravidlo, že predmet e-mailu začína názvom projektu v hranatej zátvorke. Ak v prenesenom kontexte chýba termín, správny výsledok ho označí ako neznámy. Nevymyslí ho ani nepreberie dátum z nesúvisiacej konverzácie.

## 🔁 Vzorový prompt na import konverzačnej pamäte

Tento prompt skopírujte do zdrojového asistenta, napríklad ChatGPT alebo Claude. V Gemini sa potom používa skontrolovaný súhrn z odpovede, nie samotný prompt.

```text
Pomáhaš mi importovať kontext z jedného asistenta s umelou inteligenciou do druhého. Tvojou úlohou je prejsť naše minulé konverzácie a zhrnúť, čo o mne vieš.

Vo výstupe nepoužívaj žiadne zámená prvej osoby (ja, môj, mňa, moje) ani druhej osoby (ty, tvoj, teba, tvoje). Namiesto toho hovor o osobe, o ktorej si sa učil, ako o „používateľovi“ alebo použi neutrálne vyjadrenie.

Ak je to možné, zachovaj slová používateľa doslovne, najmä v prípade inštrukcií a preferencií.

Kategórie (výstup v tomto poradí):
1. Demografické údaje: preferované mená, povolanie, vzdelanie a oblasť, kde žijem.
2. Záujmy a preferencie: čomu sa trvale a aktívne venujem (nevychádzaj len z vlastníctva určitých vecí či jednorazových nákupov).
3. Vzťahy: potvrdené trvalé vzťahy.
4. Udalosti, projekty a plány s dátumami: záznam významných nedávnych aktivít.
5. Inštrukcie: pravidlá, ktoré som ti výslovne prikázal(a) dodržiavať v budúcnosti, „vždy rob X“, „nikdy nerob Y“ a opravy tvojho správania. V súhrne uveď iba pravidlá z uložených zmienok, nie z konverzácií.

Formát:
Obsah prezentuj v označenej sekcii rozdelený podľa kategórií uvedených vyššie. Snaž sa jednotlivé záznamy podložiť doslovnými citátmi z mojich pokynov. Každý záznam naformátuj takto:
* Používateľ(ka) sa volá <meno>.
    * Dôkaz: Používateľ(ka) povedal(a) „volaj ma <meno>“. Dátum: [RRRR-MM-DD].

Výstup:
- Vypíš IBA požadované informácie. Nepridávaj žiadnu konverzačnú vatu, úvodný text ani záverečné pozdravy.

Na záver doplň vetu „Importované zo služby <názov>“, kde názov je ChatGPT, Claude, Grok atď. Musí to byť úplne posledný text v tvojej odpovedi.
```

### Krátky návod

1. Skopírujte blok vyššie pomocou ikony v pravom hornom rohu a vložte ho do četu v ChatGPT alebo Claude
2. V získanom súhrne opravte nepresnosti a odstráňte citlivé údaje, údaje tretích osôb a jednorazové detaily, ktoré netreba prenášať
3. Ak je natívny import pamäte na účte dostupný, vložte schválený súhrn do poľa na import pamäte podľa [oficiálneho návodu Google](https://support.google.com/gemini/answer/16868299?hl=sk)
4. Na Slovensku podľa dokumentácie Google natívny import zatiaľ nie je dostupný. Súhrn vložte do nového četu v Gemini ako kontext tejto konverzácie. Nejde o trvalé uloženie pamäte ani o import celej histórie

## 📚 Oficiálne zdroje a dokumentácia Gemini

1. [Google Gemini na webe](https://gemini.google.com/)
2. [Google Gemini pre počítač](https://gemini.google/desktop/)
3. [Používanie Gemini a mobilné aplikácie](https://support.google.com/gemini/answer/13275745)
4. [Správa konverzácií](https://support.google.com/gemini/answer/13666746)
5. [Nahrávanie a analýza súborov](https://support.google.com/gemini/answer/14903178)
6. [Deep Research](https://support.google.com/gemini/answer/15719111)
7. [Gems](https://support.google.com/gemini/answer/15146780)
8. [Import z iných platforiem AI](https://support.google.com/gemini/answer/16868299)
9. [Ochrana súkromia v Gemini](https://support.google.com/gemini/answer/13594961)

## 🗂️ Materiály k online kurzu

1. [Prezentácia Google Gemini I. Začiatočník](materials/google_gemini_i_zaciatocnik.pdf)
2. [Obrázky a schémy z prezentácie](ai_obrazky/)
3. [Vzorové podklady k cvičeniam](cvicenia/)
4. [Kopírovateľný prompt na import kontextu](priklady_prompty_import_kontextu.md)
