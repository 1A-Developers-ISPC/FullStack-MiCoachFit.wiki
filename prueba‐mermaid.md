flowchart LR
    %% Dirección: Left to Right
    %% Actores
    Cliente([👤 Cliente])
    Admin([👨‍💼 Admin])

    %% Paquete: Gestión de Usuarios
    subgraph GestionUsuarios ["Gestión de Usuarios"]
        UC1([Registrarse])
        UC2([Iniciar Sesión])
        UC3([Cerrar Sesión])
        UC4([Gestionar Perfil])
    end

    %% Paquete: Gestión de Reservas (Cliente)
    subgraph GestionReservas ["Gestión de Reservas (Cliente)"]
        UC5([Ver Clases Disponibles])
        UC6([Reservar Turno])
        UC7([Cancelar Reserva])
        UC8([Ver Mis Reservas])
    end

    %% Paquete: Gestión de Clases (Admin)
    subgraph GestionClases ["Gestión de Clases (Admin)"]
        UC9([Crear Clase])
        UC10([Modificar Clase])
        UC11([Eliminar Clase])
        UC12([Ver Horario de Clases])
        UC13([Gestionar Asistentes])
    end

    %% Conexiones de Actores
    Cliente --> UC1
    Cliente --> UC2
    Cliente --> UC3
    Cliente --> UC4
    Cliente --> UC5
    Cliente --> UC6
    Cliente --> UC7
    Cliente --> UC8

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13

    %% Relaciones tipo include (solo a modo visual)
    UC4 -.-> UC2
    UC6 -.-> UC2
    UC7 -.-> UC2
    UC8 -.-> UC2
    UC9 -.-> UC2
    UC10 -.-> UC2
    UC11 -.-> UC2
    UC12 -.-> UC2
    UC13 -.-> UC2
