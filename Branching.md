<h1 align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git Icon" width="30" height="30"> GITFLOW - MiCoachFit-v2</h1>

Durante el desarrollo de nuestro proyecto, utilizaremos una **variación simplificada del flujo de trabajo Gitflow**, ya que no emplearemos la rama `Hotfix`.

Nos centraremos en **tres niveles de trabajo**, partiendo desde la rama `main`.

---

## 🔹 Primer nivel: Rama `main`

La rama `main` representa la **versión estable y de producción** del proyecto.

⚠️ **Importante:** Solo se actualiza al final de cada ciclo de _release_.

---

## 🔹 Segundo nivel: Rama `develop`

La rama `develop` es la rama base donde se integran todas las tareas en desarrollo.

* Se crea al iniciar el desarrollo.
* Debemos **asegurarnos de no estar posicionados en `main`** antes de comenzar cualquier tarea.
* Aquí es donde nos posicionamos para crear nuestras ramas personales.

---

## 🔹 Tercer nivel: Ramas personales de desarrollo

Desde `develop`, cada miembro del equipo **creará su propia rama** de trabajo personal.

Ejemplo de nomenclatura:
`dev/nombre-apellido` o simplemente `nombre-apellido`

* Aquí cada desarrollador trabajará su **_feature_ o tarea asignada**.
* Solo se realiza un **_merge_ a `develop` cuando la tarea esté finalizada y probada**. Es decir, solo cuando todos los criterios de aceptación y la _Definition of Done_ estén satisfechos, se podrá considerar la tarea "completada".

---

<h2 align="center">🌳 Resumen del Branching</h2>

<div align="center">

| Rama                   | Descripción                                                           |
| ---------------------- | --------------------------------------------------------------------- |
| `main`                 | Versión estable (producción). Solo se actualiza con _releases_.       |
| `develop`              | Rama de integración continua. Base para las ramas de desarrolladores. |
| `dev/[nombre-apellido]`| Rama de trabajo personal para el desarrollo de tareas.                |

</div>

---

## 🔧 Ramas de desarrolladores

* **Nomenclatura:** `dev/[nombre-apellido]`
    Ejemplo: `dev/señor-fulanito`
* **Origen:** Siempre desde `develop`.
* **Propósito:** Trabajo individual y diario.
* **Sincronización:** Frecuente con `develop`.

---

<h2 align="center">📌 Reglas clave</h2>

### 🔁 Sincronización frecuente

Ejecutar `git pull origin develop` al menos una vez al día para evitar conflictos.

### 📤 Push diario

Subir tus avances cada día, incluso si no terminaste la tarea.

### 🔀 Merge a `develop`

Solo cuando la funcionalidad esté completa y testeada.
Realizarlo mediante un **Pull Request (PR)**.

---

<h2 align="center">❓ ¿En qué se diferencia nuestro flujo de trabajo del Gitflow tradicional?</h2>

En lugar de crear ramas separadas por **_feature_**, cada desarrollador utilizará una **rama personal única**, desde la cual trabajará todas sus tareas.