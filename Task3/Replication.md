**Схема репликации данных между регионами**

@startuml C4_Replication_4Regions
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

System_Boundary(global, "Схема репликации") {
    ' Азия
    System_Boundary(asia_cn, "Китай, Пекин – Primary") {
        Container(api_cn, "API Cluster", "Kubernetes")
        ContainerDb(db_cn, "PostgreSQL Master", "Primary DB")
        ContainerQueue(kafka_cn, "Kafka Cluster", "Event Bus")
        Container(cache_cn, "Redis Primary", "Cache")
    }
    
    System_Boundary(asia_in, "Индия, Бангалор – Secondary") {
        Container(api_in, "API Cluster", "Kubernetes")
        ContainerDb(db_in, "PostgreSQL Replica", "Read Replica")
        ContainerQueue(kafka_in, "Kafka Mirror", "MirrorMaker")
        Container(cache_in, "Redis Replica", "Cache")
    }
    
    ' Южная Америка
    System_Boundary(sa_br, "Бразилия, Сан-Паулу – Primary") {
        Container(api_br, "API Cluster", "Kubernetes")
        ContainerDb(db_br, "PostgreSQL Master", "Primary DB")
        ContainerQueue(kafka_br, "Kafka Cluster", "Event Bus")
        Container(cache_br, "Redis Primary", "Cache")
    }
    
    System_Boundary(sa_ar, "Аргентина, Буэнос-Айрес – Secondary") {
        Container(api_ar, "API Cluster", "Kubernetes")
        ContainerDb(db_ar, "PostgreSQL Replica", "Read Replica")
        ContainerQueue(kafka_ar, "Kafka Mirror", "MirrorMaker")
        Container(cache_ar, "Redis Replica", "Cache")
    }
}

' DB
Rel(db_cn, db_in, "Async Replication", "PostgreSQL")
Rel(db_br, db_ar, "Async Replication", "PostgreSQL")

Rel(db_cn, db_br, "Backup", "Logical Replication")
Rel(db_br, db_cn, "Backup", "Logical Replication")

' Kafka
Rel(kafka_cn, kafka_in, "MirrorMaker 2")
Rel(kafka_br, kafka_ar, "MirrorMaker 2")

Rel(kafka_cn, kafka_br, "Sync")
Rel(kafka_br, kafka_cn, "Sync")

' Cache
Rel(cache_cn, cache_in, "Active-Passive")
Rel(cache_br, cache_ar, "Active-Passive")
Rel(cache_cn, cache_br, "Global Backup Sync")

' API
Rel(api_cn, db_cn, "Read/Write")
Rel(api_in, db_in, "Read")
Rel(api_br, db_br, "Read/Write")
Rel(api_ar, db_ar, "Read")

@enduml
