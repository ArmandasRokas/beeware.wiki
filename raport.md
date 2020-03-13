## Ideas




### Activity vs fragments 
- Due to limitation of Navigation Drawer application on app, the new approich of BootmBar Navigation emerged  [^fragments]
	
- Hvorfor fragments?
	
	- The bottom bar will always need to be visible 
	
- 

  [^fragments]: https://medium.com/@elye.project/activities-or-fragments-a-little-sharing-c1ddc1041f79
  
  
  
## Arbejdsproces
Da jeg deltog kun i 13ugers forløb og gruppen fortsat arbejdet i 3-ugers. Så jeg har fået et ekstra udfordring til at læse og forstå en endenlig rapport, hvor langt gruppen har nået og fiske eventualt mulige arbejdsopgaver ud af rapporten til min egne forløb.  

## Udførte arbejdsopgaver

### Launch screen

ulemepr ved denne udvikling, at der kan ikke laves animationer. Der findes nogen aldre maader at lave det ved at bruge timers, men det vil give extra delay for brugren  og det er en aldre maade at gore det. Selvfolgelig det er altid dejligt med animatione, men det skal ikke gore en langsomeere oplevelse  mere end nodvendigt 
https://medium.com/pixplicity/animating-a-single-item-from-a-layer-list-97a8090b3539

Displaying a launch screen can decrease the sense of a long load time, and has the potential to add delight to the user experience. - https://material.io/design/communication/launch-screen.html#usage



https://developer.android.com/topic/performance/vitals/launch-time



- Til at understøtte forskellige skærm størrelse blev der laver flere størrelse billeder og lagt til mapper(`drawable-mdpi`50%, `drawable-xhdpi` 100%,  `drawable-xxxhdpi` 200%), som automatisk bliver brugt af smartphones i forhold til deres skærmstørrelse  . Ref: https://developer.android.com/training/multiscreen/screendensities

### Onboarding

Onboarding er vigtigt del af appen, fordi det er "virtual unboxing experience" (https://material.io/design/communication/onboarding.html#). Onboarding var dog ikke så relevent til vores projektsilleren i sidste ende, da han var godt bekendt med appen, så det blev ikke lagt så meget fokus på denne del.  , så var det mindre relevent for ham at lave det bedre. Men hvis man har nogen eventualle nye bruger i bagtænken, så jeg tænkt at man kan gøre meget bedre oplevelse for helt nye bruger af appen. Så det første som jeg synes, var ikke helt gennemført var teksten, som man siger, hvis man ikke har aboneneret nogen bistader. Jeg synes, at teksten var for langt og unødvendigt. I stedet blev der vist en meget kortere tekst "No hives subscribed" og funktionsknappe til at tilføje bestade blev ændret til lavt blinkende, så det trækker alt brugens opmærksomt.

Lillle guide Subscirbe -> get overview -> analyze graph 

### Publicering på Google Play
Denne app er faktisk egnet til alle HiveTools.net bruger. Så derfor blev der besluttet at publicere appen på Google Play, så andre bruger kan også får gavn for det. Evt. også forbedre appen ved evt. kommenterer fra andre brugere. 
#### Android app bundles
https://developer.android.com/guide/app-bundle



i sidste ende 
