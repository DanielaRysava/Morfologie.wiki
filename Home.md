# Morfologe

o projektu...

## Testování
Spuštění - command line:

`java -cp Langusta3.jar langusta3.cz.AsaTest vzory.xml file_name.txt | ./add-freq.py word-freq.txt| ./add-prep-info.py predlozky/prep-all_alba/all-prep_word_alba.out > fine_name.out`

vstup: **file_name.txt**, vertikální zápis slov, které chceme testovat/analyzovat

výstup: **file_name.out**, vertikální text, který obsahuje 6 sloupců oddělených znakem '#' (minimální výsledek je sloupec vygenerovaných tvarů dle paradigmatu jednoho vzoru)
- př.**`kamarád#vzor:kamarád#kamaráda#k1gMnSc2#7#2,4`**

> - kvazi-lemma (testované slovo)
> - přiřazený vzor
> - vygenerovaný tvar
> - tag
> - počet výskytů v korpusu?
> - pády, v nichž je tvar doložený v ajce