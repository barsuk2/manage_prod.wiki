Начало.

Cущности: 
1. Пользователи.
2. Доски: актуальное, в планах, готов к релизу, готов, 

3. Задача
* этап - разработка, тестирование, ревью, релиз
* статус задачи - планирование, работа, пауза, готово,  
* доска
4. история состояний задачи


Модели
Users
* id -pk, ФИО, e-mail -pk, password
Tasks
* id, board, task_status, stage (этап), user_id(исполнитель), create_date, desription, title, file, 
Histrory
* id_task, stage, date_change_stage, user_id




