- **Database: Migrations:** https://laravel.com/docs/8.x/migrations

## Migraciones
**Ejemplo de uso:**
```bash
// Crear modelo (model), controlador (-c), relación entre ambos (-r abreviatura de --resource) y migración (-m).
// Por convenio el nombre del modelo ha de ir con la primera letra en mayúscula, en inglés y en singular.
php artisan make:model Author -mcr
php artisan make:model Book -mcr
```
**En Laravel implementamos el contenido de las tablas, la ruta de las migraciones se encuentran en: `./database/migrations`**
```php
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
            $table->timestamps();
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
            $table->unsignedBigInteger('author_id');
            $table->foreign('author_id')->references('id')->on('authors');
            $table->string('title');
            $table->timestamps();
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

- **Database: Seeding:** https://laravel.com/docs/8.x/seeding#writing-seeders
