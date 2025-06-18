# Modela za roke in glavo
Za pridobivanje ocene pozornosti voznika smo želeli, da bo po nalaganju video posnetka se sproti izvajal klic modelov za ugibanje števila rok na volanu in ugibanjesmeri gledanja. Ta dva modela smo naredili tako, da smo prvo posneli učno množico na svojih telefonih pri ločljivosti `1280 px × 720 px`, pri frekvenci 30 sličic na sekundo. Smer gledanja je imela devet točk, število rok pa nič, ena ali dve. To učno množico smo potem naložili na `Ultralytics HUB` in nad njej trenirali dva `YOLO` modela. Model za roke se je učil **20 epohov**, model za glavo pa **sto**.

# Threading (nitenje)
Ko zaganjamo modele in video posnetek ni optimalno, da aplikacija zamrzne. Ta problem razrešimo z implementacijo delavske funkcije v svoji niti, ki kliče oba modela ločeno od niti glavnega programa, da aplikacija ostane interaktivna. Ta delavska funkcija tudi kliče ocenjevalno (evalvacijsko) funkcijo.

# Evalvacija pozornosti
Aplikcacija temelji nad ugibanjem modelov, da vemo, kako prisoten voznik avtomobila dejansko je. Za to smo naredili funkcijo `evaluate`, ki prejme napoved modela rok in glave, ter število sekund odkar je bil prejšnje ugibanje drugačno. Ta rezultat se potem prikaže na grafičnemu vmesniku aplikacije na sredini, pod video posnetkom in izpisu modelov in nad prikazom točk na sliki in log izpisom. Ta prikaz potem izpiše oceno, odbitek in izpis, če voznik je ali ni pozoren med vožnjo, kjer je prag ocena pozornosti `70 %`.

# Interaktivni prikaz točke na sliki
Med zaganjanjem programa smo želeli imeti nek prikaz, da vidimo kam voznik avtomobila gleda. To so potem naredili tako, da smo vseh devet območij definirali z uporabo slike notranjosti avtomobila in devet prosojnih "škatel", kjer se glede na sigurnost vsake točke pobarva bolj neprosojno in zeleno.

# Prikaz video posnetka oz. slike
Aplikacija temelji nad napovedi modela na podlagi videoposnetka ali slike, za to je še najbolj ključno, da deluje prikaz video posnetka. Med nalaganjem le-tega cel program počaka, da je naloženo in potem se video prikazuje s frekvenco 30 sličic na sekundo. 

# Uporaba
Vse je uporabljeno na isti način. Prvo kliknemo na vrhu aplikacije in izberemo videoposnetek ali sliko, ki želimo naložiti. In se vse našteto zažene. 