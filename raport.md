## Arbejdsproces
Da jeg deltog kun i 13ugers forløb og gruppen fortsat arbejdet i 3-ugers. Så jeg har fået et ekstra udfordring til at læse og forstå en endenlig rapport, hvor langt gruppen har nået og fiske eventualt mulige arbejdsopgaver ud af rapporten til min egne forløb.  



### Beta testing

- Lave Frederik som beta tester 

  - Easy push new version that only available for Frederik, so It can safely test the application before it goes public. 

### Første møde

I førtste møde med Frederik  introduceret mig til række forbedreing som han kunne godt tænke sig i application . Han gav mig mange opgaver (som han selv kalde detajleret grad). Disse blev prioreriret i forhold til kursus relavent og risiko. Risiko går ud på, at jeg ikke kender området og Fredrik sagde at gruppen har også prøvet det, men det ikke lykkes. 



Høj prioritet:

- Blyantslkonet dækker over graf
	- Lidt ned mod hjørne, så dækker ikke graffen
- To knapper på graffen. En til til tid interval, den anden til settings. 
- Skift luftfugtighed ud med udetemperatur
	- På grafen

Middel prioritet:


- Scale for fin for temperatur
	- Auto scalering. 
	- Måske begge temp på grafen. Så kan det være at det får en rigtig scalering
	- Begge temp på den samme knap
- Utc +1 eller lokal tid? Midnat kl 23, sommertid!
	- Det er en time for skudt. Loakl tid 14:40, men viser 13:30. Nu kører uden sommer korrektion.
- Overgrænse til advarsel på"vægt" , men behøver ikke TEMP ovre  

Lav prioretet:

- Tidsakse skæve inddelinger (risiko)
	- Pæne opdeling 16:00, 20:00, 24:00
- Nogen gang forsvinder et stade fra display
	- Ikke nogen årsag endnu. Man skal lave refresh til at få den igen
	- kan være også relateret den dårlig forbindelse ?????? Timeout to 1 
- Manglende midnatsdata medfører (nogen gang??) hvide ikoner.
- Notification, når der gået mere end 30 min fra sidste update(Nice to have)
- Interpolere forkert, når data mistes. Tidligere data i stadet i fremtiden.
- Døgn værdier. Vægt: kl 24, Temp: 12, Lux: 12kl
- Threshold. Hvis det skifter for meget f.ek.s 1 min, så korregere man data.  
	- Have måske to data sets, en som er korregeret og den anden som orginal. 
- Udvikling manual 


Uge 32 ferie 







## Frederik Udførte arbejdsopgaver

### Back end fixes(finde ud hvad kalder Jacob det. Network? Dvs hente data fra net)

Der blev også brugt en del tid til at optimere hentning af data fra HiveTools. En nye udfordring var, at Frederik har fået en ny bistade, som ikke havde data på hivetool i helle år. Dvs. alle andre bistader, som Frederik havde før har haft data på HiveTool. Det var udfordring, fordi appen fryser, da der blev prøvet at hente data fra HiveTool som ikke eksistere der. Da jeg begyndte til at rette på det, fandt jeg også meget spaggeti kode som blev skrevet og dårlig Exception handling og dårlig fejlmeldelse til bruger og feedback hvad der sker i appen. 



 Dette blev fikset ved at lave en algoritme. 

-  Algoritmen virker sådan at den tager 3 første dage i perioden og tjekker om disse dage har nogen data, hvis nej afbryder. Algoritmen tager 2 måneder ad gang, når den cacher, så man risikerer i det værste tilfælde ikke få data for sidste to måneder. Du vil få fejl: Ikke nok stade-data på HiveTool , hvis der ikke er nok data på HiveTool til et år.









### Blyantslkonet dækker over graf. Floating action button (FAB)

- Blev fulgt Material design retningslinje. Som android developer side refeere flere gang.  

