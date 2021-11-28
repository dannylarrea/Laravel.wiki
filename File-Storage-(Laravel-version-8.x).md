## The Public Disk
- https://laravel.com/docs/8.x/filesystem#the-public-disk

:arrow_right: The `public` disk included in your application's `filesystems` configuration file is intended for files that are going to be publicly accessible. By default, the `public` disk uses the `local` driver and stores its files in `storage/app/public`.

To make these files accessible from the web, you should create a symbolic link from `public/storage` to `storage/app/public`. 

To create the symbolic link, you may use the `storage:link` Artisan command:

```
php artisan storage:link
```

## File Uploads
- https://laravel.com/docs/8.x/filesystem#file-uploads

In web applications, one of the most common use-cases for storing files is storing user uploaded files such as photos and documents. Laravel makes it very easy to store uploaded files using the store method on an uploaded file instance.

**Ejemplo de uso:**

Rutas

```php
Route::get('showbooks',[BookController::class,'index'])->name('showbooks');
Route::post('insertbook',[BookController::class,'insert'])->name('insertbook');
```
Registrar un libro (título y portada), en particular se subirá el fichero de portada al servidor

```html
    <!--Blade Template-->
    <form action="{{route('insertbook')}}" method="post" enctype="multipart/form-data">
        @csrf
        <input type="text" name="title" id="">
        <input type="file" name="bookcover" id="">
        <input type="submit" value="insertar libro">
    </form>
```
Se ha de llamar al método `store` con la ruta en la que desea `guardar` el archivo cargado:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Book;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class BookController extends Controller
{
    /**
     * Update the avatar for the user.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function insert(Request $request)
    {
        //bookcover: name del input, uploads: directorio storage/app/uploads
        $path = $request->file('bookcover')->store('uploads');
        $books=DB::insert('insert into books (title, bookcover) values (?,?)',[$request->input('title'), $path]);
        return redirect()->route('showbooks');
    }
}
```

## Deleting Files
- https://laravel.com/docs/8.x/filesystem#deleting-files

The `delete` method accepts a single filename or an array of files to delete:

```php
use Illuminate\Support\Facades\Storage;

Storage::delete('file.jpg');

Storage::delete(['file.jpg', 'file2.jpg']);
```