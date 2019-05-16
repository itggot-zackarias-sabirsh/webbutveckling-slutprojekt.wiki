# 2019-04-04
Vad gick bra?
Jag skissade ihop hur sidan skulle se ut, jag hade redan en ungefärlig bild av det. Jag vill att sidan ska vara lättnavigerad, professionell och snygg. Men det jag värderar högst är att den är lättnavigerad då jag vill att användaren lätt kan hitta det den vill. Som artist vill jag ska så liten risk som möjlighet som möjligt för att användaren bestämmer sig för att lämna hemsidan. Målet med denna sida är att verkligen utmana mig själv och göra något som jag inte riktigt gjort innan.

Vad gick dåligt?
Lite svårt att komma på en bra skiss, inte riktigt nöjd med det jag gjort än så länge.

Vad ska jag göra nästa gång?
Fortsätta skissa. Jag har en idé om att mobile-versionen skall vara "swipable". Dvs att istället för att olika menyalternativ länkar till olika .html-sidor, ska sidan bara förskjutas vänster/höger. Däremot kommer desktop-sidan vara statisk och länka till olika .html sidor. Detta ger mig ett bra tillfälle att visa min förstålse för CSS och speciellt Media Queries.

# Arbete under Påsklov
Vad gick bra?
Jag är mer eller mindre färdig med skissen nu. Jag har gjort två olika skisser. Den första skräpade jag och valde att utveckla den andra då jag tyckte den var snyggare. Jag har även skissat idén för min mobila sida som ska vara mer "flytande." **Jag har designat en logga, den är gjort med en tekning som kallas dubbel exponering vilket innebär att inne i texten finns det en inklippt bild, denna loggan är alltså en kombination av två olika bilder.Hoppas att detta uppfyller kravet för kombination av två bilder med lagermaskar osv.**

Vad gick dåligt?
Inget speciellt, skissfasen är inte särskilt teknisk.

Vad ska jag göra nästa gång?
Börja webbutveckla, främst arbeta med filstruktur/stasis och eventuellt börja på layouten.

# 2019-04-25
Vad gick bra?
Jag skapade index.html för mobil den är nästan helt färdig. Eftersom jag har gjort en så fullständig och detaljerad skiss var det väldigt lätt för mig att börja utveckla. Jag kände att jag visste hur jag skulle göra allting vilket var skönt.

Vad gick dåligt?
På grund av att min mobila sida och min desktop-sida är så annorlunda kommer det att vara väldigt många element som har display:none osv. Det är inget problem, men det var inte riktigt något jag var beredd på när jag gick in i projektet. Mitt index.html dokument kommer på grund av detta bli väldigt stort.

Min stasis funkar inte så jag valde att inte använda det. Anledningen det inte funkar är för att min public-mapp är adminstatorskyddad(?), så varje gång jag spara försöker stasis ta bort mappen och göra en ny, men det går inte för man behöver adminstratörrättigheter.

Vad ska jag göra nästa gång?
Fortsätta webbutveckla, försöka implementera den "flytande" funktionen.

# 2019-05-02
Vad gick bra?
Jag har implementerat den flytande funktionen för mobil. Jag skrev en javascriptfunction som förflyttade en andra "Main". För övrig är mobila sidan nästan helt klar, med fungerande länkar och färdiga, optimerade, bilder.

Vad gick dåligt?
Jag hade lite problem med förflyttnignen av sidan. Jag vill inte att headern förflyttas, men menyalternativen måste ju ändras, så jag skrev en javascriptfunktion som ändrade innerHTML till de korrekta menyalternativen.

Jag lade även märke till att min andel HTML i repositoryt var väldigt stort, det beror dels på att jag har falt att implementera den här flytande funktionen, men också för att jag har väldigt mycket långa länkar.

Vad ska jag göra nästa gång?
Till nästa gång kommer jag förhoppningsvis att ha gjort klart den mobila versionen helt så att jag kan börja på desktop.

# 2019-05-09
Vad gick bra?
Den mobila versionen är nu helt klar. Jag har spenderat mycket tid idag till att optimera bilder till dekstop. Jag ändrade även lite konceptet av den flytande funktionen, istället för att menyalternativen byter innerHTML kommer det att finnas pilar som leder till sidor till vänster/höger. 

Vad gick dåligt?
Inga större problem.

Vad ska jag göra nästa gång?
I helgen kommer jag att göra klart desktop, troligtvis kommer min andel css fortfarande vara rätt så liten, och det beror helt enkelt på att den min index.html är väldigt stor. Sen kommer jag dessutom, i desktopverionen, ha flera olika html dokument att länka mellan.

# 2019-05-10
Vad gick bra?
Jag spenderade mycket tid idag åt att förbättra de mediaqueries jag har (göra dem funktionella till alla enheter, inklusive tablets) och även lagt till landscape funktion för mobil. Desktop versionen är även påbörjad.

Nått jag lärde mig var att om man sätter target="_blank" på en länk kommer den öppnas i en ny flik vilket är önskvärt i mitt fall.

Vad gick dåligt?
Inga större problem.

Vad ska jag göra nästa gång?
Imorgon kommer jag att göra klart desktop.

# 2019-05-11 och 2019-05-12
Vad gick bra?
Jag ändrade lite bilder så att sidan ser designmässigt snyggare ut. Jag var även noga med att optimera dessa bilder så att de har en rimlig bredd/höjd för den mediaquerien den ligger i. Min andel html är fortfarande rätt så hög trots mina 450 rader CSS. Det beror helt enkelt på att jag har behövt skapa alla desktop sidor, plus att hela mobila versionen ligger på en enda html-fil.

Desktop är även nu helt klar, jag är väldigt nöjd med sidan överlag och kände att jag fick gjort allt jag ville göra.

Vad gick dåligt?
När jag hade skrivit CSS:en för sidan visade det sig att jag hade varit inzoomad på chrome under hela projektet. Det gjorde att mina mediaqueries inte aktiverades vid den bredden jag specificerat. Så jag fick gå in och ändra bredden så att den var korrekt anpassad till 100% inzoomning.

Vad ska jag göra nästa gång?
Finns ingen nästa gång, eventuellt komplettering.