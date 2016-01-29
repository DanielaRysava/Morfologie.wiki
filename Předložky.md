Vyhledávání tokenů v korpusu stojících bezprostředně za předložkou umožňuje získat seznam slov, která jsou (ve většině případech) ohebné SD (k1-4), a nesou tak gramatickou vlastnost příslušného pádu. Klasifikace předložek je pevně daná. Díky jedinečným předložkám např. 2. pádu (c2) tak můžeme z korpusových dat vytáhnout pomocí minimálního značkování (a za minimálního rizika chyb ve značkování) seznam slovních tvarů, které jsou s největší pravděpodobností právě v 2. pádě.

Tato data následně využijeme např. při zjišťování, zda jsou slova v korpusu doložená v daném tvaru.

### Výpis předložek podle pádů ([CQL] (https://www.sketchengine.co.uk/corpus-querying/) dotazy pro vyhledávání v [korpusech](https://ske.fi.muni.cz/login/))
(k7 ... předložka)

c2:
`[tag="k7.*" & word="od|ode|vod|vode|do|z|ze|bez|beze|u|kolem|kol|podél|místo|namísto|krom|kromě|pomocí|podle|dle|okolo|vokolo|vedle|během|stran|prostřednictvím|zpoza|včetně|nedaleko|uprostřed|poblíž|uvnitř|ohledně|zpod|zkraje|doprostřed|vně"]`

c3:
`[tag="k7.*" & word="k|ke|ku|proti|naproti|oproti|voproti|kvůli|vůči|díky|navzdory|vstříc|blízko|blíž|blíže|dovnitř"]`

c4:
`[tag="k7.*" & word="pro|přes|přese|skrz|skrze|ob|mimo|vyjma|počínaje|na|po|v|ve|o|vo|nad|nade|pod|pode|před|přede|mezi|s|za"]`

c6:
`[tag="k7.*" & word="při|na|po|v|ve|o|vo"]`

c7:
`[tag="k7.*" & word="napříč|počínaje|počínajíc|nepočínaje|nepočínajíc|začínajíc|nad|nade|pod|pode|před|přede|mezi|s|se|za"]`

___

### Výpis předložek podle jedinečnosti
(tj. pojí je jen s jedním pádem nebo s danou množinou pádů)
* jedinečné:

c2:
`[tag="k7.*" & word="od|ode|vod|vode|do|z|ze|bez|beze|u||kolem|kol|podél|místo|namísto|krom|kromě|pomocí|podle|dle|okolo|vokolo|vedle|během|stran|prostřednictvím|zpoza|včetně|nedaleko|uprostřed|poblíž|uvnitř|ohledně|zpod|zkraje|doprostřed|vně"]`

c3:
`[tag="k7.*" & word="k|ke|ku|proti|naproti|oproti|voproti|kvůli|vůči|díky|navzdory|vstříc"]`

c4:
`[tag="k7.*" & word="pro|přes|přese|skrz|skrze|ob|mimo|vyjma|počínaje"]`

c6:
`[tag="k7.*" & word="při"]`

c7:
`[tag="k7.*" & word="napříč|počínaje|počínajíc|nepočínaje|nepočínajíc|začínajíc"]`

* kombinace:

c2+c3:
`[tag="k7.*" & word="blízko|blíž|blíže|dovnitř"]`

c4+c6:
`[tag="k7.*" & word="na|po|v|ve|o|vo"]`

c4+c7:
`[tag="k7.*" & word="nad|nade|pod|pode|před|přede|mezi"]`

c2+c7:
`[tag="k7.*" & word="se"]`

c2+c4+c7:
`[tag="k7.*" & word="s|za"]`