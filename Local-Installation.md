# Benötigte Software

Zur Entwicklung des Feedbacksystem wird folgende Software benötigt:
* Java (Version 11 - https://openjdk.org/projects/jdk/11/)
* Docker (https://docs.docker.com/engine/install/)
* Git (https://git-scm.com/)


# Einrichtung

## Github

### Account

Zum Arbeiten am eWiLL-System wird ein github.com Account benötigt. Dieser kann unter https://github.com/signup angelegt werden.

### Zugang

Um die notwendigen Berechtigungen zum Feedbacksystem Repository zu bekommen, Johannes Kunz per Mail (johannes.kunz@thm.mnd.de) den im vorherigen Schritt gewählten Nutzernamen zusenden.

### SSH

Es muss ein SSH-Schlüssel bei Github hinterlegt werden.

Eine Anleitung dafür kann unter https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account gefunden werden.

# Installation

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

Das Feedbacksystem ist nun unter https://localhost erreichbar.

Name/Passwort
**Admin**: Admin/Admin
**User**: User/User