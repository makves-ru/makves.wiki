**_Потребуется:_**

* _Windows 7 и выше_
* _права администратора_


# Статус службы на локальном компьютере.

Посмотреть статус всех запущенных служб на компьютере.

````
get-service
````
![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_00.png)

Каждая строка является объектом службы. И имеет свои свойства. 
Чтобы открыть их нужно передать эти объекты в команду `Get-Member`

````
get-service | get-member
````

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_01.png)

Чтобы получить информацию об одной службе (например Windows Update):

````
get-service wuauserv | select Displayname,Status,Can*
````

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/ps_services_control/04_02.png)

Для вызова справочной информации:

````
help get-service
````
Полная справка:

````
help get-service -full
````

# Статус службы на удаленном компьютере

Имея достаточные права, можно опросить сетевую машину без включения функции удаленного управления PowerShell

````
get-service spooler -ComputerName DESKTOP-TVIHAP8
````

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_04.png)

Для запроса нескольких машин, перечислите их через запятую

# Фильтрация служб

Фильтрация осуществляется с помощью командлета Where-Object (Сокращение Where).

Например чтобы получить все службы со статусом "остановлено"

````
get-service | where {$_.status -eq 'stopped'}
````

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_05.png)

Чтобы получить информацию по одной службе (например wuauserv) на нескольких машинах. Вывод отформатируем в таблицу

````
get-service -computername @('DESKTOP-TVIHAP8','DESKTOP-TVIHAP8','DESKTOP-TVIHAP8') | where {$_.name -eq 'wuauserv'} | Format-Table Name,Status,Computername -autosize
````

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_06.png)

Запрос отдельных служб с фильтрацией. Например все запущенные, начинающиеся на win службы на удаленной машине 

````
get-service "win*" -comp DESKTOP-TVIHAP8 | where {$_.status -eq 'running'}
````

Можно сгруппировать по свойству статуса. Положим ее в переменную А. 

````
$A = get-service -computername DESKTOP-TVIHAP8 | Group-Object -Property Status
````

Переменная $A является объектом GroupInfo
````
$A
````

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_07.png)

Получилась коллекция связанных служб. 

````
$A.Get(0).group
````

![](https://github.com/makves-ru/makves/raw/master/_wiki/_img/ps_services_control/04_08.png)


