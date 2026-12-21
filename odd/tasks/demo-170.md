# Demo 170
Branch feat/demo-170, base v1.1-demo-8-camas. Self-contained es-ES canvas copy in design/demo-170-camas/.
## Specs
S1 “en otra carpeta por si acaso, copiando y pegando los archivos...por tener la original.” Check originals unchanged.
S2 “Vamos a poner 170 en total, y 120 de objetivo.” “Para la vista principal, usamos la de los sectores que van cambiando, pero poniendo por ejemplo 60 60 y 50 camas” Check global totals, ranges and rotation.
S3 “Quiero lo mismo, simulación automatica, poder ver las tarjetas en la sala de control (claro, paginando o metiendo un pequeño buiscador por numero de cama..)” Check navigation, bed 170 and detail.
S4 “que vayan subeidno 10 luego se piderdan 2, suban luego como 15 (como simulando las diferentes horas de la noche, pues desde las 20h hasta las 9 am, por ejemplo).” Check auto night, midnight, peak and dawn.
## Tasks
T1 S1-S4 | worker | done | 3c7249b | Copy and adapt the interactive demo, verify all linked views.
## Log
L1 vale, a ver...necesito hacer alguna corrección.... pero vmos a ponerlo en otra carpeta por si acaso, copiando y pegando los archivos...por tener la original. La idea, a grosso modo es que, en lugar de ahcer la demo, sobre 8, como al final va a ser fake, vamos a hacerla sobre el total de camas. Vamos a poner 170 en total, y 120 de objetivo. Quiero lo mismo, simulación automatica, poder ver las tarjetas en la sala de control (claro, paginando o metiendo un pequeño buiscador por numero de cama..) o algo asi.... Para la vista principal, usamos la de los sectores que van cambiando, pero poniendo por ejemplo 60 60 y 50 camas, para que cuadre...y en lugar de en la demo, que suban de 1 en 1...pues vamos a hacer algo como realista, que vayan subeidno 10 luego se piderdan 2, suban luego como 15 (como simulando las diferentes horas de la noche, pues desde las 20h hasta las 9 am, por ejemplo).

Como lo ves? Lo de hacerlo a parte, lo digo por si luego deciden dar marcha atrás...como no tenemos Git, pues hacemos otra carpeta a parte y ya esta...

Diseña, analiza, dime putnos a tener en cuenta, cualquier cosa que no estés de acerurdo, me comentas....dale caña
L2 2026-12-21 “ah bueno, que si que tenemos git...” “espera vamos a comitear las fuentes si no... y luego seguimos” “vale lo tengo” Verified branch on 135d2ca. No publication.
L3 Slice 135d2ca..3c7249b: four standalone copies of one coupled HTML plus manifest (1615 lines); exclude the earlier eight-bed baseline from feature review. Worker VM RED on original, GREEN 3/3 on copy: 27 samples, peak 146 at 03:30 and 4 at 09:00, 22 pages, rotation, pause/reset. Browser: active search retained focus across steps, 170 → detail → Esc kept query, Show rendered midnight, sectors and celebration at 126. Original HTML/docs unchanged. Native committed assessment medium, review not due. Each window has its own clock.
