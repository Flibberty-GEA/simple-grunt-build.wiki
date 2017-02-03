[перевод](http://gruntjs.com/sample-gruntfile)

На этой странице мы посмотрим на создание **Gruntfile**, который покрывает обычные потребности простого проекта. Если вы уже знаете, как создать Gruntfile и вы ищете быстрый пример, вот один из них:
>             module.exports = function(grunt) {
>             
>                 grunt.initConfig({
>                     jshint: {
>                         files: ['Gruntfile.js', 'src/**/*.js', 'test/**/*.js'],
>                         options: {
>                             globals: {
>                                 jQuery: true
>                             }
>                         }
>                     },
>                     watch: {
>                         files: ['<%= jshint.files %>'],
>                         tasks: ['jshint']
>                     }
>                 });
>             
>                 grunt.loadNpmTasks('grunt-contrib-jshint');
>                 grunt.loadNpmTasks('grunt-contrib-watch');
>             
>                 grunt.registerTask('default', ['jshint']);
>             
>             };

# [Требования](http://gruntjs.com/sample-gruntfile#requirements)

Каждый проект имеет свои собственные потребности, но большинство из них имеют нечто общее. В этом руководстве мы представляем вам несколько Grunt плагинов для автоматизации основных требований. Конечная цель, чтобы научить вас, как настроить Grunt плагины, так что вы сможете использовать их в своих проектах.

Ради примера, давайте предположим, что вы создаете библиотеку JavaScript. Типичная структура папок имеет следующие папки: **src**, **dist**, и **test**. Папка **src** (иногда **app**) содержит исходный код библиотеки, вашего авторства. Папка **dist** (иногда называемая **build**) содержит минифицированную версию исходного кода. Уменьшенный файл - такой файл, где все ненужные символы, такие как пробелы, новые строки, комментарии удаляются, не оказывая влияния на функциональность исходного кода. Уменьшение исходного кода особенно полезно для пользователей проекта, поскольку это уменьшает объем данных, которые должны быть переданы. Наконец, папка **test** содержит код для тестирования проекта. Эта конфигурация будет использоваться в последующих разделах при создании конфигурации **Gruntfile**.

При разработке библиотеки и релизе новой версии есть несколько задач, которые нужно выполнить на регулярной основе. Например, вы можете захотеть гарантировать, что код, который вы пишете придерживается передовых практик, или, что код, который вы написали, не приводит к неожиданному поведениею. Чтобы сделать это, вы можете использовать инструмент под названием [JSHint](http://jshint.com/about/). Grunt имеет официальный плагин для него под названием [grunt-contrib-jshint](https://github.com/gruntjs/grunt-contrib-jshint), который мы будем использовать в этом примере. В частности, вы можете захотеть гарантировать, что когда вы изменяете ваш код, вы не нарушаете никаких правил или наилучших практик. Таким образом, хорошая стратегия состоит в том, чтобы проверить код при каждом изменении. Чтобы сделать это, мы рассмотрим Grunt плагин. который называется [grunt-contrib-watch](https://github.com/gruntjs/grunt-contrib-watch). Последний запускает заранее определённые задачи, такие как grunt-contrib-jshint, всегда когда файлы добавляются, измененяются или удаляются.

Проверки того, что ваш исходный код следует передовому опыту не достаточно, чтобы гарантировать, что он стабилен и не содержит ошибок. Для того, чтобы создать надежный проект, вы должны протестировать его. Для этого есть несколько подходящих библиотек, например, [QUnit](https://qunitjs.com/) или [Jasmine](https://jasmine.github.io/). В этом руководстве мы опишем, как настроить QUnit, и, в частности [grunt-contrib-qunit](https://github.com/gruntjs/grunt-contrib-qunit), чтобы протестировать свой код.

Когда речь идет о дистрибуции вашей работы, вы хотите предложить минимальную версию. Чтобы создать минимизированную версию, вам нужен плагин Grunt такой как [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify). Кроме того, есть вероятность, что вы разделили код в нескольких файлах. Несмотря на то, что это хорошая практика для разработчика, вы хотите, чтобы пользователи получили только один файл. Поэтому, прежде чем минимизировать код, вы должны объединить исходные файлы для создания одного. Для достижения этой цели вам нужен плагин Grunt [grunt-contrib-concat](https://github.com/gruntjs/grunt-contrib-concat).

Подводя итог, в данном руководстве мы будем использовать следующие пять плагинов:
* grunt-contrib-uglify
* grunt-contrib-qunit
* grunt-contrib-concat
* grunt-contrib-jshint
* grunt-contrib-watch

Если вы хотите знать, как выглядит конечный результат, весь Gruntfile можно найти в нижней части этой страницы.

# [Настройка Gruntfile](http://gruntjs.com/sample-gruntfile#setting-up-the-gruntfile)

Первая часть - функция "обертка", которая инкапсулирует конфигурацию Grunt.
>             module.exports = function(grunt) {
>             };

В этой функции мы можем инициализировать объект конфигурации:
>             grunt.initConfig({
>             });

Далее, мы можем сохранить настройки проекта из файла **package.json** в свойство **pkg**. Это позволяет ссылаться (refer) на значения свойств (values of properties) в пределах нашего файла **package.json**, как мы увидим в ближайшее время.
>             pkg: grunt.file.readJSON('package.json')

На данном этапе мы получим это:
>             module.exports = function(grunt) {
>                 grunt.initConfig({
>                     pkg: grunt.file.readJSON('package.json')
>                 });
>             };

Теперь мы можем определить конфигурацию для каждой из задач, которые мы упоминали. Объект конфигурации (configuration object) для плагина живет как свойство на объекте конфигурации, который часто разделяет тоже самое имя, что и плагин. Конфигурация для **grunt-contrib-concat** идет в объекте конфигурации под ключом **concat**, как показано ниже:
>             concat: {
>                 options: {
>                     // define a string to put between each file in the concatenated output
>                     separator: ';'
>                 },
>                 dist: {
>                     // the files to concatenate
>                     src: ['src/**/*.js'],
>                         // the location of the resulting JS file
>                         dest: 'dist/<%= pkg.name %>.js'
>                 }
>             }

Обратите внимание, как в фрагменте кода (snippet) выше мы ссылаемся на имя свойства (**name**), которое находится в файле формата JSON. Мы получаем к нему доступ с помощью **pkg.name**, ранее определив свойство **pkg** для результата загрузки файла  , который затем запарсен в объект JavaScript. Grunt имеет простой механизм шаблонов для вывода значений свойств в объекте конфигурации. Здесь мы объявляем задачу (**concat**) конкатенировать все файлы, которые существуют в **src/** и заканчиваться на **.js**.

Теперь давайте настроим плагин **grunt-contrib-uglify**, который минифицирует код JavaScript:
>             uglify: {
>                 options: {
>                     // the banner is inserted at the top of the output
>                     banner: '/*! <%= pkg.name %> <%= grunt.template.today("dd-mm-yyyy") %> */\n'
>                 },
>                 dist: {
>                     files: {
>                         'dist/<%= pkg.name %>.min.js': ['<%= concat.dist.dest %>']
>                     }
>                 }
>             }

Этот фрагмент кода говорит плагину **grunt-contrib-uglify** создать файл в **dist/**, содержащий результат минимизации файлов JavaScript. При этом мы используем `<%= concat.dist.dest %>`, так uglify будет минифицировать файл, который произвела задача concat.

До этого момента, мы настроили плагины для создания дистрибутивной версии библиотеки. Теперь пришло время использовать **grunt-contrib-qunit** для автоматизации тестирования кода. Чтобы сделать это, нам нужно указать местоположение тестовых файлов, которые являются HTML-файлами с которыми сможет работать QUnit. Полученный код приводится ниже:
>             qunit: {
>                 files: ['test/**/*.html']
>             },

После этого, настало время настроить конфигурацию, чтобы гарантировать, что код проекта придерживается лучших практик. JSHint является инструментом, который может обнаружить проблемы или потенциальные проблемы, такие как высокая цикломатическая сложность, использование оператора равенства вместо оператор строгого равенства, а также определения неиспользуемых переменных и функций.

Мы рекомендуем вам проанализировать с **grunt-contrib-jshin**t все файлы JavaScript вашего проекта, в том числе **Gruntfile** и тестовые файлы. Пример конфигурации **grunt-contrib-jshint** ниже:
>             jshint: {
>                 // define the files to lint
>                 files: ['Gruntfile.js', 'src/**/*.js', 'test/**/*.js'],
>                     // configure JSHint (documented at http://www.jshint.com/docs/)
>                     options: {
>                     // more options here if you want to override JSHint defaults
>                     globals: {
>                         jQuery: true,
>                             console: true,
>                             module: true
>                     }
>                 }
>             }

Этот плагин принимает массив файлов, а затем объект опций (object of options). Это всё [описано на сайте JSHint](http://jshint.com/docs/). Если вы счастливы с плагином по умолчанию, нет необходимости переопределять их в Gruntfile.

Последний плагин, который осталось настроить - **grunt-contrib-watch**. Мы будем использовать его для запуска тасков **jshint** и **qunit** как только файлы JavaScript будут добавлены, удалены или изменены. При обнаружении каких-либо из указанных изменений файлов (здесь мы используем те же самые файлы, которые мы отдали на проверку JSHint), таска watch будет выполнять задачи, в том порядке в котором мы их задали. Это может быть запущено из командной строки с **grunt watch**.

Превратим предыдущее описание в конфигурацию для результатов **grunt-contrib-watch** в приведенном ниже фрагменте кода:
>             watch: {
>                 files: ['<%= jshint.files %>'],
>                     tasks: ['jshint', 'qunit']
>             }

С помощью этого сниппета, мы устанавливаем конфигурацию для всех плагинов, упомянутых во введении. Последний шаг, чтобы выполнить это - загрузить Grunt плагины которые нам нужны. Все они должны быть предварительно установлены через npm.
>             grunt.loadNpmTasks('grunt-contrib-uglify');
>             grunt.loadNpmTasks('grunt-contrib-jshint');
>             grunt.loadNpmTasks('grunt-contrib-qunit');
>             grunt.loadNpmTasks('grunt-contrib-watch');
>             grunt.loadNpmTasks('grunt-contrib-concat');

И, наконец, установим некоторые таски. Наиболее важными из этих задач является задача по умолчанию **default**:
>             // this would be run by typing "grunt test" on the command line
>             grunt.registerTask('test', ['jshint', 'qunit']);
>             
>             // the default task can be run just by typing "grunt" on the command line
>             grunt.registerTask('default', ['jshint', 'qunit', 'concat', 'uglify']);

Таска default выполняется при вызове **Grunt** без указания задачи для выполнения (**grunt**, а не **grunt default**).

# [Полученный Gruntfile](http://gruntjs.com/sample-gruntfile#the-resulting-gruntfile)

Если вы следовали этому руководству правильно, вы должны иметь следующий Gruntfile:
>             module.exports = function(grunt) {
>             
>                 grunt.initConfig({
>                     pkg: grunt.file.readJSON('package.json'),
>                     concat: {
>                         options: {
>                             separator: ';'
>                         },
>                         dist: {
>                             src: ['src/**/*.js'],
>                             dest: 'dist/<%= pkg.name %>.js'
>                         }
>                     },
>                     uglify: {
>                         options: {
>                             banner: '/*! <%= pkg.name %> <%= grunt.template.today("dd-mm-yyyy") %> */\n'
>                         },
>                         dist: {
>                             files: {
>                                 'dist/<%= pkg.name %>.min.js': ['<%= concat.dist.dest %>']
>                             }
>                         }
>                     },
>                     qunit: {
>                         files: ['test/**/*.html']
>                     },
>                     jshint: {
>                         files: ['Gruntfile.js', 'src/**/*.js', 'test/**/*.js'],
>                         options: {
>                             // options here to override JSHint defaults
>                             globals: {
>                                 jQuery: true,
>                                 console: true,
>                                 module: true,
>                                 document: true
>                             }
>                         }
>                     },
>                     watch: {
>                         files: ['<%= jshint.files %>'],
>                         tasks: ['jshint', 'qunit']
>                     }
>                 });
>             
>                 grunt.loadNpmTasks('grunt-contrib-uglify');
>                 grunt.loadNpmTasks('grunt-contrib-jshint');
>                 grunt.loadNpmTasks('grunt-contrib-qunit');
>                 grunt.loadNpmTasks('grunt-contrib-watch');
>                 grunt.loadNpmTasks('grunt-contrib-concat');
>             
>                 grunt.registerTask('test', ['jshint', 'qunit']);
>             
>                 grunt.registerTask('default', ['jshint', 'qunit', 'concat', 'uglify']);
>             
>             };

[источник](http://gruntjs.com/sample-gruntfile)