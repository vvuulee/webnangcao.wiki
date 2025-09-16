database: là nơi lưu trữ toàn bộ dữ liệu cho ứng dụng của bạn. 🗃️ Trong Laravel, bạn có thể hình dung nó như một tập hợp các bảng (giống như các trang tính Excel), nơi mỗi bảng lưu trữ một loại thông tin cụ thể.
code:
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasFactory;
    protected $fillable = [
        'name',
        'description',
        'price',
    ];
}