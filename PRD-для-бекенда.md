Начало.

Cущности: 
1. Пользователи.
2. Доски: актуальное, в планах, готов к релизу, готов, 

3. Задача
* этап stage - разработка, тестирование, ревью, релиз
* статус задачи task_status- проектирование, работа, пауза, готово,  
* доска ('Actual', 'Complete', 'Plans', 'Release')
4. история состояний задачи


Модели
Users
* id -pk, ФИО, e-mail -pk, password
Tasks
* id, board, task_status, stage (этап), user_id(исполнитель), create_date, desription, title, file, 
Histrory
* id_task, stage, date_change_stage, user_id




