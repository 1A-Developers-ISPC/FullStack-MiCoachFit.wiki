# 🎯 Diagrama de Casos de Uso – Sistema MiCoachFit-v2

El siguiente diagrama representa los principales **casos de uso** del sistema **MiCoachFit-v2**, separando las funcionalidades por tipo de usuario: *Cliente* y *Administrador*.

```mermaid
flowchart LR
    %% ======== Dirección general ========
    %% LR = Left to Right (izquierda a derecha)
    %% TB = Top to Bottom (arriba a abajo)
    %% Cambia "LR" por "TB" si querés verlo en vertical
    flowchart LR

    %% ======== Definición de actores ========
    Cliente(["👤 **Cliente**"])
    Admin(["👨‍💼 **Admin**"])

    %% ======== Paquete: Gestión de Usuarios ========
    subgraph G1 ["📁 Gestión de Usuarios"]
        style G1 fill:#f7f7f7,stroke:#aaa,stroke-width:1px,rounded
        UC1(("Registrarse"))
        UC2(("Iniciar Sesión"))
        UC3(("Cerrar Sesión"))
        UC4(("Gestionar Perfil"))
    end

    %% ======== Paquete: Gestión de Reservas (Cliente) ========
    subgraph G2 ["📁 Gestión de Reservas (Cliente)"]
        style G2 fill:#f7f7f7,stroke:#aaa,stroke-width:1px,rounded
        UC5(("Ver Clases Disponibles"))
        UC6(("Reservar Turno"))
        UC7(("Cancelar Reserva"))
        UC8(("Ver Mis Reservas"))
    end

    %% ======== Paquete: Gestión de Clases (Admin) ========
    subgraph G3 ["📁 Gestión de Clases (Admin)"]
        style G3 fill:#f7f7f7,stroke:#aaa,stroke-width:1px,rounded
        UC9(("Crear Clase"))
        UC10(("Modificar Clase"))
        UC11(("Eliminar Clase"))
        UC12(("Ver Horario de Clases"))
        UC13(("Gestionar Asistentes"))
    end

    %% ======== Conexiones de Actores ========
    %% Cliente
    Cliente --> UC1
    Cliente --> UC2
    Cliente --> UC3
    Cliente --> UC4
    Cliente --> UC5
    Cliente --> UC6
    Cliente --> UC7
    Cliente --> UC8

    %% Admin
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13

    %% ======== Relaciones tipo include (representadas con líneas punteadas) ========
    UC4 -.->|<<include>>| UC2
    UC6 -.->|<<include>>| UC2
    UC7 -.->|<<include>>| UC2
    UC8 -.->|<<include>>| UC2
    UC9 -.->|<<include>>| UC2
    UC10 -.->|<<include>>| UC2
    UC11 -.->|<<include>>| UC2
    UC12 -.->|<<include>>| UC2
    UC13 -.->|<<include>>| UC2
