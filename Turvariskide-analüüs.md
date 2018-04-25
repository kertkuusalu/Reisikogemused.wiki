Hetkel kasutaja funktsionaalsust meie rakendusel ei ole.
Kui jõuame kasutaja registreerimise valmis, siis : 
    * Sisselogitud kasutaja ei saa teise kasutaja kohta andmeid näha
    * SQL Injectioniga ei saa näha kõikide kasutajate andmeid

Kontrollitud SQL Injection postituse kuvamiseks.
http://localhost:8080/posts/81%20OR%201=1
Tulemus : Ei õnnestu kuvada kõiki postitusi.JPARepository juba hoiab ära SQL injectioni probleemid.

Kontrollitud <script>alert('Injected!');</script> lisamine postituse sisuks.
Tulemus : Ei juhtu midagi, mida ei tohiks juhtuda.

Kokkuvõte : Meie rakenduses on tarvis kontrollida turvalisust kahel funktsionaalsusel ( Kasutaja ja postitused ).
SQL Injectioni eest on meie rakendus kaitstud.
Ilmselt ka registreeritud kasutaja luues, siis ka sellel ei teki probleeme SQL injectioniga.
