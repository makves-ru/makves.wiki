Запуск скриптов сбора информации


Войти в управление групповыми политиками Ctrl+R вписать команду gpmc.msc

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_01.png)

Выбрать нужный домен. Кликнуть правой клавишей мыши и нажать “Создать объект групповой политики в этом домене и связать его”

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_02.png)

Задать название групповой политики

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_03.png)

Найти Объект политики кликнуть правой клавишей мыши и нажать изменить

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_04.png)

Пройти по пути Конфигурация компьютера - Политики - Конфигурация Windows - Сценарии. Справа выбрать Автозагрузка.

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_05.png)

В появившемся окне свойств выбрать “Сценарии PowerShell” и нажать кнопку показать файлы.

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_06.png)

Откроется папка политики каталога sysVol на ближайшем контроллере домена. Сюда надо перетащить файл вашего скрипта.

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_07.png)

После этого нужно проверить разрешения на чтение и выполнение (Read & Execute) у вашего скрипта или всего каталога ...Machine\Scripts\Startup для компьютеров домена.
Вызвать свойства - войти в безопасность - изменить - добавить  и дать доступ компьютерам домена на чтение/чтение и выполнение.

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_08.png)

Теперь необходимо вернуться в настройку свойств сценариев автозагрузки - войти в сценарии powershell и нажать кнопку добавить 

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_09.png)

В появившемся окне нажать кнопку обзор и выбрать нужный скрипт

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_10.png)

После добавления сценарий отобразится в списке

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_11.png)

Для корректного выполнения скриптов PowerShell при загрузке компьютера нужно настроить время задержки перед запуском с помощью политики в разделе конфигурация компьютера - административные шаблоны - система - групповая политика ( Computer Configuration -> Administrative Templates -> System -> Group Policy) Справа найти политику Настроить задержку сценария входа (Configure Logon Script Delay) 

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_12.png)

Отметьте пункт “включено” и укажите задержку в минутах. Обычно это 1-2 минуты

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_13.png)

По умолчанию в настройках безопасности Windows запрещен запуск PowerShell скриптов. Возвращаемся в сценарии PowerShell, находим наш сценарий и нажимаем изменить

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_14.png)

Для того, чтобы скрипт отрабатывался беспрепятственно и без предупреждений запускаем его в режиме Bypass. 
Заполняем параметры следующим образом:

`-Noninteractive -ExecutionPolicy Bypass –Noprofile -file %~dp0myscript.ps1`

Белиберда в виде `%~dp0` преобразуется в UNC путь до каталога со скриптом

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_16.png)

***
### Если мы не хотим, чтобы скрипт запускался на серверах, то нужно сделать WMI фильтр.

Для этого ищем Фильтры WMI в управлении групповой политикой, нажимаем правой клавишей мыши и выбираем “Создать”

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_17.png)

Задаем имя фильтра и назначение, нажимаем добавить. 

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_18.png)

В появившемся окне пишем:

* пространство имен -  `root\CIMv2`
* запрос - `Select * from Win32_OperatingSystem where ProductType="1"`

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_19-1.png)

Далее ок - сохранить.

Возвращаемся к нашей политике. И в графе Фильтр WMI выбираем из списка наш фильтр FilterWorkstation

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/RunScriptGPO/09_20.png)


Объект групповой политики создан, осталось только разрешить его репликацию между различными контроллерами домена. 