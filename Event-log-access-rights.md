# Права на доступ к журналу событий (How to get Security Log with non-administrative user)

Права требуются для корректной работы PowerShell командлетов `Get-WinEvent` и `Get-EventLog`.

Сначала добавим пользователя в группу Event Log Readers (Читатели журнала событий)

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/Log_permission/05_01.png)
![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/Log_permission/05_02.png)

Журнал Security, это единственный раздел сервиса Eventlog который не наследует права доступа от корня. 
Поэтому заходим в редактор реестра. Для этого пишем `regedit` в строке выполнить.

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/Log_permission/05_03.png)

В реестре находим ветку `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\Security`

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/Log_permission/05_04.png)

Правой мышью по Security > Разрешения (Permissions)

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/Log_permission/05_05.png)

В открывшемся окне, добавляем нашего пользователя и наделяем его правом чтения (read). Жмем применить.

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/Log_permission/05_06.png)


