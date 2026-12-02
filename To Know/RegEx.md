Une expression reguliere est une sequence de caracteres et de symboles qui forment enssemble un patterne de rechercche. C'est patternes implique souvent des caracters speciaux appeler ```metacharacters``` qui definissent la structure de la recherche plutot que de representer une chaine de caracter literal.
Par exemple, les ```metacharacters``` vous permettent de specifier si vous recherchez un chiffre, une lettre, ou n'importe quel character qui pourrait etre dans un certain patterne
RegEx est disponible dans de nombreux langage et outils, comme grep ou sed, le rendant universel et puissant dans notre boite a outil.

En plus de tous ca,  le regex offre la possibiliter de grouper des petterne de recherche.

| Operateurs<br> | Description                                                                                                                                                                                    |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (a)            | Les parentaises sont utiliser pour grouper des parties de regex. Dans les parentaises, vous pouvez definir plus de patterne qui devrais etre compris ensemble                                  |
| [a-z]          | Les crochet sont utiliser pour definir une classe de caracter. A l'interieur des crochets, vous pouvez specifier la liste de character a rechercher.                                           |
| {1,10}         | Les accolades sont utiliser pour definire des quantifieur. A l'interieur des accolades, vous pouvez specifier un chiffre ou une range qui indique combien de fois un pattern doit etre repeter |
| \|             | Aussi appeler l'opperateur OR et affiche les resultats quand une des deux expression match                                                                                                     |
| .*             | Operation similaire a AND en affichant le resultat seulement quand les deux expressions sont present et match dans leurs ordre                                                                 |
