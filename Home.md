# DayUP
Постоянно что-то планируете в уме? Попробуйте DayUp. Не важно, хотите ли вы повысить свою продуктивность, прекратить переживать или просто освободить свою голову и немного отдохнуть. С DayUp вы легко спланируете свой день и научитесь управлять своей жизнью.
## DayUp позволяет:
* Создавать однократные или повторяющиеся задачи.
* Не забывать о своих задачах на день, так как они всегда находятся в разделе "На Сегодня".
* Разделять задачи на категории.
* Добавлять описание и файлы к любым задачам.
* Назначать дату выполнения.
* Легко найти задачу при помощи функции "Поиск".
* Удалить задачу.

Приложение DayUp или его веб версия всегда с вами и в любое время поможет вам быстро и легко создавать планы.

***
# API
## Методы
| **Метод** | **Параметр** | **Возвращает** | **Описание** |  
|:-----------|:-----------|:-----------|:-----------|  
| verify_password | username password | username | Верификация пользователя |
| get_user | email | User | Получить данных <br/>пользователя| 
| get_user_bio | user_id | User |Получение данных <br/>пользователя  |
| get_settings | user_id | settings | Получение выбранных <br/>параметров пользователем |
| get_session | user_id | sessions | Получение записей о <br/>сеансах пользователя |
| get_last_session | user_id | last_log | Получение последней <br/>сессии пользователя |
| get_tasks | user_id | tasks | Получение информации <br/>о имеющихся задачах <br/>пользователя |
| get_categories | user_id | categories | Получение информации <br/>о существующих категориях <br/>пользователя |
| get_tags | user_id | tags | Получение имеющихся <br/>тегов |
| add_tags | data <br/>email <br/>passw <br/>created_at <br/>total_session <br/>total_tasks <br/>total_categories | tags | Добваление нового <br/>пользователя |
| add_task | data <br/>user_id <br/>task_name <br/>created_at <br/>task_desc <br/>completed_at <br/>tag_id <br/>today_tag <br/>repeat_f <br/>repeat_interval <br/>category_id | tasks | Добавление новой <br/>задачи |
| add_category | data <br/>user_id <br/>category <br/>created_at <br/>created_at <br/>colour <br/>colour <br/>emoji | categories | Добавление новой <br/>категории |
| set_settings | data <br/>user_id <br/>first_day_week <br/>first_day_week <br/>lang <br/>theme <br/>sort_by | settings | Сохранение настроек <br/>пользователя |
| add_session | data <br/>user_id <br/>device <br/>last_log <br/>ip_address | sessions | Сохранение новой <br/>сессии пользователя |
| update_user | data <br/>user_id <br/>email <br/>passw <br/>created_at <br/>total_session <br/>total_tasks <br/>total_categories | User | Обновление данных <br/>пользователя |
| update_task | data <br/>user_id <br/>task_id <br/>task_name <br/>created_at <br/>task_desc <br/>completed_at <br/>tag_id <br/>today_tag <br/>repeat_f <br/>repeat_interval <br/>category_id | tasks | Обновление задачи |
| update_category | data <br/>user_id <br/>category_id <br/>category <br/>created_at <br/>total_tasks <br/>colour <br/>path_to_cover <br/>emoji| categories | Обновление категории |
| update_settings | data <br/>userid <br/>first_day_week <br/>lang <br/>theme <br/>sort_by | settings | Обновление параметров <br/>пользователя |
| delete_task | user_id <br/>task_id | tasks | Удаление задачи |
| delete_category | user_id <br/>category_id | categories | Удаление категории |
| health | db_status <br/>response | status | Получение статуса базы данных |
| home |  | health | Запрос перенаправляющий на health |

## Объекты
| **Метод** | **Параметр** | **Описание** |  
|:-----------|:-----------|:-----------|
| **GET** | <!------ -----> | <!------ -----> |
| get_user | str | Уникальный id пользователя, электронная почта, <br/>хешированный пароль, дата регистрации, <br/>список сессий, список задач, список категорий |
| get_user_bio | int | Уникальный id пользователя, электронная почта, <br/>хешированный пароль, дата регистрации, <br/>список сессий, список задач, список категорий |
| get_user_settings | int | Уникальный id пользователя, 1 день недели, <br/>язык, тема, формат сортировки |
| get_user_sessions | int | Уникальный id пользователя, устройства, <br/>последний лог, IP адрес |
| get_user_last_session | int | Уникальный id пользователя, устройства, <br/>последний лог, IP адрес |
| get_user_tasks | int | Уникальный id пользователя, название задачи, <br/>дата создания, описание задачи, дата выполнения, <br/>тег, тег "На Сегодня", флаг повторения, <br/>интервал повторения, категория |
| get_user_categories | int| Уникальный id пользователя, название категории, <br/>дата создания, список задач, категория цвета, <br/>путь к цвету, эмодзи |
| get_tags  | str | Уникальный id тега, название тега |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
##
Доступно для Android 10.0 и старше, веб-версия.

![linkedin_banner_image_2](https://user-images.githubusercontent.com/83444594/234880507-d5881664-02a8-42c4-b6e8-c3298e438f42.png)
