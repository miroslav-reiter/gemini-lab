# 🔁 Prompt na import kontextu do Gemini

Túto šablónu vložte do zdrojového asistenta, napríklad ChatGPT alebo Claude. Výsledok si skontrolujte a až potom preneste do Gemini. Ak funkcia importu pamäte nie je dostupná, skontrolovaný text možno použiť ako kontext nového četu. Taký čet nie je dôkazom trvalého uloženia pamäte.

## 📋 Kopírovateľný prompt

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

## ✅ Kontrola pred prenosom

1. Odstráňte citlivé údaje, prihlasovacie údaje a údaje tretích osôb
2. Vyčiarknite nepodložené domnienky, vymyslené dátumy a neaktuálne pravidlá
3. Skontrolujte, že v súhrne nie sú organizačné informácie, ktoré sa nemajú prenášať mimo pôvodného účtu
4. Import otestujte na [fiktívnom príklade](cvicenia/kontext_vzor.md)
5. Rozdiel medzi importovaním pamäte a histórie overte v [pomoci Google](https://support.google.com/gemini/answer/16868299)
