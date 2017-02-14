[перевод](http://gruntjs.com/getting-started)

Grunt и Grunt плагины устанавливаются и управляются с помощью [npm](https://www.npmjs.com/), менеджера пакетов [Node.js](https://nodejs.org/en/). Grunt 0.4.x требует стабильных версий Node.js >= 0.8.0. Нечетные номера версий Node.js считаются нестабильными версиями развития.

Перед установкой Grunt убедитесь, что ваш [npm](https://www.npmjs.com/) актуальной версии, запустив **npm update -g npm** (это может потребовать **sudo** на некоторых системах).

Если вы уже установили Grunt и теперь ищите быстрое руководство по использованию, пожалуйста, смотрите [пример Gruntfile](https://github.com/Flibberty-GEA/simple-grunt-build/wiki/%D0%9E%D0%B1%D1%80%D0%B0%D0%B7%D0%B5%D1%86-Gruntfile) и [как настроить таски](https://github.com/Flibberty-GEA/simple-grunt-build/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87-(Configuring-tasks)).

## [Установка интерфейса командной строки (CLI)](http://gruntjs.com/getting-started#installing-the-cli)

Используете Grunt 0.3? См. [Grunt 0.3 Notes](http://gruntjs.com/upgrading-from-0.3-to-0.4#grunt-0.3-notes)

Для того, чтобы приступить к работе, вам следует установить интерфейс командной строки для Grunt (CLI) на глобальном уровне. Возможно, вам придется использовать sudo (для OSX, *nix, BSD и др.) или запустить командную оболочку (command shell) от имени администратора (для Windows). Для установки grunt-cli выполните следующую команду:
> npm install -g grunt-cli

Это включит команду **grunt** в вашем системном пути (system path), что позволит ей быть запущеной из любого каталога.

Обратите внимание, что установка **grunt-cli** не устанавливает менеджер задач Grunt! Работа Grunt CLI проста: запустить версию Grunt, который был установлен для **Gruntfile**. Это позволяет установить несколько версий Grunt на одном компьютере одновременно.

## [Как работает CLI](http://gruntjs.com/getting-started#how-the-cli-works)

Каждый раз, когда запускается комманда **grunt**, она ищет локально установленный Grunt с помощью **require()** node-а. Благодаря этому, вы можете запустить **grunt** из любой вложенной папки в вашем проекте.

Если локально установленный Grunt найден, CLI загружает локальную установку библиотеки Grunt, применяет настройки с **Gruntfile**, и выполняет любые таски, которые необходимо выполнить при запуске. Для того чтобы действительно понять, что происходит, [читайте код](https://github.com/gruntjs/grunt-cli/blob/master/bin/grunt).

## [Работа с существующим проектом Grunt](http://gruntjs.com/getting-started#working-with-an-existing-grunt-project)

Предположим что Grunt CLI установлен и конфигурация проекта уже выполнена в [package.json](https://github.com/Flibberty-GEA/simple-grunt-build/wiki/Package.json) и [Gruntfile](https://github.com/Flibberty-GEA/simple-grunt-build/wiki/%D0%9E%D0%B1%D1%80%D0%B0%D0%B7%D0%B5%D1%86-Gruntfile), для начала работы с Grunt выполним следующие действия:
* Перейдите в корневой каталог проекта.
* Установить зависимости проекта с **npm install**.
* Запуск Grunt с **grunt**.

Это все что нужно сделать. Установочные задачи Grunt могут быть просмотрены, запустив **grunt --help**, но как правило, хорошая идея - начать с документации проекта (lol).

## [Подготовка нового проекта Grunt](http://gruntjs.com/getting-started#preparing-a-new-grunt-project)

Типичная установка будет включать добавление двух файлов в ваш проект: **package.json** и **Gruntfile**.

**package.json**: Этот файл используется [npm](https://www.npmjs.com/) для хранения метаданных для проекта, опубликованных в качестве npm модулей. Вам следует перечислить сам grunt и Grunt плагины необходимые для вашего проекта в **devDependencies** в файле **package.json**.

**Gruntfile**: Этот файл называется **Gruntfile.js** или **Gruntfile.coffee** и используется для настройки и определения тасок и загрузки плагинов Grunt. Когда эта документация упоминает Gruntfile имеется в виду файл, который является либо Gruntfile.js либо Gruntfile.coffee.