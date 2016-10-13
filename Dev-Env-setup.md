# 1. Server

[xampp](https://www.apachefriends.org/download.html) - die Version mit PHP7
Bei der Installation können PEAR, Tomcat, Mercury, Filezilla abgewählt werden

**Achtung!** Unter Windows das Xampp Control Panel als Administrator ausführen, dann laufen auch die Subprozesse als Admin. Spart einiges an grauen Haaren :)

## xdebug enable
1. Die richtige Version der xdebug DLL finden: https://xdebug.org/wizard.php
2. Entsprechend den Anweisungen die DLL installieren
3. In der php.ini die Extension laden
```
[XDebug]
zend_extension = "c:/pfad/zur/xdebug.dll"
```

# 2. Dependency Management

[Composer](https://getcomposer.org) -> Windows Installer

# 3. Texteditor

[Atom](https://atom.io/)

Packages:

+ editorconfig
+ linter-php

Achtung: Paket *autoflow* deaktivieren - kann zu komischen Problemen mit dem *@* führen :D

# 4. Version Control

Github Desktop

# 5. Flow Framework

Installation wie in der Doku angegeben http://flowframework.readthedocs.io/en/stable/Quickstart/index.html

Als Ordner am Besten `x:\xampp\htdocs\flow` nehmen. Dann in der Configuation/Settings.yaml.example das .example hinten wegnehmen und folgendes anpassen:
```yaml
    core:
      phpBinaryPathAndFilename: "x:/pfad/zur/php.exe"
    persistence:
      backendOptions:
        user: 'root'
        dbname: 'db'
```

Danach auf die Kommandozeile wechseln (als Admin unter Windows): `flow doctrine:migrate` um die Datenbank mit Leben zu befüllen