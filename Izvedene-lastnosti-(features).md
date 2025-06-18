# Modela za roke in glavo
Za pridobivanje ocene pozornosti voznika smo želeli, da bo po nalaganju video posnetka se sproti izvajal klic modelov za ugibanje števila rok na volanu in ugibanje smeri gledanja. Ta dva modela smo naredili tako, da smo prvo posneli učno množico na svojih telefonih pri ločljivosti `1280 px × 720 px`, pri frekvenci 30 sličic na sekundo. Smer gledanja je imela devet točk, število rok pa nič, ena ali dve. To učno množico smo potem naložili na `Ultralytics HUB` in nad njej trenirali dva `YOLO` modela. Model za roke se je učil **20 epohov**, model za glavo pa **sto**.

# Threading (nitenje)
Ko zaganjamo modele in video posnetek ni zaželeno, da aplikacija zamrzne. Ta problem razrešimo z implementacijo delavske funkcije v svoji niti, ki kliče oba modela ločeno od niti glavnega programa, da aplikacija ostane interaktivna. Ta delavska funkcija tudi kliče ocenjevalno funkcijo (evalvacija).

# Evalvacija pozornosti
Aplikacija temelji nad ugibanjem modelov, da vemo, kako prisoten voznik avtomobila dejansko je. Za to smo naredili funkcijo `evaluate`, ki prejme napoved modela rok in glave, ter število sekund odkar je bil prejšnje ugibanje drugačno. Ta rezultat se potem prikaže na grafičnemu vmesniku aplikacije na sredini, pod video posnetkom in izpisu modelov in nad prikazom točk na sliki in log izpisom. Ta prikaz potem izpiše oceno, odbitek in izpis, če voznik je ali ni pozoren med vožnjo, kjer je prag ocena pozornosti **70 %**.

# Interaktivni prikaz točke na sliki
Za namen prikaza voznikove usmerjenosti pogleda med zagonom programa smo uporabili sliko notranjosti avtomobila z devetimi prekrivnimi prosojnimi območji, ki zgledajo kot "škatle". Vsako območje je vizualno predstavljeno z odtenkom zelene barve in stopnjo prosojnosti, ki se spreminja glede na top 5 najbolj možnih izhodov modela glave.

# Prikaz video posnetka oz. slike
Aplikacija temelji nad napovedi modela na podlagi videoposnetka ali slike, za to je še najbolj ključno, da deluje prikaz video posnetka. Med nalaganjem le-tega cel program počaka, da je naloženo in potem se video prikazuje s frekvenco 30 sličic na sekundo. 

# Uporaba
Vse je uporabljeno na isti način. Prvo kliknemo na vrhu aplikacije in izberemo videoposnetek ali sliko, ki želimo naložiti. In se vse našteto zažene. 