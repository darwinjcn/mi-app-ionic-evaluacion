# miAppEvaluacion

Aplicación móvil desarrollada con **Ionic Framework** y **Angular** que implementa un menú lateral (Side Menu) con tres opciones de navegación: Inicio, Información Personal y Contacto.

[![Ionic](https://img.shields.io/badge/Ionic-8.x-3880FF?style=for-the-badge&logo=ionic&logoColor=white)](https://ionicframework.com)
[![Angular](https://img.shields.io/badge/Angular-20.x-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.io)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Capacitor](https://img.shields.io/badge/Capacitor-8.x-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)](https://capacitorjs.com)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)

---

## 📋 Descripción del Proyecto

Esta aplicación fue desarrollada como parte de una evaluación académica para demostrar el uso de componentes de Ionic Framework en conjunto con Angular. El objetivo principal es crear una interfaz de usuario limpia y profesional con navegación mediante un menú lateral deslizable.

### Funcionalidades principales:
- **Menú lateral deslizable** con iconos y navegación entre páginas
- **Página de Inicio** con mensaje de bienvenida
- **Página de Información Personal** con datos del estudiante presentados en tarjetas
- **Página de Contacto** con información de contacto y formulario para enviar mensajes
- **Diseño responsive** adaptable a dispositivos móviles

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **Ionic Framework** | `8.x` | Framework para desarrollo de aplicaciones móviles híbridas |
| **Angular** | `20.x` | Framework de desarrollo frontend de Google (Core, Router, Forms, etc.) |
| **TypeScript** | `5.9.x` | Lenguaje de programación tipado basado en JavaScript |
| **Capacitor** | `8.x` | Capa de acceso nativo para convertir la app web en móvil |
| **Ionicons** | `7.x` | Librería de iconos oficial de Ionic |
| **Node.js** | `18+` | Entorno de ejecución de JavaScript (Requisito previo) |

---

## 📁 Estructura del Proyecto

```
miAppEvaluacion/
├── src/
│   ├── app/
│   │   ├── pages/
│   │   │   ├── inicio/              # Página de bienvenida
│   │   │   ├── informacion-personal/ # Datos del estudiante
│   │   │   └── contacto/            # Información de contacto y formulario
│   │   ├── app.component.ts         # Componente principal con menú lateral
│   │   ├── app.component.html       # Template del menú lateral
│   │   ├── app.routes.ts            # Configuración de rutas
│   │   └── main.ts                  # Punto de entrada de la aplicación
│   ├── index.html                   # Archivo HTML principal
│   └── ...
├── angular.json                     # Configuración de Angular CLI
├── package.json                     # Dependencias del proyecto
├── tsconfig.json                    # Configuración de TypeScript
├── public/
│   └── screenshots/                 # Capturas de pantalla
└── README.md                        # Este archivo
```

---

## 📸 Capturas de Pantalla

### Página de Inicio
![Página de Inicio](./public/screenshots/pagina-inicio.png)

### Menú Lateral
![Menú Lateral](./public/screenshots/barra-lateral.png)

### Página de Información Personal
![Información Personal](./public/screenshots/info-personal.png)

### Página de Contacto
![Página de Contacto](./public/screenshots/pagina-contacto.png)

---

## 🚀 Instalación y Ejecución Local

### Requisitos previos:
- Node.js (versión 18 o superior)
- npm (incluido con Node.js)
- Ionic CLI (`npm install -g @ionic/cli`)

### Pasos para ejecutar:

```bash
# 1. Clonar el repositorio
git clone https://github.com/darwinjcn/mi-app-ionic-evaluacion.git

# 2. Navegar al directorio del proyecto
cd mi-app-ionic-evaluacion

# 3. Instalar dependencias
npm install

# 4. Iniciar el servidor de desarrollo
ionic serve
```

---

## 👤 Información del Desarrollador

| Campo                  | Información                                                     |
| ---------------------- | --------------------------------------------------------------- |
| **Nombre**             | Darwin Colmenares                                               |
| **Carrera**            | Ingeniería en Informática                                       |
| **Universidad**        | UNETI (Universidad Nacional Experimental de Telecomunicaciones) |
| **Correo electrónico** | colmenaresdarwin06@gmail.com                                    |
| **Teléfono**           | +58 426-5152896                                                 |
| **Ubicación**          | Caracas, Distrito Capital, Venezuela                            |

---

## 📝 Características del Código

- **Componentes standalone de Angular**: Cada página es un componente independiente con sus propios imports
- **Documentación exhaustiva**: Todo el código fuente incluye comentarios explicativos detallados
- **Uso de Ionicons**: Iconos vectoriales integrados para una interfaz visual profesional
- **Two-way data binding**: Formulario de contacto con sincronización bidireccional de datos
- **Navegación con Angular Router**: Método programático para la navegación entre páginas

---

## 📚 Referencias

- [Ionic Framework Documentation](https://ionicframework.com/docs) (2024)
- [Angular Documentation](https://angular.dev) (2024)
- [Ionicons](https://ionicons.com) (2024)

---

## 📄 Licencia

Este proyecto fue desarrollado con fines académicos para la asignatura de [nombre de la asignatura] en UNETI.

> **Nota:** Este proyecto es parte de una evaluación académica y no está destinado para producción comercial.
