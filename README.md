# 🏥 Agenda Clínica — Sistema de Gestión de Turnos

Aplicación web para la gestión y reserva de turnos médicos. Permite registrar pacientes, visualizar la disponibilidad en una matriz semanal, buscar turnos y generar un resumen estadístico. Desarrollada con **HTML**, **TailwindCSS** y **JavaScript vanilla**.

---

## 🚀 Características

- ✅ Registro de pacientes con cédula, nombre, edad y especialidad
- 📅 Selección de día y hora con validación de horarios ocupados
- 📊 Matriz visual de disponibilidad Lunes a Viernes
- 🔍 Buscador de turnos por nombre o cédula
- 📈 Panel de resumen: total, disponibles, prioritarios e ingresos estimados
- ⭐ Marcar turnos como prioritarios
- 💾 Persistencia de datos con `localStorage` (los datos se guardan en el navegador)
- 📱 Diseño responsivo

---

## 📂 Estructura del proyecto

agenda-clinica/
├── index.html      # Código completo de la aplicación
└── README.md      # Instrucciones del proyecto


---

## ▶️ Cómo ejecutar el proyecto

### Opción 1: Abrir directamente (más fácil)
1. Descarga o clona este repositorio en tu computadora
2. Ubica el archivo **`index.html`**
3. Haz doble clic sobre el archivo — se abrirá automáticamente en tu navegador predeterminado
4. ¡Listo! Ya puedes empezar a registrar turnos

### Opción 2: Usar un servidor local (recomendado)
Si usas **Visual Studio Code**:
1. Instala la extensión **"Live Server"** (ritwickdey.LiveServer)
2. Haz clic derecho sobre `index.html` → **"Open with Live Server"**
3. La aplicación se abrirá en tu navegador en `http://127.0.0.1:5500/index.html`

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **HTML5** | Estructura de la interfaz |
| **TailwindCSS v3** | Diseño y estilos visuales |
| **JavaScript (ES6+)** | Lógica, clases, arreglos y manipulación del DOM |
| **localStorage** | Almacenamiento persistente en el navegador |

---

## 📝 Cómo usar la aplicación

1. **Completa el formulario** con los datos del paciente
2. **Selecciona** la especialidad, día y hora disponible
3. **Indica** el valor de la consulta y si es un caso prioritario
4. Haz clic en **"Registrar turno"** ✅
5. La matriz se actualizará automáticamente
6. Usa el **buscador** para encontrar pacientes rápidamente
7. Pulsa el ícono de ❌ para eliminar un turno

> ⚠️ **Nota importante:** Los datos se guardan en el navegador. Si borras los datos del navegador, se perderán los turnos registrados.

---

## 👤 Autor

Desarrollado como proyecto académico — Estructura de Datos

---

## 📄 Licencia

Este proyecto es de uso libre para fines educativos y académicos.


