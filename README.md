# Escape room: Laboratorium 2042

Ett digitalt escape room i matematik för gymnasiet (Matematik 1c, Gy25). Eleverna är inlåsta i ett laboratorium år 2042 och ska lösa fem matematikuppgifter, samla koder och till sist öppna den sista dörren, allt mot en nedräkning på 60 minuter.

Live: https://escape.akegauffin.com

## Hur spelet fungerar

1. Gruppen trycker på **Starta nedräkningen**. Klockan börjar på 60:00.
2. **Station 1–5** kan tas i valfri ordning. Varje station har en berättelse, en uppgift och ett svarsfält.
3. Rätt svar ger en kod och stationen markeras som klar.
4. Station 4 och 5 kräver också en **lärarkod**. Gruppen måste förklara sitt resonemang muntligt innan läraren ger koden.
5. Varje station har en glödlampa som ger upp till **tre ledtrådar**, en i taget.
6. När alla fem stationer är klara låses **Station 6, sista dörren** upp. Där ska gruppen addera alla koder de samlat in.
7. Rätt summa startar finalen med provrör som sprängs, konfetti och fyrverkerier. Då visar gruppen sidan för läraren.

## Innehåll

| Station | Innehåll |
| --- | --- |
| 1 | Rationella uttryck, förenkling |
| 2 | Derivata, extrempunkter, andraderivata, GeoGebra |
| 3 | Bestämd integral, primitiv funktion |
| 4 | Trigonometri, areasatsen, muntlig redovisning |
| 5 | Polynom, andragradsekvationer, muntlig redovisning |
| 6 | Addition av alla koder |

## Praktiskt för läraren

- Tid: 60 minuter, passar för en lektion på 1,5 timme med rast.
- Rummet: mörkläggs gärna, med ficklampor och ledtrådskort som komplement.
- Material: miniräknare och GeoGebra får användas.
- Spelet sparar framsteg i webbläsaren, så det klarar en omladdning. Knappen **Börja om från början** längst ner nollställer allt. Den kräver två tryck så att ingen råkar nollställa.
- Fungerar på dator, surfplatta och mobil.

## Ändra svar och koder

Alla svar och lärarkoder ligger i `index.html`, kodade med base64 så att de inte syns direkt i klartext. Det är ingen riktig säkerhet.

- Skapa ett nytt värde i webbläsarens konsol med `btoa('42')`.
- Byt ut värdet för stationen i listan `S` i `index.html`. `a` är svaret, `tc` är lärarkoden.
- Huvudkoden på station 6 ligger i konstanten `FINAL`.
- Skriv svar och koder någon annanstans än i den här filen.

> Eftersom repot är publikt kan en nyfiken elev läsa koden och avkoda svaren. Vill du vara säker gör du repot privat (kräver betald plan för Pages) eller räknar med att det är en del av leken.

## Teknik

En enda självbärande fil, `index.html`, utan byggsteg och utan beroenden. Enda externa resursen är typsnitten Space Grotesk och JetBrains Mono från Google Fonts. Sidan fungerar även utan dem.

Hostas med GitHub Pages. Filen `CNAME` talar om vilken adress sidan ska ligga på.

## Köra lokalt

Öppna `index.html` i en webbläsare. Du behöver ingen server.
