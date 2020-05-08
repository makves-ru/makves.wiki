## Инструменты управления удаленными серверами (RSAT)

_Важно! Установить RSAT можно только на профессиональных и корпоративных версиях Windows._

Чтобы проверить, есть ли уже установленные компоненты, нужно запустить powershell
от администратора. 

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_00.png)

И вписать следующую команду.
````
Get-WindowsCapability -Name RSAT* -Online
````
![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_01.png)

NotPresent - значит не установлено.
Чтобы установить сразу все доступные компоненты RSAT, выполните следующую команду:
````
Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability –Online
````
Для работы скриптов платформы Makves этого будет достаточно.

***
### Для ручной установки RSAT на Windows 10 версий 1809 и выше:

Перейдите в окно параметры Windows 

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_02.png)

Приложения

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_03.png)

Дополнительные возможности

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_04.png)

Добавить компонент
Тут вы можете добавить все компоненты RSAT.
***
Для более старых версий windows требуется скачать RSAT с сайта Microsoft 

Для Windows 10 [https://www.microsoft.com/ru-RU/download/details.aspx?id=45520](https://www.microsoft.com/ru-RU/download/details.aspx?id=45520)
Для Windows 7  [https://www.microsoft.com/ru-RU/download/details.aspx?id=7887](https://www.microsoft.com/ru-RU/download/details.aspx?id=7887)

Далее войти в панель управления

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_05.png)

Выберете пункт Программы (Программы и компоненты)

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_06.png)

Включение или отключение компонентов Windows

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_07.png)

Находим Remote Server Administration Tools 

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/rsat/06_08.png)

Тут мы можем добавить все компоненты RSAT

***
Для установки на windows server 2019:

Ввести в powershell:

````
Install-WindowsFeature -IncludeAllSubFeature RSAT
````

