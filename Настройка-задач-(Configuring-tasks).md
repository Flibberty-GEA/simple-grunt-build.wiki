[перевод Configuring tasks](http://gruntjs.com/configuring-tasks)

В этом руководстве объясняется, как настроить таски для вашего проекта с помощью **Gruntfile**. Если вы не знаете, что такое **Gruntfile**, пожалуйста, прочитайте руководство по [началу работы](http://gruntjs.com/getting-started) и гляньте [образец Gruntfile](http://gruntjs.com/sample-gruntfile).

# [Конфигурация Grunt](http://gruntjs.com/configuring-tasks#grunt-configuration)

Конфигурация тасков указываются в вашем **Gruntfile** в методе **grunt.initConfig**. Эта конфигурация будет в основном в свойствах с именами задач, но может содержать любые произвольные данные. До тех пор пока свойства не противоречат свойствам .которые требуются вашим задачам, в противном случае они будут игнорироваться.

Кроме того, поскольку это JavaScript, вы не ограничены в формате JSON; Вы можете использовать любой JavaScript здесь. Вы можете даже программно сгенерировать конфигурацию, если это необходимо.
>             grunt.initConfig({
>                 concat: {
>                     // concat task configuration goes here.
>                 },
>                 uglify: {
>                     // uglify task configuration goes here.
>                 },
>                 // Arbitrary non-task-specific properties.
>                 my_property: 'whatever',
>                 my_src_files: ['foo/*.js', 'bar/*.js'],
>             });

# [Конфигурирование и нацеливание задач](http://gruntjs.com/configuring-tasks#task-configuration-and-targets)

Когда задача выполняется, Grunt ищет её конфигурацию под свойством с тем же именем. Multi-задачи могут иметь несколько конфигураций, определяемых с помощью произвольного названных "целей (targets)". В приведенном ниже примере, задача **concat** имеет **foo** и **bar** цели, в то время как задача **uglify** имеет только цель **bar**.

>             grunt.initConfig({
>                 concat: {
>                     foo: {
>                         // concat task "foo" target options and files go here.
>                     },
>                     bar: {
>                         // concat task "bar" target options and files go here.
>                     },
>                 },
>                 uglify: {
>                     bar: {
>                         // uglify task "bar" target options and files go here.
>                     },
>                 },
>             });

Указание задачи и цели таким образом **grunt concat:foo** или **grunt concat:bar** будет обрабатывать только конфигурацию указанной цели, в то время как запуск **grunt concat** будет перебирать все цели, обрабатывая каждую по очереди. Обратите внимание, что если задача была переименована с помощью [grunt.task.renameTask](http://gruntjs.com/api/grunt.task#grunt.task.renametask), Grunt будет искать свойство с новым именем задачи в объекте конфигурации.

# [Options](http://gruntjs.com/configuring-tasks#options)

Внутри конфигурации таски, может быть задан параметр **options**, чтобы переопределить встроенные по умолчанию. Кроме того, каждая цель может иметь параметр **options**, которые являются специфическими для данной цели. Опции определённые на уровне цели, переопределяют опции определённые на уровне всего таска.

Объект options не является обязательным и может быть пропущен, если не требуется.
>             grunt.initConfig({
>                 concat: {
>                     options: {
>                         // Task-level options may go here, overriding task defaults.
>                     },
>                     foo: {
>                         options: {
>                             // "foo" target options may go here, overriding task-level options.
>                         },
>                     },
>                     bar: {
>                         // No options specified; this target will use task-level options.
>                     },
>                 },
>             });

# [Files](http://gruntjs.com/configuring-tasks#files)

Поскольку большинство задач, выполняют операции с файлами, Grunt имеет мощные абстракции для указания с какими файлами задача должна работать. Есть несколько способов определения **src-dest**(source-destination) (источник-назначение) мапинга файлов, предлагающих различную степень многословие и контроля. Любая мульти таска будет понимать все следующие форматы, так что выбирайте любой формат, который наилучшим образом соответствует вашим потребностям.

Все форматы файлов поддерживаются и **src** и **dest**, а форматы [Compact](http://gruntjs.com/configuring-tasks#compact-format) и [Files Array](http://gruntjs.com/configuring-tasks#files-array-format) поддерживают несколько дополнительных свойств:
* **filter** - допустимое [имя метода fs.Stats](https://nodejs.org/docs/latest/api/fs.html#fs_class_fs_stats) или функции, которой передается сопоставляемый **src** filepath  и возвращает true или false. [Смотрите примеры](http://gruntjs.com/configuring-tasks#custom-filter-function).
* **nonull** - если установлено значение **true**, то операция будет включать в себя non-matching патерны. В сочетании с **--verbose** флагом гранта, эта опция может помочь дебажить путь к файлу.
* **dot** - разрешает паттерны для сопоставления имен файлов, начинающихся с периода (period), даже если шаблон в явном виде не имеют период в этом месте.
* **matchBase** - если это установлено, то паттерн без косой черты будут сопоставляться с базовым именем пути, если бы оно содержало косую черту. Например, **a?b** будет соответсвовать пути **/xyz/123/acb**, но не **/xyz/acb/123**.
* **expand** - процесс динамического маппинга файлов src-dest приведен в разделе "[Динамическое создание объекта файлов](http://gruntjs.com/configuring-tasks#building-the-files-object-dynamically)" для получения дополнительной информации.
* другие свойства будут переданы в нижележащие библиотеки как опций сопоставления. См. [node-glob](https://github.com/isaacs/node-glob) и [minimatch](https://github.com/isaacs/minimatch) документацию, чтобы ознакомится с большим количеством опций.

## [Разница между Grunt и Task Options](http://gruntjs.com/configuring-tasks#difference-between-grunt-and-task-options)

Большинство задач, выполняют операции с файлами, поэтому Grunt обеспечивает встроенную инфраструктуру для извлечения файлов, которые задача должна обрабатывать. Преимущество состоит в том, что эта логика не должна быть реализована еще раз задачами авторов. Чтобы разрешить пользователю указать эти файлы, Grunt предоставляет такие опции, как **nonull** и **filter**.

В дополнение к files, чтобы работать, каждая задача имеет свои специфические потребности. Автор таски может хотеть разрешить его пользователю настроить некоторые параметры, чтобы переопределить дефолтное поведение. Эти специфически для таски options не следует путать с Grunt options, описанных ранее.

В целях дальнейшего уточнения этой разницы, давайте рассмотрим пример, который использует [grunt-contrib-jshint](https://github.com/gruntjs/grunt-contrib-jshint):
>             grunt.initConfig({
>                 jshint: {
>                     ignore_warning: {
>                         options: {
>                             '-W015': true,
>                         },
>                         src: 'js/**',
>                         filter: 'isFile'
>                     }
>                 }
>             });

Эта конфигурация использует Grunt опции **src** и **filter**, чтобы указать файлы для обработки. Он также использует специфическую для задачи grunt-contrib-jshint опцию **-W015**, для игнорирования конкретного предупреждения (имеющиго код W015).

## [Компактный (Compact) формат](http://gruntjs.com/configuring-tasks#compact-format)

Эта форма позволяет единственный файловый мапинг src-dest для каждой цели. Чаще всего он используется для read-only таск, таких как [grunt-contrib-jshint](https://github.com/gruntjs/grunt-contrib-jshint), где требуется одно свойство **src**, и свойство **dest** не актуально. Этот формат также поддерживает дополнительные свойства для src-dest маппинга файла.
>             grunt.initConfig({
>                 jshint: {
>                     foo: {
>                         src: ['src/aa.js', 'src/aaa.js']
>                     },
>                 },
>                 concat: {
>                     bar: {
>                         src: ['src/bb.js', 'src/bbb.js'],
>                         dest: 'dest/b.js',
>                     },
>                 },
>             });

## [Объект Files формат](http://gruntjs.com/configuring-tasks#files-object-format)

Эта форма поддерживает мульти маппинг src-dest для каждой цели, где имя свойства - конечный file, и его value - исходник файла(ов). Таким образом может быть задано любое количество src-dest маппингов файлов, но дополнительные свойства не могут быть указаны в маппинге.
>             grunt.initConfig({
>                 concat: {
>                     foo: {
>                         files: {
>                             'dest/a.js': ['src/aa.js', 'src/aaa.js'],
>                             'dest/a1.js': ['src/aa1.js', 'src/aaa1.js'],
>                         },
>                     },
>                     bar: {
>                         files: {
>                             'dest/b.js': ['src/bb.js', 'src/bbb.js'],
>                             'dest/b1.js': ['src/bb1.js', 'src/bbb1.js'],
>                         },
>                     },
>                 },
>             });

## [Массив Files формат](http://gruntjs.com/configuring-tasks#files-array-format)

Эта форма поддерживает src-dest маппинг для нескольких файлов для конкретной цели, в то же время позволяя дополнительные свойства для маппинга.
>             grunt.initConfig({
>                 concat: {
>                     foo: {
>                         files: [
>                             {src: ['src/aa.js', 'src/aaa.js'], dest: 'dest/a.js'},
>                             {src: ['src/aa1.js', 'src/aaa1.js'], dest: 'dest/a1.js'},
>                         ],
>                     },
>                     bar: {
>                         files: [
>                             {src: ['src/bb.js', 'src/bbb.js'], dest: 'dest/b/', nonull: true},
>                             {src: ['src/bb1.js', 'src/bbb1.js'], dest: 'dest/b1/', filter: 'isFile'},
>                         ],
>                     },
>                 },
>             });

* [Старый формат](http://gruntjs.com/configuring-tasks#older-formats)

Формат файла dest-as-target является пережитком, который использовался до появления мульти задач (multi tasks) и целей (targets), где filepath назначения (destination) на самом деле имя цели (target name). К сожалению, поскольку имена целей - это пути к файлам (filepaths), запуск grunt task:target затруднителен. Кроме того, вы не можете указать на уровне цели параметры или дополнительные свойства для src-dest маппинга файлов.

Этот формат устарел (deprecated), избегайте его там, где это возможно.
>             grunt.initConfig({
>                 concat: {
>                     'dest/a.js': ['src/aa.js', 'src/aaa.js'],
>                     'dest/b.js': ['src/bb.js', 'src/bbb.js'],
>                 },
>             });

## [Пользовательская функция Filter](http://gruntjs.com/configuring-tasks#custom-filter-function)

Свойство filter может помочь вам спланировать (target) files с большой степенью детализации. Просто используйте правильное [имя метода fs.Stats](https://nodejs.org/docs/latest/api/fs.html#fs_class_fs_stats). Ниже продемонстрирован clean, который выполнится только если паттерн соответствует актуальному файлу:
>             grunt.initConfig({
>                 clean: {
>                     foo: {
>                         src: ['tmp/**/*'],
>                         filter: 'isFile',
>                     },
>                 },
>             });

Или создайте свою собственную функцию **filter** и возвращайте **true** или **false** для сопоставления файлов. Например тут будут очищены только те папки, которые пусты:
>             grunt.initConfig({
>                 clean: {
>                     foo: {
>                         src: ['tmp/**/*'],
>                         filter: function(filepath) {
>                             return (grunt.file.isDir(filepath) && require('fs').readdirSync(filepath).length === 0);
>                         },
>                     },
>                 },
>             });

Другой пример, который использует [globbing](http://gruntjs.com/configuring-tasks#globbing-patterns) и [expand: true](http://gruntjs.com/configuring-tasks#building-the-files-object-dynamically) возможности, позволяет избежать перезаписи файлов, которые уже существуют в пункте назначения:
>             grunt.initConfig({
>                 copy: {
>                     templates: {
>                         files: [{
>                             expand: true,
>                             cwd: ['templates/css/'],     // Родительская папка оригинальных шаблонов CSS
>                             src: '**/*.css',             // Собирает все `*.css` файлы в родительской папке (и ее вложенных папках)
>                             dest: 'src/css/',            // Сохраняет собранные `*.css` файлы в вашу папку `src/css/`
>                             filter: function (dest) {    // `dest`, в данном случае, является filepath каждого сверяемого `src`
>                                 var cwd = this.cwd,        // Настраивает переменные (это описаны только для вашего удобства)
>                                     src = dest.replace(new RegExp('^' + cwd), '');
>                                 dest = grunt.task.current.data.files[0].dest;
>                                 return (!grunt.file.exists(dest + src));    // Копирует файлы `src` ТОЛЬКО если их пункты назначения незаняты
>                             }
>                         }]
>                     }
>                 }
>             });

Имейте в виду, описанная выше методология не учитывает [переименованные свойства](http://gruntjs.com/configuring-tasks#building-the-files-object-dynamically) при проверке существования назначения.

## [Паттерны глобирования](http://gruntjs.com/configuring-tasks#globbing-patterns)

Часто бывает нецелесообразно указывать все пути к файлам исходникам индивидуально, поэтому Grunt поддерживает расширение имени файла (также известно как глобирование) через встроенные библиотеки [node-glob](https://github.com/isaacs/node-glob) и [minimatch](https://github.com/isaacs/minimatch).

Хотя это не всеобъемлющее руководство по паттернам глобирования, знайте что это значит в файловом пути:
* `*` совпадает с любым количеством символов, но не `/`
* `?` соответствует одному символу, но не `/`
* `**` совпадает с любым количеством символов, в том числе `/`, до тех пор, пока это встречается в пути единовжды
* `{}` позволяет разделенный запятыми список выражений "or"
* `!` в начале паттерна будет отрицать совпадение (match)

Большинство людей должны знать, что `foo/*.js` будет соответствовать всем файлам с расширением `.js` в подкаталоге `foo/`, а `foo/**/*.js` будет соответствовать всем файлам с расширением `.js` в подкаталоге `foo/` и всем его подкаталогам.

Кроме того, для того, чтобы упростить сложные паттерны глобирования, Grunt позволяет указывать массивы путей к файлам или паттерны глобирования. Шаблоны обрабатываются по порядку с !-prefixed матчем исключающем соответствующие файлы из набора результатов. Набор результатов уникальный.

Например:
>             // Можно указать отдельные файлы:
>             {src: 'foo/this.js', dest: ...}
>             // Или массив файлов:
>             {src: ['foo/this.js', 'foo/that.js', 'foo/the-other.js'], dest: ...}
>             // Или обобщить с использованием паттерна глобирования:
>             {src: 'foo/th*.js', dest: ...}
>             
>             // Этот одиночный node-glob паттерн:
>             {src: 'foo/{a,b}*.js', dest: ...}
>             // Также может быть записана следующим образом:
>             {src: ['foo/a*.js', 'foo/b*.js'], dest: ...}
>             
>             // Все файлы .js в foo/, в альфа порядке (alpha order):
>             {src: ['foo/*.js'], dest: ...}
>             // Здесь сначала bar.js, а затем оставшиеся файлы, в альфа порядке:
>             {src: ['foo/bar.js', 'foo/*.js'], dest: ...}
>             
>             // Все файлы в альфа порядке, за исключением bar.js:
>             {src: ['foo/*.js', '!foo/bar.js'], dest: ...}
>             // Все файлы в альфа порядке, с bar.js в конце.
>             {src: ['foo/*.js', '!foo/bar.js', 'foo/bar.js'], dest: ...}
>             
>             // Шаблоны (templates) могут быть использованы в путях к файлам (filepaths) или паттернах глобирования:
>             {src: ['src/<%= basename %>.js'], dest: 'build/<%= basename %>.min.js'}
>             // Но они могут также ссылаться на списки файлов, определенные в другом месте в конфига:
>             {src: ['foo/*.js', '<%= jshint.all.src %>'], dest: ...}

Более подробная информация о синтаксисе шаблона глобинга находится в документации к [node-glob](https://github.com/isaacs/node-glob) и [minimatch](https://github.com/isaacs/minimatch).

## [Динамическое создание объекта файлов](http://gruntjs.com/configuring-tasks#building-the-files-object-dynamically)

Если вы хотите обрабатывать большое количество отдельных файлов, несколько дополнительных свойств (additional properties) могут быть использованы для создания динамического списка файлов. Эти свойства могут быть определены в обоих форматах маппинга: [Compact](http://gruntjs.com/configuring-tasks#compact-format) и [Files Array](http://gruntjs.com/configuring-tasks#files-array-format).

**expand** установленное в **true** позволит использовать следующие свойства:
* **cwd** - все сравнения src относительны к этому пути (не включая этот путь). Родительская папка. 
* **src** - путь к паттернам для сравнения, относительный к **cwd**.
* **dest** - префикс пути назначения.
* **ext** - заменит существующее расширение с таким значением по сгенерированному пути **dest**.
* **extDot** - используется для указания периода, который указывает нахождение расширения. Может принимать либо "**first**" (расширение начинается после первого периода в имени файла) или '**last**' (расширение начинается после последнего периода), и по умолчанию устанавливается на "**first**" [Добавлено в версии 0.4.3]

* **flatten** - удалить все части путей (path parts) из сгененированных путей dest. 
* **rename** - внедряет настроенную функцию, которая возвращает строку, содержащую новый пункт назначения и имя файла. Эта функция вызывается для каждого совпавшего **src** файла (после переименования расширения (extension) и уплощения (flattening)). [Больше информации](http://gruntjs.com/configuring-tasks#the-rename-property).

В следующем примере, задача **uglify** будет видеть один и тот же список отображений src-dest файлов для обоих **static_mappings** и **dynamic_mappings** целей, так как Grunt будет автоматически распространять динамический маппинг объекта files на 4 отдельных статических src-dest файла, маппинг предполагающий найти 4 файла при выполнении задачи.

Любое сочетание статического src-dest и динамического src-dest маппингов файлов может быть точно определено.
>             grunt.initConfig({
>                 uglify: {
>                     static_mappings: {
>                         // Поскольку этот src-dest маппинг файлов описывается вручную,
>                         // каждый раз, когда новый файл добавляется или удаляется, Gruntfile должен быть обновлен.
>                         files: [
>                             {src: 'lib/a.js', dest: 'build/a.min.js'},
>                             {src: 'lib/b.js', dest: 'build/b.min.js'},
>                             {src: 'lib/subdir/c.js', dest: 'build/subdir/c.min.js'},
>                             {src: 'lib/subdir/d.js', dest: 'build/subdir/d.min.js'},
>                         ],
>                     },
>                     dynamic_mappings: {
>                         // Grunt будет искать "**/*.js" в разделе "lib/", при запуске задачи "uglify"
>                         // и будет строить соответствующий маппинг src-dest файла,
>                         // так что вам не нужно обновлять Gruntfile при добавлении или удалении файлов.
>                         files: [
>                             {
>                                 expand: true,     // Включить динамическое расширение.
>                                 cwd: 'lib/',      // Src соотносится относительно этого пути.
>                                 src: ['**/*.js'], // Фактические паттерны для матчинга.
>                                 dest: 'build/',   // Префикс (первая часть адреса) пути назначения.
>                                 ext: '.min.js',   // Путь конечной точки назначения файлов будет имеют это расширение (окончательная часть адреса).
>                                 extDot: 'first'   // Расширения в именах файлов начинаются после первой точки
>                             },
>                         ],
>                     },
>                 },
>             });

## [Свойство rename](http://gruntjs.com/configuring-tasks#the-rename-property)

Свойство **rename** является уникальным, так как единственное допустимое значение для него является функцией JavaScript. Хотя функция возвращает строку, вы не можете просто использовать строку в качестве значения для переименования (сделав это вы получите ошибку: _Property 'rename' of object # is not a function_). В следующем примере, задача **copy** создаст резервную копию файла **README.md**.
>         grunt.initConfig({
>             copy: {
>                 backup: {
>                     files: [{
>                         expand: true,
>                         src: ['docs/README.md'],    // Файл README.md был указан для резервного копирования
>                         rename: function () {       // Значение для переименования должно быть функцией
>                             return 'docs/BACKUP.txt'; // Функция должна возвращать строку с полным местом назначения
>                         }
>                     }]
>                 }
>             }
>         });

Когда функция вызывается, **dest** и соответственный путь **src** передаются в функцию и могут быть использованы для возвращения строки вывода. В следующем примере, файлы копируются из папки **dev** в папку **dest**, и переименованы так, чтобы в имени не было слова "beta".
>             grunt.initConfig({
>                 copy: {
>                     production: {
>                         files: [{
>                             expand: true,
>                             cwd: 'dev/',
>                             src: ['*'],
>                             dest: 'dist/',
>                             rename: function (dest, src) {          // Занчения `dest` и `src`могут быть переданы в функцию
>                                 return dest + src.replace('beta',''); // Параметр `src` переименовывается; параметр `dest` остается тем же самым
>                             }
>                         }]
>                     }
>                 }
>             });

Если несколько соответствий **src** пути переименованы в то же самое назначение(т.е. если два различных файлы переименовываются в один и тот же файл), каждый выходной сигнал будет добавлен в массив источников для него.

# [Templates (шаблоны)](http://gruntjs.com/configuring-tasks#templates)

Шаблоны, указанные с помощью `<% %>` будут автоматически расширены, когда задачи прочитают их из конфигурации. Шаблоны будут расширены рекурсивно до последнего.

Весь объект конфигурации является контекст, в котором урегулированы свойства. дополнительные, грантовские и его собственные методы доступны внутри шаблонов, например, `<%= grunt.template.today('yyyy-mm-dd') %>`.
* `<%= prop.subprop %>` - расширение к значению **prop.subprop** в конфигурации, независимо от типа. Шаблоны, такие как этот, могут быть использованы для ссылки не только на строковые значения, но и массивы или другие объекты.
* `<% %>` - выполнит произвольный инлайн JavaScript код. Это полезно для управления потоком или зацикливания.

Учитывая пример конфигурации CONCAT задач ниже, работает черновую CONCAT:.. Образец будет генерировать файл с именем Build / abcde.js конкатенацией баннер / * ABCDE * / со всеми файлами, соответствующих Foo / * JS + бар / * JS + BAZ / * .js.

Имеющийся ниже пример конфигурации задачи **concat**, запущеный **grunt concat:sample** будет генерировать файл с именем build/abcde.js конкатенирующий баннер `/* abcde */ ` со всеми файлами, соответствующими  `foo/*.js + bar/*.js + baz/*.js`.
>             grunt.initConfig({
>                 concat: {
>                     sample: {
>                         options: {
>                             banner: '/* <%= baz %> */\n',   // '/* abcde */\n'
>                         },
>                         src: ['<%= qux %>', 'baz/*.js'],  // [['foo/*.js', 'bar/*.js'], 'baz/*.js']
>                         dest: 'build/<%= baz %>.js',      // 'build/abcde.js'
>                     },
>                 },
>                 // Произвольные свойства, используемые в шаблонах конфигурации задачи.
>                 foo: 'c',
>                 bar: 'b<%= foo %>d', // 'bcd'
>                 baz: 'a<%= bar %>e', // 'abcde'
>                 qux: ['foo/*.js', 'bar/*.js'],
>             });

# [Импорт внешних данных](http://gruntjs.com/configuring-tasks#importing-external-data)

В следующем Gruntfile метаданные проекта импортируются в конфигурацию Grunt из файла **package.json** и плагина [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify) задачи **uglify** настроенной на минификацию исходного файла и динамическое создание баннера, используя эти метаданные.

Grunt имеет **grunt.file.readJSON** и **grunt.file.readYAML** методы импорта для форматов JSON и YAML.

>             grunt.initConfig({
>                 pkg: grunt.file.readJSON('package.json'),
>                 uglify: {
>                     options: {
>                         banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n'
>                     },
>                     dist: {
>                         src: 'src/<%= pkg.name %>.js',
>                         dest: 'dist/<%= pkg.name %>.min.js'
>                     }
>                 }
>             });

***

[источник](http://gruntjs.com/configuring-tasks)