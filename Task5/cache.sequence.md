```plantuml
@startuml
!include https://raw.githubusercontent.com/bschwarz/puml-themes/master/themes/cerulean/puml-theme-cerulean.puml
skinparam backgroundColor white

autonumber

==Сохранение данных о стасусах заказов==


actor User as user

box "MES"
participant UI as ui
participant API as api
participant DeviceManager as dm
database DB as db
database Cache as cache
end box


user -> ui: Получение дашборда
ui -> api: Отправка запроса\nна backend
api -> cache
alt Данные есть в кеше
	cache -> api: отдает данные\nпо дашборду
else Данных нет в кеше
	api -> db: отправить запрос\nна получение данных
	api -> cache: сохранение полученных\nданных в кэш
end
api -> ui: Отдает данные для\nпостройки дашборда
ui -> user: Выводит дашборд с данными

==Сохранение данных о заказах==

autonumber 1

loop Сохранение данных в кэш,\nв фоне раз в N минут
api -> db: Получение данных\nо заказах
end

==Обновление данных о заказах==

autonumber 1

user -> ui: Обновление данных\nо конкретном заказе
ui -> api: Отправка запроса\nна backend
api -> db: Сохранение данных
api -> cache: Сохранение данных

==Чтение данных о заказе==

autonumber 1

user -> ui: Получение данных\nо заказе
ui -> api: Отправка запроса\nна backend
api -> cache: Получает данные\nпо заказу
api -> ui: Возращает данные\nо заказе
ui -> user: Отображает данные\nо заказе
@enduml
```