# Morfologe

## Hlásky (vowels.xml)
Soubor Vowel.xml slouží jako výchozí klasifikace hlásek, se kteou pracuje soubor vzory.xml.

**Konsonanty**
> - **tvrdé**:      dgh ch kntDGH Ch KLNT _(proč L? --> oboj.)_
> - **měkké**:      cčçďjňñřšťžCČĎJŇŠŤŽ
> - **obojetné**:   bflmprsvzBFMPRSVZ
> - **retné**:      bfmpv
> - **ostatní**:   qwxQŘWX     _(proč Ř? --> měkké)_

**Vokály**
> - **krátké**:     aeioöøuyAEIOUY
> - **dlouhé**:     áéíóúůýÁÉÍÓÚŮÝ
> - **ostatní**:   ěĚ _(proč ne krátká?)_

## Vzory (vzory.xml)
Struktura popisu vzoru:

definice vzoru:
> 1. seznam podmínek
>> - co nesmí/smí splňovat lemma vzoru
>> - pravidla pro utvoření báze slova - pro tvorbu jeho slovních tvarů

> 2. seznam zakončení pro jedn. pády/osoby (paradigma)

element pattern (vzor)
> **condition-list** (lemma)
>> - **pos** = sl. druh	
>> - **id** = název vzoru
>> - **parent** = nadřazený vzor
>> - **prirority** (% pravděpodobnost, že je daný vzor je opravdu vzorem testovaného slova)

>>> - 100 - vzory pro 1 slovo (nebo malou skupinu slov)
>>> - 90 - vzory s charakteristickým vícepísmenným zakončením (často cizí původ)
>>> - 75 - vzory se specifickým zakončením a rozdílnou flexí (existují stejná zakončení nepodléhající této netypické flexi) 

>> - **condition**

>>> - **charno** (pozice hlásky ve slově)
>>> - **type="equal"**... hláska
>>> - **type="class"**... třída hlásek
>>> - **value** - určuje konkrétní hlásku/skupinu, která má být přidána

>> - **basechange** - popis báze + změny

>>> - **no** - číslování více bází
>>> - **operation**: **chop** (odebrání) nebo **append** (přidání) hlásky
>>> - **charno** (pořadí), **value** (hodnota) - se kterou hláskou operuji
			
> - **form** - zápis struktury slovního tvaru

>> - **base** - která báze má být použita (viz basechange; báze 1 je tvořena automaticky)
>> - **suffix** (vnořený element) - příslušné zakončení
>> - **tag** - odpovídající morf. značka (atributivní systém značek, viz [ajka] (https://nlp.fi.muni.cz/projekty/ajka/tags.pdf))



