# 1. PHP

http://php.net/ PHP 7 installieren

PHP Ordner in PATH hinzufügen!

## php.ini (die Development Version verwenden)
+ extensions aktivieren
  * php_gd2
  * php_mbstring
  * php_openssl
  * php_pdo_sqlite
  * php_sockets
  * php_sqlite3

## xdebug enable
1. Die richtige Version der xdebug DLL finden: https://xdebug.org/wizard.php
2. Entsprechend den Anweisungen die DLL installieren

# 2. Dependency Management

[Composer](https://getcomposer.org) -> Windows Installer oder mit php und Wrapper (composer.bat)

# 3. Texteditor

[Atom](https://atom.io/)

## Packages:

+ editorconfig
+ linter-php

## Keymap anpassen:
```cson
'.platform-win32 .editor':
  'ctrl-alt-[': 'unset!'
  'ctrl-alt-=': 'unset!'
  'ctrl-alt-q': 'unset!'
```

# 4. Version Control

Github Desktop

# 5. Flow Framework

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
Ab hier dann dem [Flow Quickstart Guide](http://flowframework.readthedocs.io/en/stable/Quickstart/index.html#testing-the-installation) folgen