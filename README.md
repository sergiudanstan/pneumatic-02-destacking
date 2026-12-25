# 02 Destacking: destivuitor pneumatic de panouri

> Model CAD 3D la mărime reală, după un exemplu din cartea Festo *99 examples of pneumatic applications*. Desenele din carte nu sunt incluse; geometria și dimensiunile sunt refăcute de la zero, iar componentele cumpărate sunt simplificate, nu modele Festo oficiale.
>
> Este un concept. Nu a fost construit sau certificat. O persoană calificată trebuie să verifice proiectul înainte de orice utilizare.

![Vedere generală](images/overview.png)

Banda verde aduce stiva până la senzor. Patru ventuze iau panoul de sus, axul fără tijă îl mută 1000 mm, iar banda cu pinteni îl duce mai departe cu un pas de 800 mm.

**[Film MP4](https://github.com/sergiudanstan/pneumatic-02-destacking/releases/download/film-1/02-destacking.mp4)**, înregistrat din simularea interactivă.

![Cadru din simulare](images/try-it.png)

![Ciclul de lucru](images/cycle.png)

## Componente (numerele din carte)

| Nr. | Componentă | În model |
|---|---|---|
| 1 | Stivă de panouri | 2 stive × 16 panouri PAL, 800 × 600 × 18 mm |
| 2, 3 | Bandă și role de susținere | lățime 700 mm, 13 role Ø60 |
| 4 | Braț de aspirație | 680 mm, traverse reglabile cu manete |
| 5 | Senzori | barieră optică la stivă, senzor la pinteni |
| 6 | Bandă indexată | 2 curele de 50 mm, pinteni la 800 mm |
| 7 | Cilindru pneumatic | Ø50, cursă 400 mm |
| 8 | Ax fără tijă | cursă 1000 mm |
| 9 | Ghidaj | 2 coloane Ø20 |
| 10, 11 | Generator de vid și distribuitor | pe brațul de aspirație |
| 12, 13, 14 | Supapă de economie, compensator, ventuză | 4 seturi, ventuze Ø75 |

![Capul de prindere](images/gripper.png)

## Dimensionare (calcul de mână)

| Mărime | Valoare | Ipoteză |
|---|---|---|
| Masa unui panou | 5,75 kg | PAL, 680 kg/m³ |
| Forța necesară la ventuze | 182 N | a = 3 m/s² orizontal, μ = 0,5, factor 2 |
| Forța disponibilă | aprox. 660 N | 4 ventuze, −0,5 bar, Ø efectiv 65 mm |
| Masa ridicată, cu panou | 20,9 kg | din volumele modelului |
| Forța cilindrului la retragere | aprox. 990 N teoretic | Ø50, tijă Ø20, 6 bar |
| Cursa necesară până la ultimul panou | 362 mm din 400 mm | stivă de 16 panouri |

## Ce s-a verificat

- Nu există suprapuneri între piese în poziția de prindere (verificare exactă a nucleului CAD).
- Nu există suprapuneri la ridicat, la transport și la așezare (verificare rapidă pe plase, în 4 poziții).
- La cursă maximă în jos, capul atinge numai panourile, care în realitate au fost deja luate.
- Ciclul complet a fost rulat în simularea fizică. Prinderea prin vid este doar ilustrată, nu simulată.

Nu s-au verificat rezistența sudurilor, a șuruburilor și a ancorelor, vibrațiile și debitul de aer.

## Diferențe față de carte

- Cartea nu dă dimensiuni. Toate cotele de aici sunt alese.
- Capătul îndepărtat al axului stă pe un portal cu doi stâlpi, ca panourile să treacă pe dedesubt. Am adăugat un stâlp și la capătul apropiat.
- Componentele cumpărate sunt simplificate și nu sunt modele Festo oficiale.

## Pericole nerezolvate în model

- **Lipsește îngrădirea.** Axul de 1 m și capul mobil pot lovi sau strivi. Este nevoie de gard cu ușă interblocată sau de barieră optică.
- **La pierderea aerului** brațul poate coborî și panoul poate cădea. Sunt de prevăzut blocare pe tijă, supapă de reținere și rezervor de vid.
- **Puncte de prindere** la tamburi, roți de curea, role și pinteni. Este nevoie de apărători.

## Fișiere

- `destacking.step`: ansamblul complet, în mm
- `model/`: sursa parametrică Partdown (`main.asm.txt` este ansamblul)
