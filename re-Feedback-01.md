# Путевые заметки № 01

- [Feedback-01](Feedback-01)

[beta]: https://www.dropbox.com/s/wrpgccqze202auj/Sirius.zip?dl=0

## По поводу имени

> Не перейти ли нам на передовую модную методику?

Зачем, у нас же нет планов выпускать каждый год новую версию?
## Улучшение JS API
#### Глобальные объекты и иерархия
#### Имена для табов (магические константы)

По этим двум пунктам нужно будет подумать, сходу не могу ничего предложить.

#### Запуск программ: сборка командной строки

Будет два варианта запуска

`execute(FileName,Arguments,StartHidden)`

`execute(FileName,Arguments[],StartHidden)`

В последнем случае принимается массив аргументов:

`job.execute('utils\\ncl.exe',['/c',a,],true)`

## JavaScript

Про версию JavaScript можно почитать тут:

[JavaScript Host Environment](http://doc.qt.io/qt-5/qqmlengine.html)

[Imports Within JavaScript Resources](http://doc.qt.io/qt-5/qtqml-javascript-imports.html)

[List of JavaScript Objects and Functions](http://doc.qt.io/qt-5/qtqml-javascript-functionlist.html)

Пример:

```js
.import "common/savekol.js" as Ext
function run()
{
    job.setMessage("Раскрой NCL");
    if(job.getCurrentTaskName()==="")
        return;
    //формируем INI файл с настройками NCL
    var nclIni='[Settings]\r\n';
    nclIni+='Dist='+job.getProperty('DistDetToDet')+'\r\n';
    nclIni+='S_Dist='+job.getProperty('DistDetToSheet')+'\r\n';
    nclIni+='Algoritm='+job.getProperty('SelectAlgorithm')+'\r\n';
    nclIni+='Build block='+job.getProperty('BuildBlock')?"1":"0"+'\r\n';
    nclIni+='Block step='+job.getProperty('BuildBlockStep')+'\r\n';
    nclIni+='Align block='+job.getProperty('RectOptimisation')+'\r\n';
    nclIni+='[Nest]\r\n';
    nclIni+='Step='+job.getProperty('StepCount')+'\r\n';
    nclIni+='Step_angle='+job.getProperty('Rotate')+'\r\n';
    nclIni+='Mirror='+job.getProperty('Mirror')?"1":"0"+'\r\n';
    nclIni+='Sort='+job.getProperty('Sorting')+'\r\n';
    nclIni+='Optimization='+job.getProperty('RectOptimisation')+'\r\n';
    nclIni+='Move='+job.getProperty('MoveOptimisation')+'\r\n';
    nclIni+='Box iteration='+job.getProperty('BoxIteration')+'\r\n';
    nclIni+='Box strong='+job.getProperty('BoxComplexity')+'\r\n';
    nclIni+='Box rotate='+job.getProperty('BoxRotate')?"1":"0"+'\r\n';
    nclIni+='Guillotine='+job.getProperty('BoxGilotine')?"1":"0"+'\r\n';
    //сохраняем INI файл
    job.saveToFile(job.getPath(0)+'\\utils\\ncl.ini',nclIni);

    var a=Ext.saveKOL(); //Сохраняем заадние в формате KOL. Функция возвращает имя созданного файла.
    job.execute('utils\\ncl.exe',['/c',a,],true); //Запуск программы
    job.switchToTab(1); //После завершения программы переключиться на вкладку с результатом
}

```

Только вместо `require` - `.import` (это я поменять не могу, остальное решаемо).

## XML для файлов конфигурации

> Честно говоря, увидеть в 2018 году файл конфигурации в формате XML - это, оказывается, больно.

А мне нравится, поддерживается "из коробки" почти везде плюс куча различных редакторов. 

## Файл задания на раскрой

> у нас DBS-файлы по старинке лежат отдельно
> (кстати, зачем они в подпапке?
> может класть их прямо в папку задания?),
ну, например, job папку можно почистить не выбирая файлы геометрии

> а вот например T-Flex не парится,
> а прямо вставляет геометрию внутрь своего
> задания на раскрой

тогда нужно разработать какой-то внутренний формат хранения геометрии

## Проблемные DXF

> Короче,
> через меня в последнее время пробегают DXF-файлы,
> на которых много софта затыкается.
> Вот в частности и `Sirius 3.0` тоже
> (по крайней мере у меня).

Посмотрю.

## Технические вопросы

### Git: Почему не используем?

Пока нет времени разобраться.

### Статическая сборка (без DLL)

В Qt с ней не все так просто, нужно собирать из исходников всю среду Qt с поддержкой статической сборки. Это, конечно, не сложно но зачем?
