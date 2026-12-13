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

## ⌨️ Praktické ovládanie Gemini

![Mapa rozhrania Google Gemini z prezentácie](ai_obrazky/gemini_mapa_rozhrania.png)

| Prvok | Kedy ho použiť |
| --- | --- |
| Nový čet | Pri zmene témy alebo keď staré zadania nemajú ovplyvniť odpoveď |
| História | Pri pokračovaní v už rozpracovanej úlohe |
| Príloha | Keď má model pracovať s konkrétnym súborom alebo obrázkom |
| Deep Research | Keď úloha vyžaduje rešerš z viacerých zdrojov a následnú kontrolu citácií |
| Gems | Keď sa pravidlá zadania opakujú, ale jeho vstup sa mení |

Pri porovnávaní správ si zapíšte použitý účet, prílohy a znenie zadania. Funkcie, ktoré na konkrétnom účte nevidíte, nenahrádzajte odhadom podľa staršej snímky rozhrania.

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
