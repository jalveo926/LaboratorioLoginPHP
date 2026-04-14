# 📘 Laboratorio - Implementación de Login en Laravel

##  Información General

**Nombre:** Jesús Alveo
**Curso:** Desarrollo de Software VII
**Instructor:** Ing. Irina Fong
**Fecha:** 4 de Abril de 2026

---

#  Introducción

Este laboratorio tiene como objetivo implementar un sistema de autenticación (login) utilizando Laravel, aplicando la arquitectura **Modelo-Vista-Controlador (MVC)**.

Laravel organiza el proyecto de la siguiente forma:

* **Modelos (Models):** Representan la lógica de la base de datos.
* **Vistas (Views):** Interfaz gráfica (Blade templates).
* **Controladores (Controllers):** Manejan la lógica entre vistas y modelos.
* **Rutas (Routes):** Definen cómo se accede a cada funcionalidad.

---

# 🎯 Objetivo del laboratorio

* Implementar autenticación en Laravel.
* Comprender el uso de migraciones.
* Configurar correctamente el entorno de desarrollo.
* Aplicar el patrón MVC.

---

# ⚙️ Requisitos Previos

* PHP 8.0 o superior
* Composer
* Laravel
* XAMPP (Apache + MySQL)
* MySQL/MariaDB
* Node.js y npm
* Visual Studio Code
* Sistema operativo Windows

---

# 🛠️ Instalación y Configuración

## 1. Crear el proyecto

```bash
composer create-project laravel/laravel LaboratorioLaravel1
```

---

## 2. Configurar entorno (.env)

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laboratoriolaravel1
DB_USERNAME=root
DB_PASSWORD=
```

---

## 3. Crear base de datos

* Acceder a phpMyAdmin
* Crear base de datos: `laboratoriolaravel1`

---

## 4. Ejecutar migraciones

```bash
php artisan migrate
```

---

# 🔐 Instalación de Laravel Breeze

```bash
composer require laravel/breeze --dev
php artisan breeze:install
npm install
npm run dev
php artisan migrate
```

---

# 🧩 Base de Datos

Laravel utiliza migraciones para crear tablas automáticamente.

Tablas generadas:

* users
* migrations
* sessions

Comando utilizado:

```bash
php artisan migrate
```

---

# 🖥️ Ejecución del proyecto

```bash
php artisan serve
```

Abrir en navegador:

```
http://127.0.0.1:8000
```

---

# ⚠️ Dificultades y Soluciones

## ❌ Error: conexión a MySQL

**Problema:**
No se podía conectar a la base de datos.

**Solución:**

* Activar MySQL en XAMPP
* Revisar configuración en `.env`

---

## ❌ Error: tabla `sessions` no existe

**Problema:**
Laravel intentaba acceder a la tabla sessions.

**Solución:**

```bash
php artisan session:table
php artisan migrate
```

---

## ❌ Error: tabla `migrations` dañada

**Problema:**
La base de datos estaba corrupta.

**Solución:**

* Eliminar la base de datos en phpMyAdmin
* Crear nuevamente
* Ejecutar migraciones

---

## ❌ Error: "directory not empty"

**Problema:**
No se podía eliminar la base de datos.

**Solución:**

* Detener MySQL
* Borrar carpeta manualmente en `xampp/mysql/data`

---

## ❌ Error: dependencias de Vite (alpinejs, autoprefixer)

**Problema:**
Faltaban dependencias frontend.

**Solución:**

```bash
npm install
npm run dev
```

---

## ❌ Error: extensión ZIP en PHP

**Problema:**
Composer no podía descargar paquetes.

**Solución:**

* Activar `extension=zip` en php.ini

---

# 📚 Referencias

1. https://laravel.com/docs
2. https://getcomposer.org/
3. https://www.php.net/


---

# 🧾 Footer

Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:

**Nombre:** Jesús Alveo
**Correo:** jesusalveo445@gmail.com
**Curso:** Desarrollo de Software VII
**Instructor:** Ing. Irina Fong

---
