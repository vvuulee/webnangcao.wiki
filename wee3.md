userstory 5:
Route:định nghĩa URL và ánh xạ tới hành động xử lý (callback hoặc controller method). Laravel hỗ trợ nhiều HTTP methods như GET, POST, PUT, DELETE,... Routing giúp ứng dụng được tổ chức theo mô hình MVC rõ ràng và có cấu trúc.

Nội dung chính

Định nghĩa route đơn giản (closure hoặc view).

Truyền tham số động vào route ({id}, {slug}, ...).

Gắn route với controller method.

Đặt tên cho route để tiện sử dụng khi generate URL.
code:
Route::get('/', function () {
    return view('welcome');
});
//trang hien tat ca khoa hoc
Route::get('/courses', [CourseController::class, 'index'])->name('courses.index');
//hien thi form tao khoa hoc
Route::get('/courses/create',[CourseController::class,'create'])->name('courses.create');
//luu du lieu tu form vao database
Route::post('/courses',[CourseController::class,'store'])->name('courses.store');
//hienj thi thong tin chi tiet khoa hoc
Route::get('/courses/{course}',[CourseController::class,'show'])->name('courses.show');
//chinhr sua khoa hoc
Route::get('/courses/{course}/edit',[CourseController::class,'edit'])->name('courses.edit');
//cap nhat tu from chinh suar vao database
Route::put('/courses/{course}',[CourseController::class,'update'])->name('courses.update');
//xoa khoa khoc
Route::delete('/courses/{course}',[CourseController::class,'destroy'])->name('courses.destroy');

usserstory 6:
controller: Controllers in Laravel Khái niệm

Controller là lớp trung gian xử lý request: → Gọi logic nghiệp vụ (Model hoặc Service). → Trả về View, JSON, hoặc Redirect.

Nội dung chính

Tạo controller bằng Artisan (php artisan make:controller).

Multi-action controller: chứa nhiều action trong cùng một controller.

Resource controller: tuân thủ chuẩn RESTful.
Giữ controller "mỏng" (thin controller) – di chuyển logic phức tạp sang service riêng.

Tích hợp với middleware, authorization, validation để tăng tính bảo mật và kiểm soát request.
code:
 public function index()
    {
        $courses = Course::latest()->paginate(9);
        return view('courses.index',compact('courses'));
    }
 public function create()
    {
        return view('courses.create');
    }
public function store(Request $request)
    {
       $validatedData = $request->validate([
            "title" => 'required|string|max:255',
            'description' => 'required|string',
            'price' => 'required|numeric|min:0',
            'instructor' => 'nullable|string|max:255',
        ]);
       Course::create($validatedData);
        return redirect()->route('courses.index')
        ->with('success','khoa hoc da duoc tao thanh cong');
    }
 public function show(Course $course)
    {
        return view('courses.show',compact('course'));
    }
public function edit(Course $course)
    {
        return view('courses.edit',compact('course'));
    }
public function update(Request $request, Course $course)
    {
        $validateData = $request->validate([
            'title' => 'required|string|max:255',
            'description' => 'required|string',
            'price' => 'required|numeric|min:0',
            'instructor' => 'nullable|string|max:255',
        ]);
        $course -> update($validateData);
        return redirect()->route('courses.index')
        ->with('success','khoa hoc da duoc update');
    }
public function destroy(Course $course)
    {
$course ->delete();
return redirect()->route('courses.index')
->with('success','khoa hoc da bi xoa');
    }
    
}


view:in Laravel Khái niệm

View là nơi hiển thị dữ liệu cho người dùng (thường là file Blade). Controller truyền dữ liệu từ backend sang View.

Nội dung chính

Sử dụng Blade Template Engine để quản lý giao diện.

Tái sử dụng layout thông qua @extends và @section.

Sử dụng các directive tiện lợi (@if, @foreach, @include, ...).

Hiển thị biến an toàn bằng cú pháp {{ }}.



