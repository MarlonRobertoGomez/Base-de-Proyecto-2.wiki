# Sistema de Gestión para Microempresarios

## Requisitos
- PHP 8.x
- Composer
- MySQL
- Node.js
- Laravel 12

## Instalación

1. Clonar repositorio
git clone URL_DEL_REPOSITORIO

2. Entrar al proyecto
cd proyecto

3. Instalar dependencias
composer install
npm install

4. Copiar archivo de entorno
cp .env.example .env

5. Configurar base de datos
DB_DATABASE=sistema_gestion
DB_USERNAME=root
DB_PASSWORD=

6. Generar clave
php artisan key:generate

7. Ejecutar migraciones y seeders
php artisan migrate --seed

8. Iniciar servidor
php artisan serve

## Credenciales de prueba
Administrador:
correo: admin@admin.com
contraseña: password
