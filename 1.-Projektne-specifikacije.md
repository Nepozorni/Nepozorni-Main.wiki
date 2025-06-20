# Opredelitev projekta

Namen projekta skupine Nepozorni je razviti aplikacijo za nadzor pozornosti voznika med vožnjo. Aplikacija omogoča analizo videoposnetkov ali slik, ki na podlagi dveh ločenih YOLO modelov ocenjuje položaj glave in število rok voznika na volanu. Na podlagi teh dveh ocen se nato izračuna ocena pozornosti ter prikaže vizualizacijo zaznanih točk na sliki kabine avta.

## Uporabljeni modeli
Aplikacija uporablja dva YOLOv8 in YOLOv11 modela (Classifier). Za zaznavanje položaja glave se uporablja YOLOv11, ki vrne območje izmed 9 predefiniranih območij, v katero voznik gleda.  

![Območje zaznav položaja glave](https://media.discordapp.net/attachments/1354835302845518097/1382403297373192272/tocke-new.png?ex=68519e65&is=68504ce5&hm=0d57bbb50167f320e38468160178199ca2949487e3276795c76c61e1c653b54a&=&format=webp&quality=lossless&width=1872&height=730)

Model vrne eno izmed možnosti:
* Box1
* Box2
* Box3
* Box4
* Box5
* Box6


Za zaznavanje števila rok na volanu se pa uporablja model YOLOv8, ki vrne, če so na volanu obe roki (two_hands), one roka (one_hand) ali brez rok (no_hands).

## Delovanje točkovnega sistema
TODO

# Komu je aplikacija namenjena?
Aplikacija je namenjena predvsem avtošolam za analizo vožnje kandidatov in posameznikom, ki bi izboljšali pozornost med vožnjo in s tem varnost pri vožnji. 

# Opis rešitve
Implementacija projekta vključuje:
* Grafični vmesnik, ki je implementiran s Pythonom z uporabo knjižice **tkinker**, ki omogoča nalaganje videoposnetkov (v formatih `.avi, .mp4, .mov, .mkv`) in slik (v formatih `.png, .jpg, .jpeg`) ter prikaz rezultatov obeh modelov,
* integracijo dveh YOLO modelov za zaznavo položaja glave in števila rok na volanu,
* neprekinjeno posodabljanje rezultatov med predvajanjem videa,
* izračun ocene pozornosti glede na rezultate modelov,
* interaktivni prikaz zaznanih območij na sliki,
* prikaz stanja pozornosti voznika.

# Sistemske zahteve
* Python 3.9 ali novejši
* Nameščene knjižice: `tkinker`, `PIL`, `opencv-python`, `threading`, `queue`
* **NEOBVEZNO (za pospešeno delovanje)**: Nvidia grafična kartica (CUDA cores)

Zahtevane knjižice se naložijo z naslednjim ukazom:
```pip install pillow opencv-python prometheus_client gputil psutil paho-mqtt```