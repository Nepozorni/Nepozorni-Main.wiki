Pri sistemih Windows in Linux imamo podobno instalacijo, vendar je nekaj razlik. Pomembno je instalirati programe, ki so pogoj za delovanje aplikacije, vzpostaviti virtualno okolje in pravilne python knjižnice.
# Windows 🪟 
Instalirali bomo preko ukaznega poziva. 
## Instalacija pogojnih aplikacij
```
> winget install python3 git.git 
```

## Kloniranje repozitorija na osebni stroj. 
```
> git clone https://github.com/Nepozorni/Nepozorni-Main.git 
> cd .\Nepozorni-Main
```

## Ustvarjanje virtualnega območja
```
> python3.exe -m venv .venv
> .\.venv\Scripts\activate.bat
```

## Instaliranje knjižnjic
```
> pip install pillow opencv-python prometheus_client gputil psutil paho-mqtt
```

## Zagon aplikacije
```
> python3.exe app.py
```

# Debian in Ubuntu
```
$ sudo apt install python3 git 
```

## Kloniranje repozitorija na osebni stroj. 
```
$ git clone https://github.com/Nepozorni/Nepozorni-Main.git 
$ cd ./Nepozorni-Main
```

## Ustvarjanje virtualnega območja
```
$ python3 -m venv .venv
$ source ./.venv/bin/activate
```

## Instaliranje knjižnjic
```
$ pip install pillow opencv-python prometheus_client gputil psutil paho-mqtt
```

## Zagon aplikacije
```
$ python3 app.py
```

# Red Hat in Fedora
```
$ sudo dnf install python3 git 
```

## Kloniranje repozitorija na osebni stroj. 
```
$ git clone https://github.com/Nepozorni/Nepozorni-Main.git 
$ cd ./Nepozorni-Main
```

## Ustvarjanje virtualnega območja
```
$ python3 -m venv .venv
$ source ./.venv/bin/activate
```

## Instaliranje knjižnjic
```
$ pip install pillow opencv-python prometheus_client gputil psutil paho-mqtt
```

## Zagon aplikacije
```
$ python3 app.py
```

# Arch Linux 
```
$ pacman -S python3 git 
```

## Kloniranje repozitorija na osebni stroj. 
```
$ git clone https://github.com/Nepozorni/Nepozorni-Main.git 
$ cd ./Nepozorni-Main
```

## Ustvarjanje virtualnega območja
```
$ python3 -m venv .venv
$ source ./.venv/bin/activate
```

## Instaliranje knjižnjic
```
$ pip install pillow opencv-python prometheus_client gputil psutil paho-mqtt
```

## Zagon aplikacije
```
$ python3 app.py
```