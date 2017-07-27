Welcome to the ru.returnonintelligence.testtask wiki!
Это проект для собеседование в ROI на позицию стажера.
Как развернуть в war http://spring-projects.ru/guides/convert-jar-to-war-maven/

We need to have User Management system developed for our super secret project called X-Users.

# ТЗ

Administrator shall be able to log in, see list of users with some details.

Administrator shall also be able to perform user search either entering part of their name or by entering full birth date or full email.

Administrator shall be able to create new users, manage existing and be able to deactivate users. Password shall neither be stored in readable format. Once password is set administrator is not available to read it, only change it to another one.

[optional] Administrator shall also be able to see and manage user groups, even add new administrators. See which users assigned to a group, change group assignments. 

Make sure there will never be a situation when system will have no administrators at all.

Domain:
- User {id, firsname, lastname, username, password, email, birthday, isActive, createdTimestamp, lastUpdatedTimestamp, address}
- Address is {zip, country, city, district, street}
- 	[optional] Group – e.g. managers, developers, testers

Technical requirements:
- Java 8
- If needed you can use any frameworks for web/js whichever preferable to speed up development
- 	Any ORM can be used
- 	All communication with backend shall be done using REST interface
- 	REST interface for CRUD operations shall be available for admins only
- 	It shall be secured somehow
- 	Only “activate” operation allowed on deactivated user account. Any other operations shall return proper error
- 	There shall be another REST interface for searching for users, available for users of the system
- 	User-entered data shall be validated. No empty names, no incorrect dates or emails.


Delivery package:
- 	Archive with source code or source code URL on github or any other free service online.
- 	Compiled WAR package and deployment instructions
- 	[optional] UML diagrams which describe system static and/or dynamic features



# ТЗ(рус, частично)
Мы должны разработать систему управления пользователями для нашего сверхсекретного проекта под названием X-Users.
Администратор 
 - создавать новых пользователей, управлять существующими и дезактивировать пользователей.
 - [Необязательно] видеть и управлять группами пользователей, добавлять новых администраторов. Посмотрите, какие пользователи назначены группе, измените назначение групп.
Убедитесь, что никогда не будет ситуации, когда система вообще не будет иметь администраторов.

Технические требования:

- Java 8
-  При необходимости вы можете использовать любые фреймворки для web / js, которые предпочтительнее для ускорения разработки
-  Любой ORM может использоваться
-  Вся связь с бэкэнд должна выполняться с использованием интерфейса REST
-  Интерфейс REST для операций CRUD должен быть доступен только для администраторов
   +  Он должен быть каким-то образом обеспечен
   +  Разрешена деактивированная учетная запись только активированная операция. Любые другие операции возвращают надлежащую ошибку
-  Должен быть еще один интерфейс REST для поиска пользователей, доступных для пользователей системы
-  Данные, введенные пользователем, должны быть проверены. Нет пустых имен, неправильных дат или писем.


Комплект поставки:
-  Архив с исходным кодом или URL-адресом исходного кода на github или любой другой бесплатной услуге в Интернете.
-  Скомпилированный пакет WAR и инструкции по развертыванию
-  [необязательные] UML-диаграммы, описывающие статические и / или динамические функции системы
