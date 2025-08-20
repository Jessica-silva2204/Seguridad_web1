# Seguridad_web1
# 🚀 Taller de Seguridad Web con Git, GitHub y Bases de Datos  

Este repositorio forma parte del curso de **Seguridad Web**, donde se combinan conceptos de **gestión de bases de datos**, **prevención de vulnerabilidades (Inyección SQL)** y **control de versiones con Git & GitHub**.  

---

## 📌 Objetivos del Taller
- Implementar la base de datos `seguridad_web` en **phpMyAdmin/MySQL**.  
- Iniciar un **repositorio en Git** e integrar los archivos del proyecto (`index.html`).  
- Crear un **repositorio remoto en GitHub** y enlazarlo con el repositorio local.  
- Subir el proyecto al repositorio en línea para su gestión y control de versiones.  

---

## 🛡️ Contexto del Taller Anterior: Inyección SQL
En el taller previo se abordó la vulnerabilidad de **Inyección SQL**, donde se trabajó sobre consultas inseguras y suplantación de usuarios mediante entradas maliciosas.  

Este taller retoma esa base, implementando una **estructura segura de base de datos** y un flujo controlado con **repositorios Git**, para evitar malas prácticas en el desarrollo y gestión de proyectos.  

> 🔒 Se enfatiza en **validaciones de entrada** y en la importancia de **almacenar contraseñas de forma segura** (hashing).

---

## 🗄️ Base de Datos: `seguridad_web`
La base de datos se compone de tablas para productos y usuarios:  

### 📂 Tablas principales
#### 🔹 Tabla `productos`
| id | nombre            | precio  | stock |
|----|------------------|---------|-------|
| 1  | Laptop HP        | 899.99  | 50    |
| 2  | Teclado Mecánico | 59.99   | 200   |

#### 🔹 Tabla `usuarios`
| id | username  | password | email          |
|----|-----------|----------|----------------|
| 1  | admin     | ******   | admin@mail.com |
| 2  | usuario1  | ******   | user@mail.com  |

---

## ⚙️ Tecnologías utilizadas
- **PHP 8.2.12**
- **MariaDB 10.4.32 / MySQL**
- **phpMyAdmin 5.2.1**
- **Git & GitHub**  

---

## 🛠️ Pasos realizados
1. Creación de la base de datos `seguridad_web` en **phpMyAdmin**.  
2. Ejecución del script SQL para generar tablas y datos iniciales.  
3. Inicialización de repositorio local con **Git**.  
4. Adición del archivo `index.html` al repositorio.  
5. Creación de repositorio remoto en **GitHub** y vinculación con el local.  
6. Subida del proyecto completo al repositorio en línea.  

---

## ✅ Entregables
- 📄 **Archivo SQL** con la base de datos `seguridad_web`.  
- 🌐 **Archivo `index.html`** como estructura inicial del proyecto.  
- 🐙 **Repositorio en GitHub** con control de versiones.  

---

## 📎 Evidencia
👉 Accede al repositorio en línea aquí:  
[🔗 Repositorio en GitHub](https://github.com/tu-usuario/tu-repositorio)  

---

## ✨ Autor
👩‍💻 **Tu Nombre Aquí**  
Estudiante de Ingeniería de Software  
