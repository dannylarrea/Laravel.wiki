## Migrations
**Database: Migrations** 
- https://laravel.com/docs/8.x/migrations
- https://laravel.com/docs/8.x/migrations#available-column-types

:arrow_right: Migrations are like version control for your database, allowing your team to define and share the application's database schema definition. If you have ever had to tell a teammate to manually add a column to their local database schema after pulling in your changes from source control, you've faced the problem that database migrations solve.


**Ejemplo de uso:**

```bash
// Crear modelo (model), controlador (-c), relación entre ambos (-r abreviatura de --resource) y migración (-m).
// Por convenio el nombre del modelo ha de ir con la primera letra en mayúscula, en inglés y en singular.
// El orden de ejecución de las migraciones es muy importante, ya que determinará la creación de la tabla en la base de datos
// y por ende comprobará que las referencias de las claves foráneas (FK) existan!!
php artisan make:model Author -mcr
php artisan make:model Book -mcr
```
La nueva migración se colocará en el directorio `./database/migrations`
```php
// Tabla autores
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateAuthorsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('authors', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('authors');
    }
}
```

```php
// Tabla libros
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateBooksTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->string('bookcover', 255)->nullable();
            $table->unsignedBigInteger('author_id');
            $table->foreign('author_id')->references('id')->on('authors');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('books');
    }
}
```
```
// Running Migrations
php artisan migrate

// Roll Back & Migrate
php artisan migrate:refresh

// Drop All Tables & Migrate
php artisan migrate:fresh
```

## Seeding
**Database: Seeding**
- https://laravel.com/docs/8.x/seeding#writing-seeders

:arrow_right: Laravel includes the ability to seed your database with data using seed classes.

**Ejemplo de uso:**
```bash
// Crear modelo (model), controlador (-c), relación entre ambos (-r abreviatura de --resource) y migración (-m).
// Por convenio el nombre del modelo ha de ir con la primera letra en mayúscula, en inglés y en singular.
php artisan make:seeder AuthorSeeder
php artisan make:seeder BookSeeder
```
Laravel incluye la capacidad de sembrar (seed) la base de datos del proyecto con datos utilizando **seed classes**. Todas estas clases se almacenan en el directorio `database/seeders`.

```php
// Registros autores
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class AuthorSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        for ($i=0; $i < 5; $i++) { 
            DB::table('authors')->insert([
                'name' => 'author'.$i,
                'email' => 'email'.$i.'@gmail.com',
            ]);
        }
    }
}
```


```php
// Registros libros
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class BookSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        for ($i=0; $i < 5; $i++) { 
            DB::table('books')->insert([
                'title' => 'título'.$i,
                'author_id' => $i+1,
            ]);
        }
    }
}
```

De forma predeterminada, se define una clase `DatabaseSeeder`. Desde esta clase se puede utilizar el método de llamada (`call` method) para ejecutar otras clases de inicialización, lo que le permite controlar el orden de inicialización.

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Seed the application's database.
     *
     * @return void
     */
    public function run()
    {
        $this->call([
            AuthorSeeder::class,
            BookSeeder::class,
        ]);
    }
}
```

```
// Running Seeders. This command is useful for completely re-building your database
php artisan migrate:fresh --seed
```