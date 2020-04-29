## Настройка аудита на файловых ресурсах

Для того, чтобы можно было настраивать аудит файлов и папок необходимо предварительно включить эту возможность через локальные (или в случае если у Вас используется Microsoft AD групповые) политики безопасности.
Нажимаем Ctrl+R и в строке выполнить пишем secpol.msc

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_00.png?raw=true)

В открывшемся окне локальных политик ищем Security Settings > Local Policies > Audit Policy > Aydit object access  

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_01.png?raw=true)

Кликаем два раза, и ставим галочки Success и  Failure. Нажимаем OK.

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_02.png?raw=true)

Для включения групповой политики нужно воспользоваться оснасткой Group Policy Management

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/Ad_Auditing/01_01.png)

Находим Default Domain Controolers Policy нажимаем правой мышью и кликаем Edit 

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/Ad_Auditing/0_0.png) 

В окне Group Policy Management Editor ищем computer configuration > Policies > Windows Settings > Local Policies > Audit Policy

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_08.png?raw=true)

Выбираем audit policy access
Устанавливаем флажки Define, Success, Failure

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_09.png)

Так же есть возможность детальной настройки аудита для файлов, и файловых шар
Для этого в Group Policy Management Editor находим Advanced Audit Policy Configuration > Audit Policies > Object Access
В окне справа находим Audit Detailed File Shre Properties 
Устанавливаем флажки Define, Success, Failure

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_10.png)

Повторить аналогичное действие для Audit File Share и Audit File System.

**ВАЖНО** При использовании Advanced Audit Policy Configuration, они получают приоритет и обычные настройки аудита перестают действовать. 

Итак возможность аудита включена, переходим к настройке папок.
Находим нашу целевую папку для аудита и заходим в ее свойства.

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_03.png)

Заходим на вкладку Security и нажимаем кнопку Advanced

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_04.png)

В появившемся окне заходим во вкладку Auditing

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_05.png)

Нажимаем Add и приступаем к настройке аудита этой папки.
principal(субъект) - чьи действия будут записываться в журнал аудита
Выбираем everyone и нажимаем OK.

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_06.png)

Теперь нужно настроить тип событий (Успех, Отказ или Все), область применения (только эта папка, папка и подпапки или только файлы и т.д.) и, самое главное - события аудтита.
Предположим нам требуется аудировать все папки, подпапки и файлы, все типы событий. Нужно выбрать Type: "All", Applies to: "This folder, subfolders and files".
Нажимаем кнопку Advanced permissions и устанавливаем !ВСЕ! галочки событий

![](https://github.com/makves-ru/makves/blob/master/_wiki/_img/audit_shares/02_07_2.png)

Убедитесь что нижний флажок «Apply these auditing entries to objects and/or containers within this container only» **не установлен**.

Нажмите «ОК», на этом настройка одной файловой шары завершена.


