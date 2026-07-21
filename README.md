# Veterinaria - Gestión de Pacientes

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-black?logo=react)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?logo=reacthookform&logoColor=white)

Aplicación web desarrollada con **React y TypeScript** para la gestión y seguimiento de pacientes veterinarios. Permite registrar mascotas, administrar información de propietarios y controlar el estado de cada consulta mediante una interfaz moderna y responsive.

---

# Demo

**Aplicación**

> https://stalwart-gumdrop-c11c42.netlify.app

---

# Capturas

> Próximamente

<!--
![Inicio](docs/home.png)

![Formulario](docs/form.png)

![Pacientes](docs/patients.png)
-->

---

# Características

## Gestión de pacientes

- Registrar nuevos pacientes.
- Editar información existente.
- Eliminar pacientes.
- Visualizar datos de mascotas y propietarios.
- Seguimiento de consultas veterinarias.

## Formularios

- Formularios reutilizables.
- Validación de campos.
- Manejo de errores.
- Notificaciones mediante React Toastify.

## Interfaz

- Diseño responsive.
- Componentes reutilizables.
- Estilos mediante Tailwind CSS.
- Gestión de estado global con Zustand.

---

# Tecnologías

## Frontend

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Zustand
- React Hook Form
- React Toastify
- UUID

---

# Arquitectura

```text
              Usuario
                  │
                  ▼
        React + TypeScript + Vite
                  │
                  ▼
        Zustand (Estado global)
                  │
                  ▼
        Componentes + Formularios
                  │
                  ▼
        Persistencia local
```

---

# Estructura del proyecto

```text
pacientes-zustand
│
├── src
│   ├── components
│   ├── hooks
│   ├── store
│   ├── types
│   ├── utils
│   └── main.tsx
│
├── public
├── package.json
├── vite.config.ts
└── README.md
```

---

# Instalación

## Clonar el repositorio

```bash
git clone https://github.com/SantiJosue/pacientes-zustand.git
```

Entrar al proyecto:

```bash
cd pacientes-zustand
```

Instalar dependencias:

```bash
npm install
```

Ejecutar en desarrollo:

```bash
npm run dev
```

---

# Scripts disponibles

```bash
npm run dev
```

Inicia el servidor de desarrollo.

```bash
npm run build
```

Genera la versión optimizada para producción.

```bash
npm run lint
```

Ejecuta ESLint.

```bash
npm run preview
```

Previsualiza la versión compilada.

---

# Estado del proyecto

Proyecto finalizado desarrollado como parte del aprendizaje de React moderno.

Fue realizado para practicar:

- TypeScript en aplicaciones React.
- Manejo de estado global con Zustand.
- Formularios complejos.
- Validación de datos.
- Diseño de interfaces con Tailwind CSS.

---

# Autor

**Santiago Fernández**

Desarrollador Frontend con conocimientos en desarrollo Full Stack utilizando React, TypeScript, Node.js, Express y MongoDB.

GitHub:
https://github.com/SantiJosue

---

# Licencia

Este proyecto fue desarrollado con fines educativos y de aprendizaje.
