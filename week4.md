database: là nơi lưu trữ toàn bộ dữ liệu cho ứng dụng của bạn. 🗃️ Trong Laravel, bạn có thể hình dung nó như một tập hợp các bảng (giống như các trang tính Excel), nơi mỗi bảng lưu trữ một loại thông tin cụ thể.
code:
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Product extends Model
{
    use HasFactory;

    /**
     * The attributes that are mass assignable.
     *
     * @var array<int, string>
     */
    // DÒNG NÀY QUAN TRỌNG NHẤT
    protected $fillable = [
        'category_id', 
        'name', 
        'slug', 
        'description', 
        'image_url', 
        'price'
    ];


    
   
     
    public function category(): BelongsTo
    {
        return $this->belongsTo(Category::class);
    }
}

<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;
class Category extends Model
{
    use HasFactory;
    public function products():HasMany
    {
        return $this->hasMany(Product::class);
    }
}
migration:
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up():void
    {

        Schema::create('categories',function(Blueprint $table){
        $table->id();
        $table->string('name');
        $table->string('slug')->unique();
        $table->timestamps();
    }); 
 }
};
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
   public function up():void{

    Schema::create('products',function(Blueprint $table ){
        $table->id();
        $table->foreignId('category_id')->constrained()->onDelete('cascade');
        $table->string('name');
        $table->string('slug');
        $table->text('description')->nullable();
        $table->string('image_url');
        $table->decimal('price', 10, 0);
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
        Schema::dropIfExists('products');
    }
};



