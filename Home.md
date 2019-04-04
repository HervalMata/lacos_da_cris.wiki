Imagens dos Produtos   
34 - Iniciando a modelagem das imagens dos produtos   
    `php artisan make:model Models/ProductPhoto -f -m -r`  

   CreateProductPhotoTable  
     `$table->string('file_name');`    
     `$table->string('product_id')->unsigned();`    
     `$table->foreign('product_id')->references('id')->on('products');`  

   Deletar factory  

   Model ProductPhoto  
   `protected $fillable = ['file_name', 'product_id'];`