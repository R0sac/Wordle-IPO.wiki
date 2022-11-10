El joc consta de 6 files de caselles, és a dir, 6 oportunitats que es dona a l'usuari per encertar la paraula. Cadascuna d'aquestes files té una puntuació màxima:

* 1a fila: **120 punts**
* 2a fila: **100 punts**
* 3a fila: **80 punts**
* 4a fila: **60 punts**
* 5a fila: **40 punts**
* 6a fila: **20 punts**

Quan l'usuari **encerta** la paraula, rep la **puntuació màxima** de la fila on l'ha encertat.

Si l'usuari **no encerta** la paraula, rep **punts de les lletres** introduïdes:

* Cada lletra **encertada en la seva posició** aporta la puntuació obtinguda d'aquesta fórmula:

> _**(puntuacioTotalFila/2)/numeroCasellesFila**_

* Cada lletra **encertada fora de la seva posició** aporta la puntuació obtinguda d'aquesta fórmula:

> _**(puntuacioTotalFila/2)/(numeroCasellesFila*2)**_

* Cada lletra **no existent** en la paraula a encertar proporciona **0 punts**.

El joc, a més, conté un cronòmetre amb la següent distribució de punts:

* Entre 0 y 1 minut: **50 punts**
* Entre 1 y 2 minuts: **40 punts**
* Entre 2 y 3 minuts: **30 punts**
* Entre 3 y 4 minuts: **20 punts**
* Entre 4 y 5 minuts: **10 punts**
* Més de cinc minuts són cero punts

Aquests punts en funció del temps es sumen a la puntuació inicial obtinguda.  