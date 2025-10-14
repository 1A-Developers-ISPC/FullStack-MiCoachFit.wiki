# 📄 Documento IEEE 830 - MiCoachFit-v2

Para visualizar el documento visita [aquí](https://docs.google.com/document/d/19a12pkY7JVMvKMxUbwWaVdL0T6LTZSXbjDqcyQK_oWA/edit?usp=drive_link)


Fecha | Revisión | Autor | Referencia de Cambio
-- | -- | -- | --
18/08/2025 | 1 | Todos los integrantes | Se comienza la construcción del documento
24/08/2025 | 2 | Todos los integrantes | Se completan secciones pendientes
27/08/2025 | 3 | Todos los integrantes | Se completan secciones pendientes
22/09/2025 | 4 | Todos los integrantes | Se completan secciones pendientes
06/10/2025 | 5 | Todos los integrantes | Se completan secciones pendientes
13/10/2025 | 6 | Todos los integrantes | Se completan secciones pendientes

# 1. Introducción

Este documento es una Especificación de Requisitos Software (ERS) para el Sistema de información para la gestión de la App Web MiCoachFit. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998, en combinación con las prácticas propias de las metodologías ágiles para garantizar que los requisitos y la evolución del proyecto.

## 1.1 Propósito

El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo de una aplicación web que permitirá simplificar la gestión de clases grupales coordinadas por entrenadores personales. La app web busca brindar a los coaches una herramienta intuitiva que les permita organizar sus horarios, controlar la capacidad de sus clases y ofrecer a sus clientes una experiencia de reserva de turnos fluida y sencilla.

## 1.2 Alcance

Esta especificación de requisitos está dirigida al usuario del sistema, principalmente entrenadores personales que gestionan clases grupales, y tiene como propósito definir las funcionalidades esenciales de la aplicación web MiCoachFit. El sistema permitirá a los coaches organizar sus horarios, establecer la capacidad máxima de cada clase y facilitar a sus clientes la reserva de turnos de manera autónoma y sencilla.
El alcance de esta aplicación incluye:
* La creación y gestión de clases grupales por parte del entrenador.
* La configuración de cupos máximos por clase.
* Un sistema de reservas accesible para los alumnos.
* La visualización de horarios disponibles.
* La notificación de confirmaciones o cancelaciones de turnos.

Quedan fuera del alcance en esta etapa funcionalidades como pagos en línea, seguimiento de rendimiento físico o integración con dispositivos externos. Estas podrían considerarse en futuras versiones.

## 1.3 Personal involucrado

| Nombre | Rol | Categoría Profesional | Responsabilidad | Información de Contacto |
|--------|-----|-----------------------|-----------------|-------------------------|
| Carlos Balbastro | Scrum Master | Estudiante | Desarrollo | caebalbastro@gmail.com |
| Dario Bosque | Developer | Estudiante | Desarrollo | dariobosque@gmail.com |
| Eric Heredia | Developer | Estudiante | Desarrollo | ericvheredia@gmail.com |
| Maximino Moyano | Developer | Estudiante | Desarrollo | maxgelmax21@gmail.com |
| Kiara Fernandez | Developer | Estudiante | Desarrollo | kiarifer2005@gmail.com |
| Tiago Nievas | Developer | Estudiante | Desarrollo | tiagonievas30@gmail.com |

## 1.4 Definiciones, acrónimos y abreviaturas

Nombre | Descripción |
-- | -- |
Usuario | Persona que usará el sistema para gestionar procesos  |
SIS-I | Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos |
ERS | Especificación de Requisitos Software |
RF | Requerimiento Funcional |
RNF | Requerimiento No Funcional |
FTP | Protocolo de Transferencia de Archivos |
Moodle | Aula Virtual |
MCF | App Web MiCoachFit |
DER | Diagrama Entidad Relación |
ARIA | Accessible Rich Internet Applications |
NVDA | NonVisual Desktop Access |
JAWS | Job Access With Speech |

## 1.5 Referencias

- IEEE Computer Society. *IEEE Recommended Practice for Software Requirements Specifications*. IEEE Std 830-1998.

# 2. Descripción general

## 2.1 Perspectiva del producto
MiCoachFit  es una aplicación web innovadora diseñada para simplificar la gestión de clases grupales en gimnasios y entrenadores personales. El producto brinda a los coaches una herramienta intuitiva que les permite organizar sus horarios, controlar la capacidad de sus clases y ofrecer a sus clientes una experiencia de reserva de turnos rápida, fluida y sencilla.

## 2.2 Características de los Usuarios

### Entrenadores Personales

- **Tipo de usuario:** Usuario Primario
- **Actividades Principales:** Ofrecen clases grupales y buscan limitar los participantes para mejor seguimiento.

### Personas/Alumnos

- **Tipo de usuario:** Usuario Secundario
- **Actividades Principales:** Asistencia a las clases y reservan sus turnos a través de la plataforma/app.

## 2.3 Restricciones

* La aplicación será exclusivamente web y requerirá conexión a Internet.
* Compatible con navegadores modernos (Chrome, Firefox, Edge).
* Se utilizarán tecnologías como HTML, CSS, JavaScript, y posiblemente Angular.
* No se incluirán bases de datos, autenticación segura ni cálculos en tiempo real en esta versión inicial.

# 3. Requisitos específicos

## 3.1 Requerimientos Funcionales
### Gestión de Horarios de Clases
* RF-01: Creación de clases grupales con detalles como tipo de entrenamiento, duración, lugar y capacidad máxima de los alumnos.
* RF-02: Definición de días y horarios de las clases.
* RF-03: Posibilidad de editar o cancelar clases.

### Gestión de Reservas
* RF-04: Visualización clara de los alumnos que hicieron su reserva en cada clase.
* RF-05: Lista de espera automática cuando una clase alcanza su capacidad máxima. Si un RF-06: alumno cancela su reserva, toma el lugar quien se encuentre en la lista de espera. (opcional)

### Gestión de Personas/Alumnos
* RF-07: Registro de alumnos con información básica (nombre y apellido, correo, teléfono)

### Historial de reservas por alumno
* RF-08: Posibilidad de comunicarse con alumnos (mensajes integrando con otros medios como whatsapp)
* RF-09: Mensajes de notificación o alerta para dar aviso de eventualidades (clases suspendidas, promociones, otros)

## 3.2 Requisitos No Funcionales
### Diseño Responsivo
* RNF-01: La aplicación debe adaptarse automáticamente a distintos tamaños de pantalla (PC, tablet, smartphone).
* RNF-02: Se utilizarán tecnologías como CSS  y frameworks como Bootstrap para garantizar una experiencia fluida en cualquier dispositivo.

### Rendimiento
* RNF-03: El sistema debe cargar las páginas en menos de 3 segundos bajo condiciones normales de red.
* RNF-04: Las operaciones de reserva, edición de clases y autenticación deben ejecutarse en tiempo real sin demoras perceptibles.

### Seguridad
* RNF-05: Toda la comunicación entre cliente y servidor debe estar cifrada mediante HTTPS.
* RNF-06: Los datos personales y credenciales de los usuarios serán almacenados de forma segura utilizando algoritmos de hash y encriptación.
* RNF-07: Se aplicarán políticas de control de acceso para evitar que usuarios no autorizados accedan a funciones restringidas.

### Accesibilidad para Personas con Discapacidad Visual
* RNF-08: La interfaz será compatible con lectores de pantalla como NVDA y JAWS.
* RNF-09: Se utilizarán etiquetas ARIA y estructuras semánticas para facilitar la navegación.
* RNF-10: Se garantizará un contraste adecuado entre texto y fondo, y se ofrecerá la posibilidad de aumentar el tamaño de fuente.

### Diseño Modularidad
* RNF-11: La aplicación debe estar diseñada de forma modular, permitiendo que sus componentes (gestión de clases, reservas, autenticación, etc.) estén desacoplados y sean independientes.
* RNF-12: Esto facilitará el mantenimiento, la escalabilidad y la incorporación de nuevas funcionalidades sin afectar al sistema completo.
* RNF-13: Cada módulo debe tener una responsabilidad clara y comunicarse con otros mediante interfaces bien definidas.

## 3.3 Product Backlog

| ID   | Historia de Usuario | Prioridad | Estado |
|------|---------------------|-----------|--------|
| US01 | Como entrenador personal, quiero tener un calendario digital donde pueda ver todas mis clases grupales programadas, para poder organizar la semana de forma eficiente y no tener conflictos de horario y sobrepoblación. | ALTA | En Proceso |
| US02 | Como cliente de un entrenador personal, quiero poder ver horarios de clases disponibles y reservar mi lugar en una clase específica según mi preferencia. | ALTA | En Proceso |
