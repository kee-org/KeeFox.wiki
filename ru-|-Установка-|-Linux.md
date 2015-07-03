Порядок установки и настройки KeeFox в Linux.

# Debian, Ubuntu, Mint

## Установка KeePass 2

KeePass 2 доступен как пакет `keepass2`. Для KeeFox требуется версия 2.19 или выше.

Для Ubuntu Precise, версия из пакета очень старая, поэтому вы должны, сперва, добавить [PPA KeePass 2](https://launchpad.net/%7Ejtaylor/+archive/keepass). Добавьте `ppa:jtaylor/keepass` в источники приложений, через графический интерфейс, либо выполните

    sudo add-apt-repository ppa:jtaylor/keepass

В [Ubuntu Quantal или позднее](http://packages.ubuntu.com/source/quantal/keepass2) и [Debian Wheezy или позднее](http://packages.debian.org/wheezy/keepass2) просто установите пакет из репозиториев:

    sudo apt-get install keepass2

Вам может также понадобится установить компиляторы Mono:

    sudo apt-get install mono-complete

## Установка допоплнения для Firefox
Вы можете использовать [PPA](https://en.wikipedia.org/wiki/Personal_Package_Archive), любезно предоставленный [Дэвидом Лечнером](http://lechnology.com/) или вы можете установить его вручную.
### Установка KeeFox и KeePassRPC с помощью PPA

 1. Откройте окно терминала

 2. Наберите следующие команды:

        sudo apt-add-repository ppa:dlech/keepass2-plugins
        sudo apt-get update && sudo apt-get install xul-ext-keefox

### Установка KeeFox вручную

Установие [дополнение KeeFox для Firefox](https://addons.mozilla.org/en-US/thunderbird/addon/keefox/) обычным способом (используя приведенную ссылку).

## Установка плагина KeePassRPC

Для взаимодействия с KeePass, KeeFox использует плагин KeePassRPC.

Если вы использовали PPA, KeePassRPC будет установлен автоматически как зависимость пакета `xul-ext-keefox`. Вам нет необходимости делать что-либо.

### Установка KeePassRPC вручную

Дополнение Firefox сохраняет плагин KeePassRPC в папку вашего профиля Firefox, но вам понадобиться установить его вручную:

 1. Создайте папку плагинов KeePass: `sudo mkdir /usr/lib/keepass2/plugins`

 2. Поместите файл `KeePassRPC.plgx` в папку вашего профиля Firefox (по умолчанию `~/.mozilla/firefox/[randomstring].default/`), в `/extensions/keefox@chris.tomlinson/deps/`. Перейдите в эту папку и установите его, используя

       sudo cp 'KeePassRPC.plgx' '/usr/lib/keepass2/plugins/'

### Завершение установки (для обоих методов)

Запустите `keepass2` (должно появиться окно с уведомлением об обработке нового плагина) и перезапустите Firefox, если вы уже не сделали этого. Должно появится диалоговое окно с запросом авторизовать KeeFox.

## Установка дополнения для Thunderbird

Если вы хотите использовать KeeFox в Thunderbird, [теперь сделайте так](https://github.com/luckyrat/KeeFox/wiki/en%20%7C%20Thunderbird).

Или, если вы используете PPA:

    sudo apt-get install xul-ext-keebird
