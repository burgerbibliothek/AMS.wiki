# Requirements
AMS needs the following to run:
- PHP >= 8.3
- Meets the [Laravel Server Requirements](https://laravel.com/docs/12.x/deployment)
- A relational [database](https://laravel.com/docs/12.x/database) supported by Laravel
- [composer](https://getcomposer.org/) is installed

# Installation
1. Clone the repository:
```bash
git clone https://github.com/burgerbibliothek/AMS /path/to/desired/directory
```
2. Install the dependencies with composer
```bash
composer install
```
3. Make a copy of the .env.example named .env file in the root directory 
```bash
cp .env.example .env
```
4. Generate the app key via the command 
```bash
php artisan key:generate
```
5. Enter the details of your database connection in the .env file. Further possible database configuration options can be found in the official Laravel [documentation](https://laravel.com/docs/11.x/installation#databases-and-migrations).
6. Initialize the database using the following command:
```bash
php artisan migrate
```
7. Create a user via the following command 
```bash
php artisan make:filament-user
```
8. Login to the system with your created user under https://[your hostname]/ams

> See also https://laravel.com/framework/docs/deployment for further deployment instructions.