# prospektering

En Claude-skill som hittar svenska B2B-leads: företag som passar din målgrupp, rätt kontaktperson från företagets egen webbplats och ett kort mejlutkast per företag. Varje uppgift får en källa, och varje mejladress märks som hittad, gissad, allmän eller saknas.

Guide och testresultat (på svenska): https://chrisj.se/prospektering-med-ai

## Installera

1. Ladda ner [`prospektering.zip`](prospektering.zip).
2. I Claude: gå till **claude.ai/plugins**, klicka **Add → Upload plugin** och välj filen.
3. Skriv till exempel: *"Använd skillen prospektering. Hitta 20 redovisningsbyråer i Göteborg. Rollen: vd. Jag säljer ..."*

Skillen skickar aldrig mejl. Den skriver bara utkast.

## Regler skillen följer

- Bara företag (B2B), och bara mejl som är relevanta för personens yrkesroll.
- Hoppar över enskilda firmor (ägaren är en privatperson).
- Kontaktpersoner hämtas bara från företagets egen webbplats, aldrig från LinkedIn.
- Varje mejlutkast har en rad om att mottagaren kan tacka nej till fler mejl.

Det här är inte juridisk rådgivning. Kontrollera själv att ditt utskick följer GDPR och marknadsföringslagen.

## Licens

MIT
