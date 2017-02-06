[перевод](http://gruntjs.com/api/grunt.task)

//TODO

# [grunt.task.registerMultiTask](http://gruntjs.com/api/grunt.task#grunt.task.registermultitask)

Зарегистрировать "мульти задачу." Мульти задача является задачей, которая неявно перебирает все свои названные подсвойств (они же цели targets), если не был точно указаны конкретные цели. В дополнение к дефолтным свойствам и методам, дополнительные определённые мульти задачные свойства доступны внутри функции задач в качестве свойств этого **this** объекта.

Многие из вложенных задач, в том числе jshint, concat и uglify состоят из нескольких задач (являются мульти тасками).

> grunt.task.registerMultiTask(taskName, description, taskFunction)

С учетом указанной конфигурации, этот пример мульти таски будет выводить лог **foo: 1,2,3**, если Grunt был запущен с помощью **grunt log:foo**, или будет выводить лог **bar: hello world**, если Grunt был запущен с помощью **grunt log:bar**. Если Grunt был запущен как **grunt log**, тогда сначала будет выведен лог **foo: 1,2,3**, потом **bar: hello world** и затем** baz: false**.
>             grunt.initConfig({
>                 log: {
>                     foo: [1, 2, 3],
>                     bar: 'hello world',
>                     baz: false
>                 }
>             });
> 
>             grunt.task.registerMultiTask('log', 'Log stuff.', function() {
>                 grunt.log.writeln(this.target + ': ' + this.data);
>             });

См. документацию [creating tasks](http://gruntjs.com/creating-tasks), для большего количества примеров мульти таск.

Этот метод также доступен как [grunt.registerMultiTask](http://gruntjs.com/api/grunt#grunt.registermultitask).

//TODO

[источник](http://gruntjs.com/api/grunt.task)
