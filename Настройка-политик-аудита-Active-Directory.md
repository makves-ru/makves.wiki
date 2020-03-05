1. Включение и настройка политики аудита.
1. Включение аудита объектов AD.
1. Настройка журнала событий безопасности.

## 1. Включение и настройка политики аудита.
***
Заходим в Group Policy Management Console (можно найти в Administrator Tools)

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_01.png)
 
Далее ищем Default Domain Controllers Policy и нажимаем изменить (Edit).

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/0_0.png)

Далее:
Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Audit Policy 
ищем Audit Account Management.

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_02.png)

Ставим галочки Define, Success

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_03.png)

Далее ищем Audit directory services access и по аналогии ставим галочки Define, Success.

В дереве переходим на позицию  User Rights Assignment.
(Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment)

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_04.png)

 и ищем Manage auditing and secutiry log . Ставим Define И выбираем нужные пользователя или группу (Add User/Group (Default = Administrator))

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_05.png)

## 2. Включение аудита объектов AD
***
Запустите Active Directory Users and Coputers из Administrator Tools 

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_07.png)

Убеждаемся что во вкладке вид стоит галочка advaced feutures

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_09.png)

Кликаем Domain правой кнопкой мыши и выбираем Properties 

![](https://github.com/Madnikulin50/makves/blob/master/doc/_img/audit/01_08.png)

Заходим во вкладку Secutiry и нажимаем кнопку Advanced, там выбираем вкладку Auditing
Выбрать «Everyone» Убедитесь, что следующие пункты отключены:

Full Control
List Contents
Read all properties
Read permissions
 
Выберите «Apply these auditing entries to objects and/or containers within this container only»

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_10.png)

Далее ОК, ОК, ОК :)

## 3. Настройка журнала событий безопасности.
***
Теперь следует вернуться в Group Policy Management Console и нажать Edit на Default Domain Controllers Policy)
Найти в дереве event log (Computer configuration > Policies > Windows Settings > Security Settings > Local Policies > Event Log)

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_12.png)

Выбрать пункт Maximum security log size поставить галку Define указать максимальное объем лога 130048 

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_11.png)

По аналогии для Retain security log Ставим Define и указываем количество дней 14 жмем ОК.

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_13.png)

И для Retention method for security log ставим Define и указываем параметр Overwrite events as needed. Жмем ОК.

![](https://raw.githubusercontent.com/Madnikulin50/makves/master/doc/_img/audit/01_14.png)

* Важно! Проверьте доступное дисковое пространство

***
[Настройка аудита файловых ресурсов](https://github.com/Madnikulin50/makves/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B0%D1%83%D0%B4%D0%B8%D1%82%D0%B0-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D1%81%D1%83%D1%80%D1%81%D0%BE%D0%B2)