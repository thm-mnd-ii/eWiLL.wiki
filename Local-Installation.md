# Benötigte Software

Zur Entwicklung des Feedbacksystem wird folgende Software benötigt:
* Java (Version 11)
* Docker
* Git
  
## Java

> Die einzige momentan unterstützte Java Version ist **Java 11**.
{.is-warning}

Java 11 kann wie folgt installiert werden:

### Betriebssystem {.tabset}
#### Linux (Ubuntu, Debian, etc.)

Java kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo apt-get install openjdk-11-jdk
```

#### Linux (Fedora)

Java kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo dnf install java-11-openjdk.x86_64
```

#### Linux (Arch, Manjaro, etc.)

Java kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo pacman -S jdk11-openjdk
```

#### Linux (Nixos)

Hinzufügen von `openjdk11` zu `home.packages` oder `environment.systemPackages` in den entsprechenden `.nix` Dateien oder mit:

#### Windows

Unter Windows kann Java mit folgendem Befehl installiert werden:

```ps
winget install -e --id Microsoft.OpenJDK.11
```

Alternative kann eine ZIP zur manuellen Installation von https://jdk.java.net/archive/ heruntergeladen werden.

#### Mac

Java kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
brew install java11
sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk
```

## Docker

Es wird empfohlen eine aktuelle Docker Version zu verwenden. Dies kann wie folgt installiert werden:

### Betriebssystem {.tabset}
#### Linux (Ubuntu, Debian, etc.)
Eine Anleitung zur Installation von Docker kann unter https://docs.docker.com/engine/install/ubuntu/ gefunden werden.

#### Linux (Fedora)
Eine Anleitung zur Installation von Docker kann unter https://docs.docker.com/engine/install/fedora/ gefunden werden.

#### Linux (Arch, Manjaro, etc.)

Docker kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo pacman -S docker
```

#### Linux (Nixos)
Hinzufügen von `virtualisation.docker.enable = true;` zu `/etc/nixos/configuration.nix`.

#### Windows
Eine Anleitung zur Installation von Docker kann unter https://docs.docker.com/desktop/install/windows-install/ gefunden werden.

#### Mac
Eine Anleitung zur Installation von Docker kann unter https://docs.docker.com/desktop/install/mac-install/ gefunden werden.

## Git

### Betriebssystem {.tabset}
#### Linux (Ubuntu, Debian, etc.)
Git kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo apt-get install git
```

#### Linux (Fedora)
Git kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo dnf install git
```

#### Linux (Arch, Manjaro, etc.)

Java kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
sudo pacman -S git
```

#### Linux (Nixos)

Hinzufügen von `git` zu `home.packages` oder `environment.systemPackages` in den entsprechenden `.nix` Dateien.

#### Windows

Unter Windows kann Git mit folgendem Befehl installiert werden:

```ps
winget install -e --id Git.Git
```

Alternative kann Git auch über einen Installer von https://git-scm.com/download/windows installiert werden.

#### Mac

Java kann über den Paketmanager mit folgendem Befehl installiert werden:
```sh
brew install git
```

# Einrichtung

## Github

### Account

Zum Arbeiten am Feedbacksystem wird ein github.com Account benötigt. Dieser kann unter https://github.com/signup angelegt werden.

### Zugang

Um die notwendigen Berechtigungen zum Feedbacksystem Repository zu bekommen, Max Stephan per Mail (Mail-Adresse kann unter [Team](/team) gefunden werden) den im vorherigen Schritt gewählten Nutzernamen zusenden.

### SSH

Es muss ein SSH-Schlüssel bei Github unter hinterlegt werden.

Eine Anleitung dafür kann unter https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account gefunden werden.

# Installation

### Betriebssystem {.tabset}
#### Linux/Mac

> Damit `docker-compose` ohne Root-Rechte funktioniert muss der ausführende Nutzer in der `docker` Gruppe sein. Dies kann mit `sudo gpasswd -a $(whoami) docker` erreicht werden.
{.is-info}

```sh
git clone git@github.com:thm-mni-ii/feedbacksystem.git
cd feedbacksystem
docker compose up -d --build
```

#### Windows
```ps
git clone git@github.com:thm-mni-ii/feedbacksystem.git
cd feedbacksystem
docker compose up -d --build
```

# Entwickler spezifisches Setup

Falls am Frontend entwickelt werden soll die [hier](/fbs/run-frontend) beschriebenen Schritten folgen.

# Party :tada:

> Es kann einen Moment dauern bis das Feedbackssystem bereit ist.
{.is-info}

Das Feedbacksystem ist nun unter https://localhost erreichbar.

**Nutzername:** `admin`
**Passwort:** `AWObcEyYi6SZaYKU9daTgKt`