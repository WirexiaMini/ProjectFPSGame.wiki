Диаграммы вариантов использования описывают взаимоотношения и зависимости между группами вариантов использования и действующих лиц, участвующими в процессе.

В качестве процесса для детализации в формате описания прецедента выбрана деятельность тестировщика.

![](https://sun9-18.userapi.com/impg/SsbHFJxkR7FCYJ457pdfR9apzdryQHDfeGuZKQ/xwbuus1mVdw.jpg?size=681x452&quality=96&sign=5245dc5f73ba3ee2a408808a254ac1a4&type=album) <p>

# Описание выбранного процесса в формате прецедента (Use Case)

![UseCase](https://user-images.githubusercontent.com/79278441/208299178-9814976c-f6c0-4e7b-b118-cba123d6b78f.PNG)

Идентификатор прецедента: А0

Название прецедента: Разработка тестов

Контекст: Разработка тестов к игре

Участники (actors) и цели (goals):
| Участник | Категория | Цель |
|---|---|---|
| Тестировщик | Основной | Обнаружить несоответствия между перечнем проверяемых функций и данными |
| Программист | Основной | Разработать тесты |

Предусловия (pre-conditions):
* Разработан прототип игры
Постусловия (post-conditions):
* Обнаружены несоответствия
* Определены рекомендации по исправлению ошибок

Основной поток выполнения (main flow):
| Участник | Действие | Ожидаемый результат |
|---|---|---|
| Тестировщик | Проверка функций тестовыми данными | Несоответствия между перечнем проверяемых функций и данными |
| Тестировщик | Проверка функций тестовыми данными | Несоответствий не обнаружено |

Временные параметры:
* Триггер (событие, стартующее прецедент): Прототип игры
* Номинальная частота повторения прецедента: 3 за неделю

_Код:_

`@startuml`

`skinparam monochrome true`

`hide circle`

`hide methods`

`left to right direction`

`actor P1 as "Тестировщик"`

`actor P2 as "Программист"`

`actor M1 as "ПО"`

`usecase F1 as "Определение рекомендаций по исправлению ошибок"`

`usecase F2 as "Определение стратегии тестирования входными данными"`

`usecase F3 as "Обнаружение несоответствий"`

`usecase F4 as "Разработка тестов"`

`P1 -- (F1)`

`P1 -- (F2)`

`P1 -- (F3)`

`P2 -- (F4)`

`(F2) -- M1 `

`(F3) -- M1 `

`(F4) -- M1 `

`@enduml`

***
# Описание структуры объекта в формате ERD (Class)
![](http://www.plantuml.com/plantuml/png/RLB1RjD04BtlLwnoZrGgKGc90uGJ9qw8ix6NnegzMwrjE01IcWfK5DH8m9cqvGVSKbScWFiBit_4ownj9I87MpipxxtPjpFP9DP7WGrI6IP1bictOXI4aqDh2XqzCOcnyiKupfLuRArvunEZ10WnCZPITZFpNdY9fre6cHpG5_U16hfn2_U9QlerQClFYhohptSZqg1L-45tRaebNTDlOCwsKR5-vL5BO1etuw-cEudVJpTrymxuMgjitBQalrIvK_mx8QuNkUthxiJD85W1iuKAJNhaGHVKSAzhgW0zNfz0QcydrrTcKoUqShEEdH-cdloThg1RkYdgjxwBcrCb-MB7_ojJxHQTY3PUunoy5Q1_c7y3jOzeNQCrDN0FcVxP656xCmdTKu2kG5jrUfCaLheTnYLxHXciaZaBoG8b6bHu_yzeKafQqhAZso9HdlmLjYxeKjAvl7_mO7zlkBztxw23FSzQr3Tge7SByOQzjSPh713oYwoyau6WfHyfVDRouRlX45kr8ubTsf75_WWi8P-n9G8n1tuJDaCCNa23e_M0-m3pwi_Q22OoYLrlnluH1Mlv30oBSHmfcQhqfRAP3yBOXabVoCScoiGZfQCYJSG_)

_Код:_

`skinparam class {`

`BackgroundColor White`

`ArrowColor Black`

`BorderColor Black`

`}`

`class In as "Входящий"`

`class Out as "Выходящий"`

`class man as "Управляющий"`

`class inf as "Прототип игры"`

`class vnesh as "Внешний"`

`class vnutr as "Внутренний"`

`class comp as "Соответствующий продукт"`

`class tgm as "Обнаруженные несоответствия"`

`class no as "Рекомендации по исправлению ошибок"`

`class klient as "Требования владельца ПП"`

`class rule as "ГОСТ Р 56920-2016"`

`class Use as "Должностные инструкции"`

`Потоки <|-- In`

`Потоки <|-- Out`

`Потоки <|-- man`

`In <|-- inf`

`man <|-- vnesh`

`man <|-- vnutr`

`Out<|-- comp`

`Out<|-- tgm`

`Out<|-- no`

`vnesh <|-- rule`

`vnesh <|-- klient`

`vnutr <|-- Use`

`hide members`

`hide circle`

`hide methods`

`@enduml`

# Разработка UML Sequence

![](http://www.plantuml.com/plantuml/png/TPBFIiD04CRlUOgXTr_0W_HLrdR1e4dAPbElJJrKGH1FtbBq2T9gx1z9V8MPD_BRmK0jzZ21tPtlztqpP9XxutoHt4JvTPnEZ3C99LcQZQvSbbZohh2H6VdC4Rzn8wNCUIipxdWj3xpbFPcSYjow258VZ-A9IJqDkE8LkcfUSITpMMWdVt33EqMiSR4R1EsjlJoIFaEs2GQeXdZ9bJR2One59pgx22ew9txLjaPcg7jk0OMWvdq8YOSMp-_S7HdBKnWedXflrHq5fF83ymM0xp2Xb0H2JLBsBl1eUfUJICqPFWSvbwmP8Qfb0QGUDdB7N_88GXsgpw4ZGbFXillTucVl-w-IDAzcr5ZjwS77zczEd0zNCRJf6B_23m00)

_Код:_

`@startuml`

`skinparam monochrome true`

`actor Тестировщик as user`

`participant "Обработчик действий" as web`

`participant "Базовое ПО" as serv`

`user -> web : Совершение активного действия`

`activate web`

`web -> serv : Запрос на совершение действия`

`activate serv`

`serv -> web : Передача результата`

`web -> user : Отображение результата проведенного действия`

`deactivate serv`

`deactivate web`

`@enduml`

