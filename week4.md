database: là nơi lưu trữ toàn bộ dữ liệu cho ứng dụng của bạn. 🗃️ Trong Laravel, bạn có thể hình dung nó như một tập hợp các bảng (giống như các trang tính Excel), nơi mỗi bảng lưu trữ một loại thông tin cụ thể.


migration:Migration trong Laravel là một hệ thống kiểm soát phiên bản (version control) cho cơ sở dữ liệu của bạn. 🐘 Nó cho phép bạn và nhóm của bạn dễ dàng sửa đổi và chia sẻ cấu trúc (schema) của cơ sở dữ liệu ứng dụng.
code:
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
    public function up()
    {
        Schema::create('course', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->string('intructor');
            $table->string('courseHead');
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
        Schema::dropIfExists('course');
    }
};
Eloquent ORM:
Eloquent ORM (Object-Relational Mapping) là một công cụ mạnh mẽ được tích hợp sẵn trong framework Laravel. Nó cung cấp một cách triển khai Active Record đơn giản và đẹp mắt để làm việc với cơ sở dữ liệu của bạn. Về cơ bản, Eloquent cho phép bạn tương tác với các bảng trong cơ sở dữ liệu như thể chúng là các đối tượng (objects) trong PHP.
Thay vì phải viết các câu lệnh SQL phức tạp để truy vấn dữ liệu, bạn có thể sử dụng cú pháp PHP trực quan và dễ đọc của Eloquent.



