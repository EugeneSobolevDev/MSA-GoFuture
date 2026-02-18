@startuml DR_C2_GoFuture
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

Person(passenger, "Пассажир", "Заказывает поездки")
Person(driver, "Водитель", "Принимает заказы и получает выплаты")
Person(manager, "Корпоративный менеджер", "Управляет счетами")

System_Boundary(gofuture, "GoFuture Platform") {

    ' -----------------------
    ' РЕГИОНАЛЬНЫЕ ЦЕНТРЫ
    ' -----------------------
    System_Boundary(region_beijing, "Регион ЮВА — Пекин") {
        Container(app_booking_bj, "Booking Service", "Django", "Мастер")
        ContainerDb(db_booking_bj, "PostgreSQL Master", "PostgreSQL", "Хранение заказов")
        ContainerQueue(kafka_bookings_bj, "Kafka Master", "Kafka", "Топики событий")
    }

    System_Boundary(region_bangalore, "Регион ЮВА — Бангалор") {
        Container(app_booking_blr, "Booking Service Replica", "Django", "Резерв")
        ContainerDb(db_booking_blr, "PostgreSQL Replica", "PostgreSQL", "Реплика заказов")
        ContainerQueue(kafka_bookings_blr, "Kafka Replica", "Kafka", "Топики событий")
    }

    System_Boundary(region_saopaulo, "Регион Южная Америка — Сан-Паулу") {
        Container(app_booking_sp, "Booking Service", "Django", "Мастер")
        ContainerDb(db_booking_sp, "PostgreSQL Master", "PostgreSQL", "Хранение заказов")
        ContainerQueue(kafka_bookings_sp, "Kafka Master", "Kafka", "Топики событий")
    }

    System_Boundary(region_buenosaires, "Регион Южная Америка — Буэнос-Айрес") {
        Container(app_booking_ba, "Booking Service Replica", "Django", "Резерв")
        ContainerDb(db_booking_ba, "PostgreSQL Replica", "PostgreSQL", "Реплика заказов")
        ContainerQueue(kafka_bookings_ba, "Kafka Replica", "Kafka", "Топики событий")
    }

    ' -----------------------
    ' GEO-ROUTING / FAILOVER
    ' -----------------------
    Container(global_load_balancer, "Global Load Balancer / GeoDNS", "Направляет пользователей к ближайшему региону")
}

' -----------------------
' СВЯЗИ / FAILOVER
' -----------------------
Rel(passenger, global_load_balancer, "HTTP/REST API / gRPC")
Rel(driver, global_load_balancer, "HTTP/REST API / gRPC")
Rel(global_load_balancer, app_booking_bj, "Primary traffic (99.99% uptime)")
Rel(global_load_balancer, app_booking_blr, "Failover / Reserve traffic")
Rel(global_load_balancer, app_booking_sp, "Primary traffic")
Rel(global_load_balancer, app_booking_ba, "Failover / Reserve traffic")

' -----------------------
' REPLICATION
' -----------------------
Rel(db_booking_bj, db_booking_blr, "PostgreSQL replication")
Rel(db_booking_sp, db_booking_ba, "PostgreSQL replication")

Rel(kafka_bookings_bj, kafka_bookings_blr, "Kafka mirroring / MirrorMaker2")
Rel(kafka_bookings_sp, kafka_bookings_ba, "Kafka mirroring / MirrorMaker2")

@enduml

**Таблица сценариев отказа**

| Сценарий отказа                            | Зона/Регион                  | Последствия                               | Механизм переключения (Failover)                                                                          | Комментарий                                                 |
|:-------------------------------------------|:-----------------------------|:------------------------------------------|:----------------------------------------------------------------------------------------------------------|:------------------------------------------------------------|
| Отказ дата-центра Пекин                    | Пекин (ЮВА)                  | Доступ к заказам невозможен               | Трафик перенаправляется на Бангалор через Global Load Balancer; Kafka MirrorMaker2 реплика                | Резервная PostgreSQL и Kafka реплика уже синхронизированы   |
| Отказ дата-центра Бангалор                 | Бангалор (ЮВА)               | Минимальное влияние                       | Пассивная реплика может принять часть трафика при необходимости                                           | Используется для DR, нагрузка низкая                        |
| Отказ дата-центра Сан-Паулу                | Сан-Паулу (Южная Америка)    | Доступ к заказам невозможен               | Трафик перенаправляется на Буэнос-Айрес; Kafka MirrorMaker2 реплика                                       | DR регион готов к горячему переключению                     |
| Отказ дата-центра Буэнос-Айрес             | Буэнос-Айрес (Южная Америка) | Минимальное влияние                       | Пассивная реплика может принять трафик                                                                    | Используется для DR                                         |
