<img width="130" height="auto" alt="logo" align="left" src="https://github.com/user-attachments/assets/91b79a52-9ed4-47c0-872a-79be89afeeff" />

# StreamFlix – Videoclub Online (TFG DAW)

Aplicación web full stack para la gestión de un videoclub online desarrollada como Proyecto Final de Grado en **Desarrollo de Aplicaciones Web (DAW)** (Curso 2025-2026) en el IES Alonso de Avellaneda.

**Equipo de desarrollo:** [Sara Ruiz Núñez (yo)]([https://github.com](https://github.com/sararunu)) · [Julián Francisco García Sogo]([https://github.com](https://github.com/sogo4-hub)) · [Víctor Yuste González]([https://github.com](https://github.com/neonratz))

---

## Funcionalidades principales
* **Catálogo y detalle:** Exploración paginada, búsqueda y filtrado de películas enriquecidas con datos de la API externa **TMDB**.
* **Alquileres y favoritos:** Gestión de alquileres activos por tiempo limitado y lista personal de favoritos.
* **Reproducción multimedia:** Streaming de vídeo almacenado en la nube mediante **MongoDB Atlas + GridFS**.
* **Seguridad y roles:** Registro con protección **Google reCAPTCHA**, inicio de sesión con **Spring Security + JWT** y separación de rutas para usuarios y administradores.
* **Chat en tiempo real:** Comunicación directa entre usuarios y administradores mediante **Node.js + Socket.IO**.
* **Panel de administración:** Importación de títulos desde TMDB, subida de vídeos y gestión del catálogo.

## Mi contribución al proyecto
* **Desarrollo Frontend (foco principal):** Implementación de vistas, componentes reutilizables e interfaces de usuario en **React + Vite**, conectando la aplicación con la API REST mediante **Axios** y gestionando la navegación y protección de rutas.
* **Soporte en Backend:** Colaboración puntual en el desarrollo y ajuste de *endpoints* en **Java con Spring Boot** para dar soporte a las funcionalidades del cliente.
* **Trabajo en equipo:** Coordinación mediante ramas individuales y *Pull Requests* hacia la rama `develop` en GitHub.

## Stack Tecnológico
* **Frontend:** React + Vite, JavaScript
* **Backend Principal:** Java 21, Spring Boot (API REST), Spring Security + JWT
* **Microservicio de Chat:** Node.js, Socket.IO
* **Bases de Datos:** H2 (datos relacionales) y MongoDB Atlas con GridFS (almacenamiento de archivos de vídeo)
* **APIs Externas:** TMDB API y Google reCAPTCHA
* **Metodología:** GitHub con ramas individuales, Pull Requests hacia `develop` y tablero Kanban en GitHub Projects

---

## Guía de instalación y despliegue en local

### Requisitos previos
* **Java 21** · **Node.js y npm** · **Git**
* Acceso a **MongoDB Atlas** y claves de **TMDB / reCAPTCHA**

### Pasos para arrancar la aplicación

1. **Abrir desde la raíz y configurar `.env`:**  
   Abre el proyecto completo en la misma ventana de tu IDE desde la **carpeta raíz** (de lo contrario habría que ajustar las rutas relativas `./backend` en `application.properties`) y añade el archivo `.env` con las variables de entorno en la raíz.
   <br><img width="300" height="auto" alt="Configuración raíz y .env" src="https://github.com" />

2. **Arrancar el Backend (Spring Boot):**  
   Ejecuta la aplicación principal de Spring Boot desde la **raíz del proyecto** (no desde la subcarpeta `/backend`).
   <br><img width="500" height="auto" alt="Arranque Backend" src="https://github.com" />

3. **Arrancar el servidor de Chat en tiempo real (Node.js):**  
   Abre una terminal en `/chat-server` y ejecuta el servidor (accesible desde el enlace del *Home* en la web):
   ```bash
   cd chat-server
   npm install
   npm run dev
   ```
   <img width="780" height="102" alt="Arranque Chat Server" src="https://github.com" />

4. **Arrancar el Frontend (React + Vite):**  
   Abre otra terminal en la carpeta del cliente, instala las dependencias y levanta el entorno de desarrollo:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   <img width="600" height="auto" alt="Arranque Frontend" src="https://github.com" />

---

## Usuarios de prueba

| Rol / Nombre | Email | Contraseña |
| :--- | :--- | :--- |
| **Admin Principal** | `nuevo_admin@streamflix.es` | `admin123` |
| **Segundo Admin** | `segundo_admin@streamflix.es` | `admin123` |
| **Cliente (Estudiante)** | `estudiante_tfg@streamflix.es` | `password123` |
| **Cliente (Pruebas)** | `intento_hacker@streamflix.es` | `password123` |
