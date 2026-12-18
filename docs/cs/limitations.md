# Omezení Bubble Level & Inclinometer

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno podle obchodů 2026-11-27.

## Jak přesná je aplikace Bubble Level & Inclinometer?

Popisy v obchodech neuvádějí pro Bubble Level & Inclinometer žádný údaj o přesnosti. README repozitáře uvádí, že moderní telefony (z roku 2020 a novější) mohou po správné kalibraci dosáhnout přibližně 0.1 až 0.3 stupně, což je srovnatelné s mnoha běžnými spotřebitelskými vodováhami. Berte to jako odhad vývojáře, ne jako certifikovanou toleranci.

## Je dost přesná pro profesionální stavebnictví?

Ne tam, kde platí velmi úzké tolerance. README říká, že pro profesionální stavebnictví vyžadující přesnost přibližně 0.02 stupně se stále doporučuje samostatný laserový nivelační přístroj.

## Kdy je měření nespolehlivé?

- Před kalibrací. Oba popisy v obchodech uvádějí průvodce kalibrací o 180 stupňů jako základ pro důvěru v měření.
- Po nasazení nebo sundání obalu telefonu bez přepnutí profilu. Popis na Google Play říká, že uložené profily existují proto, aby obal nesnížil přesnost.
- Když je ukazatel spolehlivosti nízko. Ukazatel se počítá z kolísání senzoru.
- Když se liší samotný telefon. README spojuje přesnost s akcelerometrem a gyroskopem zařízení.

## Jakou nejmenší toleranci můžu nastavit?

Nejmenší tolerance v Bubble Level & Inclinometer je 0.1 stupně. Tolerance uvedené na Google Play jsou 0.1, 0.2, 0.5 a 1.0 stupně. README zmiňuje rozsah až do 5 stupňů; popis v obchodě ne, a proto se tyto stránky řídí obchodem.

## Kolik historie aplikace uchovává?

Bubble Level & Inclinometer uchovává 500 záznamů měření. Pokud potřebujete delší záznam, exportujte historii do CSV.

## Je měření sklonu fotoaparátem geodetické měření?

Ne. Popis na Google Play uvádí, že režim Camera měří "the slope you can see" (sklon, který vidíte) u střechy, rampy nebo svahu. Zdroje pro něj neuvádějí žádný údaj o přesnosti.

## Znamená předvolba sklonu, že moje rampa nebo schody splňují předpisy?

Ne. Předvolby, například rampa ADA 1:12 a schody 35 stupňů, dávají cílovou hodnotu a údaj, jak daleko od ní jste ("how far off"). Zdroje netvrdí, že aplikace potvrzuje shodu s jakoukoli normou.

## Co zdroje neuvádějí?

- Minimální verze iOS a Androidu nejsou v popisu v obchodě uvedeny.
- Velikost ke stažení není v popisu v obchodě uvedena.
- Počet jazyků rozhraní není v popisu v obchodě uveden.

## Kdy je lepší použít jiný nástroj?

Klasická vodováha nebo samostatný laserový nivelační přístroj je lepší volba, když práce vyžaduje užší toleranci, než jakou dává senzor telefonu, jak poznamenává README.

Viz [funkce](features.md) a [soukromí](privacy.md).
