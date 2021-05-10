Meie projektis on 2 navigatori stacki. StackNavigator ja DrawerNavigation. 

Sisselogimisel ja kasutajaks registreerimisel on kasutusel StackNavigator, sest see võimaldab kergelt kasutada n-ö "back" nuppu, et navigeerida ekraanide vahel.

Kui kasutaja on sisselogitud, siis on kasutusel drawer navigation, et kergesti liikuda erinevate ekraanide vahel.

![](https://i.imgur.com/mSzKk3B.png)


Stack navigatori tegemine oli lihtne, kuid probleeme tekkis drawer navigationiga. Algselt oli meil koik ekraanid ühes stackis, kuid see ei olnud kõige optimaalsem, ning tegime korraliku authentication flowi, et sisselogimisel StackNavigator vahetatakse välja DrawerNavigationiga. Kui kõik ekraanid olid ühes stackis, siis võis juhtuda, et saad minna tagasi login/register screeni, kuigi oled sisselogitud.

