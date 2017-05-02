# PHP

http://php.net/ PHP 7 installieren

PHP Ordner in PATH hinzufügen!

## php.ini (die Development Version kopieren)
+ extensions aktivieren
  * php_gd2
  * php_mbstring
  * php_openssl
  * php_pdo_sqlite
  * php_sockets
  * php_sqlite3

+ `extension_dir = "ext"` setzen

## xdebug enable
1. Die richtige Version der xdebug DLL finden: https://xdebug.org/wizard.php
2. Entsprechend den Anweisungen die DLL installieren

# Dependency Management

[Composer](https://getcomposer.org) -> Windows Installer oder mit php und Wrapper (composer.bat)

# Texteditor

[Atom](https://atom.io/)

## Packages:

+ editorconfig
+ linter-php
+ php-debug (Port auf 9001 setzen) 
-> php.ini:
```
xdebug.remote_enable=1
xdebug.remote_host=127.0.0.1
xdebug.remote_connect_back=1    # Not safe for production servers
xdebug.remote_port=9001
xdebug.remote_handler=dbgp
xdebug.remote_mode=req
;xdebug.remote_autostart=true
```
+ php-cs-fixer

## Keymap anpassen:
```cson
'.platform-win32 .editor':
  'ctrl-alt-[': 'unset!'
  'ctrl-alt-=': 'unset!'
  'ctrl-alt-q': 'unset!'
```

# Flow Framework

+ `composer create-project neos/flow-base-distribution SquadIT-Development`
+ Settings.yaml anpassen
```yaml
TYPO3:
  Flow:
    persistence:
      backendOptions:
        driver: 'pdo_sqlite'
        name: './flow.sqlite'
        path: './flow.sqlite'
    core:
      phpBinaryPathAndFilename: 'php'
```
+ composer.json anpassen - require sollte folgendes beinhalten:
```
"require": {
        "neos/flow": "~4.0.0",
	"neos/twitter-bootstrap": "~3.0.0",
        "neos/imagine": "~3.0.0"
    }
```

Danach noch das Datenbankschema erstellen mit: `flow doctrine:create`

Ab hier dann dem [Flow Quickstart Guide](http://flowframework.readthedocs.io/en/stable/Quickstart/index.html#testing-the-installation) folgen

*Achtung:* Lokalen Server starten mit cmd: `flow server:run`

# Repo klonen in

```.../SquadIT-Development/Packages/Application/SquadIT.WebApp```

fertig :)