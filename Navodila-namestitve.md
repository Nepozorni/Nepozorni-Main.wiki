Pri sistemih Windows in Linux imamo podobno instalacijo, vendar je nekaj razlik. Pomembno je instalirati programe, ki so pogoj za delovanje aplikacije, vzpostaviti virtualno okolje in pravilne python knjižnice.
Namestitev poteka proti ukaznega poziva. 
# Windows 🪟 
## namestitev potrebnih programov
```
> winget install --id=Python.Python.3
> winget install --id=Git.Git
> py -m ensurepip --upgrade
```

## Kloniranje repozitorija na osebni stroj. 
```
> git clone https://github.com/Nepozorni/Nepozorni-Main.git 
> cd .\Nepozorni-Main
```

## Ustvarjanje virtualnega območja
```
> py -m venv .venv
> .\.venv\Scripts\activate.bat
```

## Instaliranje knjižnjic
```
> pip install pillow opencv-python prometheus_client gputil psutil paho-mqtt
```

## Zagon aplikacije
```
> py app.py
```

# GNU/Linux 🐧 
## namestitev potrebnih programov
Prvo stopnjo bo treba instalirati glede na vašo distribucijo, napisane so najbolj uporabljene.
### Debian in Ubuntu
```
$ sudo apt install python3-dev git 
```
### RHEL in Fedora
```
$ sudo dnf install python3 git
```
### Arch Linux
```
$ pacman -S python git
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

# MacOS🍎 
## namestitev potrebnih programov
### Namestitev Homebrew
```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
### Namestitev ostalih programov
```
$ brew install python git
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
