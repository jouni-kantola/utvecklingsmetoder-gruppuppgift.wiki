Behoven kommer från ett samtal med Gunnel i styrelsen, som har nyckeln till förrådet och skriver upp lånen i en anteckningsbok.

## Behov per roll

| Roll | Behov | Problemet bakom |
|---|---|---|
| Medlem | se vilka dagar ett verktyg är ledigt | Man måste fråga Gunnel eller gå till förrådet för att veta. |
| Medlem | boka ett verktyg för en viss dag | Verktyget kan vara utlånat när man behöver det. |
| Gunnel | se vem som har ett verktyg just nu | Ingen vet vem som har vad. Anteckningsboken är inte alltid uppdaterad. |
| Gunnel | påminna om återlämning | Verktyg kommer tillbaka sent, och nästa medlem får vänta. |

## Antaganden

> Gunnel säger inget om hur länge man får låna. Vi antar att en bokning gäller en hel dag. Det frågar vi henne om när hon ser första versionen.

## Uppdelning

Området *bokningar* var för stort för en story, så det delades så att varje del ger medlemmen något att använda:

1. se vilka dagar ett verktyg är ledigt
2. boka ett verktyg för en dag
3. avboka en bokning
4. boka flera dagar i rad.

En uppdelning efter teknik ("bygg databasen", "bygg formuläret") ger delar som ingen användare har nytta av förrän alla är klara.

## Prioritering

> Gunnels största problem är att ingen vet vem som har vad. Att se verktygen och boka dem kommer först, eftersom det annars inte finns några bokningar att visa. Sedan kommer att se vem som har ett verktyg just nu, som löser problemet. Påminnelser om återlämning får vänta: de är bra, men gör ingen nytta förrän bokningarna finns i systemet.
