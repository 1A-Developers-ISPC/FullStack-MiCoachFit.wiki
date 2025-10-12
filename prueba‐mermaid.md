---
title: Diagrama de Casos de Uso - MiCoachFit-v2
---
left to right direction
actor "Cliente" as cliente
actor "Admin" as admin

rectangle "Sistema MiCoachFit-v2" {
    package "Gestión de Usuarios" {
        usecase "Registrarse" as UC1
        usecase "Iniciar Sesión" as UC2
        usecase "Cerrar Sesión" as UC3
        usecase "Gestionar Perfil" as UC4
    }

    package "Gestión de Reservas (Cliente)" {
        usecase "Ver Clases Disponibles" as UC5
        usecase "Reservar Turno" as UC6
        usecase "Cancelar Reserva" as UC7
        usecase "Ver Mis Reservas" as UC8
    }

    package "Gestión de Clases (Admin)" {
        usecase "Crear Clase" as UC9
        usecase "Modificar Clase" as UC10
        usecase "Eliminar Clase" as UC11
        usecase "Ver Horario de Clases" as UC12
        usecase "Gestionar Asistentes" as UC13
    }
}

' Conexiones de Actores
cliente -- UC1
cliente -- UC2
cliente -- UC3
cliente -- UC4
cliente -- UC5
cliente -- UC6
cliente -- UC7
cliente -- UC8

admin -- UC1
admin -- UC2
admin -- UC3
admin -- UC4
admin -- UC9
admin -- UC10
admin -- UC11
admin -- UC12
admin -- UC13

' Relaciones <<include>> (una acción requiere otra)
UC4 -- (UC2) : <<include>>
UC6 -- (UC2) : <<include>>
UC7 -- (UC2) : <<include>>
UC8 -- (UC2) : <<include>>
UC9 -- (UC2) : <<include>>
UC10 -- (UC2) : <<include>>
UC11 -- (UC2) : <<include>>
UC12 -- (UC2) : <<include>>
UC13 -- (UC2) : <<include>>