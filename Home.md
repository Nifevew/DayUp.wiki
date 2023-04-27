# DayUP
Постоянно что-то планируете в уме? Попробуйте DayUp. Не важно, хотите ли вы повысить свою продуктивность, прекратить переживать или просто освободить свою голову и немного отдохнуть. С DayUp вы легко спланируете свой день и научитесь управлять своей жизнью.
## DayUp позволяет:
* Создавать однократные или повторяющиеся задачи.
* Не забывать о своих задачах на день, так как они всегда находятся в разделе "Мой день".
* Разделять задачи на категории.
* Добавлять описание и файлы к любым задачам.
* Назначать дату выполнения.
* Легко найти задачу при помощи функции "Поиск".
* Удалить задачу.

Приложение DayUp или его веб версия всегда с вами и в любое время поможет вам быстро и легко создавать планы.

***
# API
| **Метод** | **Параметр** | **Возвращает** | **Описание** |  
|:-----------|:-----------|:-----------|:-----------|  
| verify_password | username password | username | Верификация пользователя |
| get_user | email | (object) Объект класса Response | Получить данных <br/>пользователя| 
| get_user_bio | user_id | (object) Объект класса Response |Получение данных <br/>пользователя  |
| get_settings | user_id | (object) Объект класса Response | Получение выбранных <br/>параметров пользователем |
| get_session | user_id | (object) Объект класса Response | Получение записей о <br/>сеансах пользователя |
| get_last_session | user_id | (object) Объект класса Response | Получение последней <br/>сессии пользователя |
| get_tasks | user_id | (object) Объект класса Response | Получение информации <br/>о имеющихся задачах <br/>пользователя |
| get_categories | user_id | (object) Объект класса Response | Получение информации <br/>о существующих категориях <br/>пользователя |
| get_tags | user_id | (object) Объект класса Response | Получение имеющихся <br/>тегов |
| add_user | data <br/>email <br/>passw <br/>created_at <br/>total_session <br/>total_tasks <br/>total_categories | (object) Объект класса Response | Добваление нового <br/>пользователя |
| add_task | data <br/>user_id <br/>task_name <br/>created_at <br/>task_desc <br/>completed_at <br/>tag_id <br/>today_tag <br/>repeat_f <br/>repeat_interval <br/>category_id | (object) Объект класса Response | Добавление новой <br/>задачи |
| add_category | data <br/>user_id <br/>category <br/>created_at <br/>created_at <br/>colour <br/>colour <br/>emoji | (object) Объект класса Response | Добавление новой <br/>категории |
| set_settings | data <br/>user_id <br/>first_day_week <br/>first_day_week <br/>lang <br/>theme <br/>sort_by | (object) Объект класса Response | Сохранение настроек <br/>пользователя |
| add_session | data <br/>user_id <br/>device <br/>last_log <br/>ip_address | (object) Объект класса Response | Сохранение новой <br/>сессии пользователя |
| update_user | data <br/>user_id <br/>email <br/>passw <br/>created_at <br/>total_session <br/>total_tasks <br/>total_categories | (object) Объект класса Response | Обновление данных <br/>пользователя |
| update_task | data <br/>user_id <br/>task_id <br/>task_name <br/>created_at <br/>task_desc <br/>completed_at <br/>tag_id <br/>today_tag <br/>repeat_f <br/>repeat_interval <br/>category_id | (object) Объект класса Response | Обновление задачи |
| update_category | data <br/>user_id <br/>category_id <br/>category <br/>created_at <br/>total_tasks <br/>colour <br/>path_to_cover <br/>emoji| (object) Объект класса Response | Обновление категории |
| update_settings | data <br/>userid <br/>first_day_week <br/>lang <br/>theme <br/>sort_by | (object) Объект класса Response | Обновление параметров <br/>пользователя |
| delete_task | user_id <br/>task_id | (object) Объект класса Response | Удаление задачи |
| delete_category | user_id <br/>category_id | (object) Объект класса Response | Удаление категории |
| health | db_status <br/>response | (object) Объект класса Response | Получение статуса базы данных |
| home |  | (object) Объект класса Response | Запрос перенаправляющий на health |
##
Доступно для Android 10.0 и старше, веб-версия.


![linkedin_banner_image_2](https://user-images.githubusercontent.com/83444594/234880507-d5881664-02a8-42c4-b6e8-c3298e438f42.png)
