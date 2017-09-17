22/5 – 16 

# Kortläsare för exempelvis tivolibruk
Pethrus Gärdborn gardborn@kth.se
Ramcin Oudishu ramcin@kth.se

## Grundidé
Vi har i detta arbete designat en prototyp till en kortläsare på ett kretskort. Designen har vi gjort för att den ska passa för användning vid till exempel en åkattraktion på ett tivoli. Man börjar med att ladda kortet med ett visst antal polletter – 2, 4 eller 8 enligt grundinställningen. Varje åktur kostar 2 polletter enligt grundinställningen. För varje gång man sätter in kortet i kortläsaren görs en kontroll av om det finns tillräckligt med polletter på kortet. Om det är tillräckligt, dvs. större än eller lika med åkturens kostnad, dras antalet polletter för kostnaden från kortets minne. Den röda lysdioden på kortläsaren tänds då med ett fast sken och symboliserar därmed att transaktionen gått igenom. Om det inte finns tillräckligt med polletter på kortet tänds däremot den röda lysdioden med ett blinkande sken och visar att transaktionen ej gått igenom. 
När polletterna tagit slut kan man via samma kortläsare även fylla på kortet. När man satt in kortet i kortläsaren och den med blinkande sken från lysdioden indikerat att det inte finns några polletter kvar, kan man lägga till polletter via en tredje part, exempelvis en PC med PICKIT UART TOOL, genom att koppla in sig på kommunikationen mellan de båda processorerna.  Man kan då fylla på kortet med de 3 olika förinställda valen: 2, 4 eller 8. 
Vår kortläsare skulle alltså kunna sitta vid spärren vid ingången till en åkattraktion. Har kortet tillräckligt med polletter släpps man igenom, annars inte. Om man inte har tillräckligt med polletter kan personalen vid spärren erbjuda köp av fler polletter och via en tredje anslutning på kortläsaren skicka ett kommando till kortet som laddar det med fler polletter.

## Komponenter
Kortläsaren fungerar tillsammans med smartcardet Gold Card som säljs av Hansa Electronic. På smartcardet finns microprocessorn PIC16F84. På kretskortet finns microprocessorn PIC16F690, en kontakt för smartcardet, en extern kristall, en lysdiod samt kontakt för inkoppling av tredje part. Den externa kristallen finns utplacerad då smartcardet saknar egen kristall. Det finns ledningar för kommunikation mellan kortläsarens processor och kortets processor samt en kontakt för anslutning av tredje part. Kommunikation kan alltså ske mellan processorerna, men en tredje part kan också kommunicera med båda processorer. I vår design använder vi dock bara möjligheten att kommunicera med kortets processor i syfte att kunna fylla på det med polletter. Se det bifogade blockdiagrammet och  kopplingsschemat för mer information om hur komponenterna hänger ihop och se även bifogad PCB.
Detaljerad funktionsbeskrivning
Kortläsaren programmeras med programmet main_lock.c och smartcardet med programmet main_card.c . I det bifogade strukturdiagrammet kan man relativt enkelt följa programlogiken. Till att börja med befinner sig kortläsarens processor i en evig loop där den väntar på kortinsättningen. Så snart kortet har satts in skickar kortläsaren strängen ”has money?”. Kortet tar emot denna sträng och jämför den för att se om det är en tillåten sträng. Är den inte det gör kortet ingenting. Är det strängen ”has money?” skickar kortet ”no” om den inte har tillräckligt med polletter (mindre än åkturens kostnad). Kortläsaren tar emot strängen ”no” och blinkar med lysdioden (släpper ej igenom besökaren). Om den har tillräckligt med polletter (mer än åkturens kostnad) skickar den strängen ”yes” till kortläsaren. Dessutom dras åkturens kostnad ifrån kortets minne av polletter. Strängen ”yes” tas emot av kortläsaren som då tänder lysdioden (släpper igenom besökaren).
Vid ett ”no” finns möjligheten att fylla på med polletter i kortet. ”has money?” skickas enbart en gång från kortläsaren, nämligen då man sätter in kortet i kortläsaren, och det finns därför inget hinder att skicka fler strängar via den tredje anslutningen efter att ”has money?” har skickats.
Man kan skicka en utav 3 strängar: ”2”, ”4” eller ”8” enligt grundinställningen. När kortet tar emot en utav dessa fyller det på med 2, 4 eller 8 polletter i minnet och man kan åter passera genom spärren.
En checklista för programmens funktionalitet finns nedan.
För den som vill förstå implementationen på ett djupare plan finns även koden för kortets processor, för kortläsarens processor samt en enkel testkod för kretsen bifogade sist i rapporten.
Tack
Vi tackar KTH för möjligheten att låna utrustning och för exempelkoden som låg till grund för vårt projekt.

## Checklista för programfunktion:
Förberedelse:
Ladda ner programmet till kortläsaren.
För in kortet i kortläsaren.
Ladda ner programmet till kortet.
Testprocedur:
Ladda kortet med 2 polletter.
Detta görs genom att skicka strängen ”2” via en tredje part, exempelvis PICKIT UART-tool.
För ut kortet och sätt in det igen.
Lysdioden ska nu lysa med fast sken (tillräckligt med polletter).
2 polletter ska nu ha dragits av från kortet.
Upprepa ovanstående.
Lysdioden ska nu blinka (ej tillräckligt med polletter).
Samma procedur kan upprepas för 4 och 8 polletter.

