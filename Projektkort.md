**Syfte:** Ersätta Gunnels anteckningsbok, så att medlemmarna kan boka verktyg själva och alla ser vem som har vad.

**Mål:** Vid slutdemon kan en medlem se lediga dagar och boka ett verktyg, och Gunnel ser vem som har varje verktyg.

**Målgrupp:** Föreningens medlemmar och Gunnel i styrelsen.

## MVP

1. se vilka dagar ett verktyg är ledigt
2. boka ett verktyg för en dag
3. se vem som har ett verktyg just nu
4. avboka en bokning

## Metod

> **Kanban**, eftersom Gunnel vill kunna flytta upp något i backloggen när som helst och vi vill ta in det direkt, utan att vänta på en sprintgräns, och eftersom vi mobbprogrammerar och ändå arbetar med en story i taget. Kostnaden är att vi inte har sprintmål och fasta möten som håller ihop arbetet, så vi bestämmer tider för att ordna om backloggen och för retron.

## Roller

- Alla skriver kod i mobben och byter förare var 15:e minut.
- En person håller i flödet en vecka i taget: tittar på tavlan och ser till att reglerna hålls.
- En person har kontakten med Gunnel och visar henne det som är klart.

## Definition of Done

- mergad via pull request, pipelinen är grön och acceptance criteria är uppfyllda
- Gunnel har sett storyn, eller så står den på listan till nästa visning

## Avgränsning

Ingen inloggning, ingen betalning och inga påminnelser om återlämning i MVP:n. Påminnelserna ligger kvar i backloggen.

## Regler för flödet

- WIP limit: 2 i *Pågår* och 2 i *Granskas*. Tavlan varnar när gränsen passeras, men det är vi som håller den.
- Vi drar alltid den översta storyn i *Redo*.
- Vi granskar det som ligger i *Granskas* innan vi drar en ny story.
- Vi flyttar kortet när något händer, inte i efterhand.
- Vi ordnar om backloggen varje måndag och har retro varannan fredag.
