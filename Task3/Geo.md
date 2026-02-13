@startuml C4_GeoRouting_4Regions
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

Person(user, "User", "Mobile / Web Client")

System_Boundary(global, "Схема реализации геомаршрутизации") {
    Container(geodns, "GeoDNS", "Anycast DNS", "Geo Routing")
    Container(glb, "Global Load Balancer", "L7 LB", "Health Routing")
}

' Азия
System_Boundary(china, "Китай, Пекин") {
    Container(lb_cn, "Regional LB", "L4 LB")
    Container(api_cn, "API Cluster", "Kubernetes")
}

System_Boundary(india, "Индия, Бангалор") {
    Container(lb_in, "Regional LB", "L4 LB")
    Container(api_in, "API Cluster", "Kubernetes")
}

' Южная Америка
System_Boundary(brazil, "Бразилия, Сан-Паулу") {
    Container(lb_br, "Regional LB", "L4 LB")
    Container(api_br, "API Cluster", "Kubernetes")
}

System_Boundary(argentina, "Аргентина, Буэнос-Айрес") {
    Container(lb_ar, "Regional LB", "L4 LB")
    Container(api_ar, "API Cluster", "Kubernetes")
}

' Routing
Rel(user, geodns, "DNS Query")
Rel(geodns, glb, "Resolve Nearest Region")
Rel(glb, lb_cn, "Asia Primary")
Rel(glb, lb_br, "SA Primary")
Rel(glb, lb_in, "Asia Failover")
Rel(glb, lb_ar, "SA Failover")

' Traffic Forwarding
Rel(lb_cn, api_cn, "Forward")
Rel(lb_in, api_in, "Forward")
Rel(lb_br, api_br, "Forward")
Rel(lb_ar, api_ar, "Forward")

' Failover
Rel(glb, lb_in, "Redirect if CN Down")
Rel(glb, lb_ar, "Redirect if BR Down")

@enduml
