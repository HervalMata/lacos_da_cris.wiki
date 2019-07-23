Imagens dos Produtos   
34 - Iniciando a modelagem das imagens dos produtos   
    ``php artisan make:model Models/ProductPhoto -m -r``  

   CreateProductPhotoTable  
     `$table->string('file_name');`    
     `$table->string('product_id')->unsigned();`    
     `$table->foreign('product_id')->references('id')->on('products');`   

   Model ProductPhoto  
   `protected $fillable = ['file_name', 'product_id'];`  

   Criar pasta storage/app/faker/product_phpotos  
     copiar fotos para  esta pasta  

35 - Preparando ambiente de upload falso de imagens  
    
   Model ProductPhoto   
   `const BASE_PATH = 'app/public';`   
   `const DIR_PRODUCTS = 'products';`  
   `const PRODUCTS_PATH = self::BASE_PATH . '/' . self::DIR_PRODUCTS;`  

   `php artisan make:seeder ProductPhotosSeeder`  

   ProductPhotosTableSeeder  
   `$products = Product::all();`  
   `$this->deleteAllPhotosInProductsPath();` 
   `$products->each(function ($product) use($self) {

    });`    

   `$path = ProductPhoto::PRODUCTS_PATH;`  
   `\File::deleteDirectory(storage_path($path), true);`  

    DatabaseSeeder  
    `$this->call(ProductPhotosTableSeeder::class);`  

    `php artisan migrate:refresh --seed`  

36 - Criando registro de imagens  
    ProductPhotosTableSeeder  
    `private function createPhotoDir(Product $product) {  
       $path = ProductPhoto::photosPath($product->id);    
       \File::makeDirectory($path, 0777, true );    
    }`  

   Model ProductPhoto  
   `public static function phothosPath($productId) {    
      $path = self::PRODUCTS_PATH;  
      return storage_path("{$path}/{$productID}");  
    }`  

    ProductPhotosTableSeeder
    `$products = Product::all();`  
   `$this->deleteAllPhotosInProductsPath();` 
   `$self = $this;`   
   `$products->each(function ($product) use($self) {
       $self->createPhotoDir($product);
    });` 