BlyantsIkonet hedder Floating action button(FAB). Material design anbefaler at have kun en FAB pr et skærm. Der anbafeles kun to FAB, hvis de har distinkte formål og  har lige så højt vigitighed (https://material.io/components/buttons-floating-action-button#usage)  

Vi blev også enig med Frederik at en knappe, hvor man kan configurere over og nedre grænser var meget "gemt". Den var under menuen, hvor man vælge tidperiode. Så vi blev enig til at flytte frem ved siden af FAB til at vælge tidsperiode.  	



<!--Tage billeder før og efter. -->




## Tomasz Udførte arbejsopgaver

### Mock REST API

Tomasz har ikke haft endnu en REST API og såfremt det var ikke en del af kurset at lave REST API, men meget relevent til udviklinging af appen. Blev der besluttet at mocke REST API på AWS 

Link to REST: 

https://gezgcj1qbe.execute-api.eu-north-1.amazonaws.com/first_stage

References:

https://gorillalogic.com/blog/creating-mock-rest-service-within-api-gateway/

https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-getting-started-mock.html







### Api 17. Does not work on 4.4.2 

Den anden projekstiller Tomasz har lidt ældre mobiltelefon, så jeg var nødt til at sætte `minSdkVersion 17` . Der var lille brok med `getLocates()` metod, men blev løst ved at tjekke hvilken version har og bruge relevant metode til at få `locate`. 



```java
    private Locale getCurrentLocale(){
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N){
            return getResources().getConfiguration().getLocales().get(0);
        } else{
            //noinspection deprecation
            return getResources().getConfiguration().locale;
        }
    }
```

## Andre selvopfunden udførte opgaver. 
### Launch screen

- UX is not design, men oplevelse, så jeg tænkte at det ret vigtigt at tilføje Launch screen to improve first impression

ulemepr ved denne udvikling, at der kan ikke laves animationer. Der findes nogen aldre maader at lave det ved at bruge timers, men det vil give extra delay for brugren  og det er en aldre maade at gore det. Selvfolgelig det er altid dejligt med animatione, men det skal ikke gore en langsomeere oplevelse  mere end nodvendigt 
https://medium.com/pixplicity/animating-a-single-item-from-a-layer-list-97a8090b3539

Displaying a launch screen can decrease the sense of a long load time, and has the potential to add delight to the user experience. - https://material.io/design/communication/launch-screen.html#usage



https://developer.android.com/topic/performance/vitals/launch-time



- Til at understøtte forskellige skærm størrelse blev der laver flere størrelse billeder og lagt til mapper(`drawable-mdpi`50%, `drawable-xhdpi` 100%,  `drawable-xxxhdpi` 200%), som automatisk bliver brugt af smartphones i forhold til deres skærmstørrelse  . Ref: https://developer.android.com/training/multiscreen/screendensities

- https://material.io/design/communication/launch-screen.html#usage



### Progressbar
- In order to give better design  (hygge) implemented bee as a progress bar. I starten var det usikkert, om det giver intuinvt forståelse at det loader, men der blev lavet nogen brugertesting og der var ingen bruger som var i tvivl, hvad beeen kørende rundt betyder. Så jeg går ud fra, at det ikke vil give problemer til nogen bruger.  
- Det er ikke hemmelighed at webscrabbing er lidt langsomt process. Så langsomt flyende bee skulle give lidt beroligende effekt. 





### Onboarding

Onboarding er vigtigt del af appen, fordi det er "virtual unboxing experience" (https://material.io/design/communication/onboarding.html#). Onboarding var dog ikke så relevent til vores projektsilleren i sidste ende, da han var godt bekendt med appen, så det blev ikke lagt så meget fokus på denne del.  , så var det mindre relevent for ham at lave det bedre. Men hvis man har nogen eventualle nye bruger i bagtænken, så jeg tænkt at man kan gøre meget bedre oplevelse for helt nye bruger af appen. Så det første som jeg synes, var ikke helt gennemført var teksten, som man siger, hvis man ikke har aboneneret nogen bistader. Jeg synes, at teksten var for langt og unødvendigt. I stedet blev der vist en meget kortere tekst "No hives subscribed" og funktionsknappe til at tilføje bestade blev ændret til lavt blinkende, så det trækker alt brugens opmærksomt.

Lillle guide Subscirbe -> get overview -> analyze graph 

### Publicering på Google Play
Denne app er faktisk egnet til alle HiveTools.net bruger. Så derfor blev der besluttet at publicere appen på Google Play, så andre bruger kan også får gavn for det. Evt. også forbedre appen ved evt. kommenterer fra andre brugere. 
#### Android app bundles
https://developer.android.com/guide/app-bundle



i sidste ende 
