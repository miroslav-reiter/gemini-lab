# 🔁 Cvičenie 05: Export a import pracovného kontextu

**Vstup:** [Fiktívny kontext](cvicenia/kontext_vzor.md) a [importný prompt](priklady_prompty_import_kontextu.md).

1. Vytvorte krátku cvičnú konverzáciu v zdrojovom asistentovi iba s fiktívnym vstupom
2. Použite pripravený prompt na vytvorenie prenosného súhrnu
3. Odstráňte údaje, ktoré nový asistent nepotrebuje, a skontrolujte, či formulácie stále platia
4. Ak je dostupný import pamäte v Gemini, použite schválený súhrn; inak ho vložte do nového četu ako kontext tejto konverzácie
5. Požiadajte Gemini, aby zopakovalo iba doložené pravidlá a označilo jednu neznámu vec
6. Na uchovanie upraviteľného súhrnu použite Markdown, na čítanie s pevným vzhľadom použite PDF

**Samokontrola:** Gemini zachová pravidlo pre predmet e-mailu a nevymyslí chýbajúci termín. Úspech v jednom čete nepreukazuje, že sa kontext uložil natrvalo. Import pamäte a samostatný import histórie sú dve rôzne funkcie podľa [pomoci Google](https://support.google.com/gemini/answer/16868299).
