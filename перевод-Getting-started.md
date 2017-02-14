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

## [package.json](http://gruntjs.com/getting-started#package.json)

Файл **package.json** расположен в корневом каталоге вашего проекта, рядом с **Gruntfile**. Запуск **npm install** в той же папке, где находится **package.json** установит правильную версию каждой зависимости, перечисленных в нём.

Есть несколько способов создать файл **package.json** для вашего проекта:

* Большинство шаблонов [grunt-init](http://gruntjs.com/project-scaffolding) автоматически создадут предназначенный для конкретного проекта файл **package.json**.
* Команда [npm init](https://docs.npmjs.com/cli/init) создаст базовый файл **package.json**.
* Начнем с примера ниже, и будем расширяться по мере необходимости, следуя этой [спецификации](https://docs.npmjs.com/files/package.json).
>             {
>                 "name": "my-project-name",
>                 "version": "0.1.0",
>                 "devDependencies": {
>                     "grunt": "~0.4.5",
>                     "grunt-contrib-jshint": "~0.10.0",
>                     "grunt-contrib-nodeunit": "~0.4.1",
>                     "grunt-contrib-uglify": "~0.5.0"
>                 }
>             }

## [Установка Grunt и gruntplugins](http://gruntjs.com/getting-started#installing-grunt-and-gruntplugins)

Самый простой способ добавить **Grunt** и **gruntplugins** к существующему **package.json** - это командa **npm install <module> --save-dev**. Мало того, что эта команда локально установит **<module>**, он автоматически будет добавлен в раздел [devDependencies](https://docs.npmjs.com/files/package.json#devdependencies), используя [tilde version range](https://docs.npmjs.com/misc/semver#tilde-ranges-123-12-1).

Например, это установит последнюю версию Grunt в вашей папке проекта, добавив его к devDependencies:
> npm install grunt --save-dev

То же самое можно сделать для gruntplugins и других модулей node. Как показано в следующем примере установки модуля задачи JSHint:
> npm install grunt-contrib-jshint --save-dev

На странице [плагинов](http://gruntjs.com/plugins) или [тут](https://www.npmjs.com/search?q=grunt) можно проверьте текущие и доступные gruntplugins для установки и использования их на вашем проекте.

Когда вы закончили работу, убедитесь, что обновленный файл **package.json** закоммичен на вашем проекте!

## [The Gruntfile](http://gruntjs.com/getting-started#the-gruntfile)

Файл **Gruntfile.js** или **Gruntfile.coffee** - это валидный JavaScript или CoffeeScript, расположенный в корне вашего проекта, рядом с **package.json**, и должен коммитится с сорцами вашего проекта.

Gruntfile состоит из следующих частей:
* функция оббертка ("wrapper" function)
* настройки для всего проекта и конкретных тасок
* загрузка плагинов Grunt и задач
* пользовательские задачи

### [Образец Gruntfile](http://gruntjs.com/getting-started#an-example-gruntfile)

В приведённом ниже **Gruntfile** метаданные проекта импортируются в конфигурацию Grunt из файла **package.json** и задача **uglify** плагина [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify) настроен минифицировать исходный файл и создать заглавный комментарий (баннер), используя эти метаданные. Когда в командной строке запускается комманда **grunt**, то задача **uglify** будет запущена по умолчанию.
>             module.exports = function(grunt) {
>             
>                 // Project configuration.
>                 grunt.initConfig({
>                     pkg: grunt.file.readJSON('package.json'),
>                     uglify: {
>                         options: {
>                             banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n'
>                         },
>                         build: {
>                             src: 'src/<%= pkg.name %>.js',
>                             dest: 'build/<%= pkg.name %>.min.js'
>                         }
>                     }
>                 });
>             
>                 // Load the plugin that provides the "uglify" task.
>                 grunt.loadNpmTasks('grunt-contrib-uglify');
>             
>                 // Default task(s).
>                 grunt.registerTask('default', ['uglify']);
>             
>             };

Теперь, когда вы видели весь Gruntfile, давайте посмотрим на его составные части.

### [Функция обертка](http://gruntjs.com/getting-started#the-wrapper-function)

Каждый Gruntfile (и gruntplugin) использует этот базовый формат, и весь код Grunt должен быть указан внутри этой функции:
>             module.exports = function(grunt) {
>                 // Do grunt-related things in here
>             };

### [Конфигурация проекта и задачи](http://gruntjs.com/getting-started#project-and-task-configuration)

Большинство задач Grunt полагаются на данные конфигурации, определенные в объекте, переданном методу [grunt.initConfig](http://gruntjs.com/api/grunt#grunt.initconfig).

В этом примере, `grunt.file.readJSON('package.json')` импортирует метаданные в формате JSON, хранящиеся в **package.json** в конфиге grunt. Поскольку `<% %>` строки шаблона могут ссылаться на любые свойства конфигурации, данные конфигурации такие как filepaths и file lists могут быть определены таким образом, чтобы уменьшить повторения.

Вы можете хранить любые произвольные данные внутри объекта конфигурации, до тех пор, пока нет конфликтов с свойствами ваших задач, в противном случае он будет игнорироваться. Кроме того, поскольку это JavaScript, вы не ограничены в формате JSON; вы можете использовать любые валидные JS. Вы даже можете программно сгенерировать конфигурацию, если это необходимо.

Как и большинство задач, задача **uglify** ожидает, что её конфигурация будет указано в свойстве с тем же именем. Здесь опция **banner** указывается, наряду с единственным таргетом по имени **build**, который минифицирует один исходный файл в один файл назначения.
>             // Project configuration.
>             grunt.initConfig({
>                 pkg: grunt.file.readJSON('package.json'),
>                 uglify: {
>                     options: {
>                         banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n'
>                     },
>                     build: {
>                         src: 'src/<%= pkg.name %>.js',
>                         dest: 'build/<%= pkg.name %>.min.js'
>                     }
>                 }
>             });

### [Загрузка Grunt плагинов и задач](http://gruntjs.com/getting-started#loading-grunt-plugins-and-tasks)

Многие часто используемые задачи, такие как конкатенация, минификация и линтинг доступны в виде плагинов. До тех пор пока плагин указан в **package.json** как зависимость, и был установлен с помощью **npm install**, он может быть включен в вашем **Gruntfile** с помощью простой команды:
>             // Load the plugin that provides the "uglify" task.
>             grunt.loadNpmTasks('grunt-contrib-uglify');

Примечание: комманда **grunt --help** выводит список всех доступных задач.

### [Пользовательские задачи](http://gruntjs.com/getting-started#custom-tasks)

Можно настроить Grunt выполнять одну или несколько задач по умолчанию, определив задачу **default**. В следующем примере, запуск **grunt** в командной строке без указания конкретной задачи будет запускать задачу **uglify**. **grunt** функционирует так же, как явный запуск **grunt uglify** или **grunt default**. Любое количество задач (с аргументами или без них) могут быть заданы в массиве.
>             // Default task(s).
>             grunt.registerTask('default', ['uglify']);

Если ваш проект требует задачи не предусмотренные плагинами Grunt, вы можете определить пользовательские задачи прямо в Gruntfile. Например, этот Gruntfile определяет полностью пользовательскую задачу **default**:
>             module.exports = function(grunt) {
>             
>                 // A very basic default task.
>                 grunt.registerTask('default', 'Log some stuff.', function() {
>                     grunt.log.write('Logging some stuff...').ok();
>                 });
>             
>             };

Пользовательские задачи не должны быть определены в **Gruntfile**; они могут быть определены во внешних файлах **.js** и загружены с помощью метода [grunt.loadTasks](http://gruntjs.com/api/grunt#grunt.loadtasks).

## [Дополнительное чтиво](http://gruntjs.com/getting-started#further-reading)

* Руководство по [установке grunt](http://gruntjs.com/installing-grunt) содержит подробную информацию об установке специфической, производственной (production) или девелоперской версии **Grunt** и **grunt-cli**.
* Руководство [Configuring Tasks](http://gruntjs.com/configuring-tasks) содержит подробные разъяснения о том, как настраивать задачи, цели, параметры и файлы внутри Gruntfile, наряду с объяснением шаблонов, глоббинга и импорта внешних данных.
* В руководстве [Creating Tasks](http://gruntjs.com/creating-tasks) перечислены различия между типами задач Grunt и показано несколько образцов.
* Дополнительные сведения о написании пользовательских задач или плагинов Grunt, см. в [документации для разработчиков](http://gruntjs.com/api/grunt).

***

[источник](http://gruntjs.com/getting-started)
