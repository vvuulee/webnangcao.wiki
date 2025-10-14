Route:Route trong Laravel là cách bạn định nghĩa các URL cho ứng dụng của mình và xác định cách ứng dụng sẽ phản hồi khi người dùng truy cập vào các URL đó. 🗺️

Hãy coi nó như một bản đồ chỉ đường. Khi có một yêu cầu (request) từ trình duyệt đến một địa chỉ web (ví dụ: yourdomain.com/about), hệ thống routing của Laravel sẽ xem bản đồ này để quyết định phải làm gì tiếp theo, chẳng hạn như hiển thị một trang cụ thể hoặc thực thi một đoạn mã logic trong Controller.
code:
Route::get('/course',[CourseController::class,'index'])->name('course.index');

controller:Controller trong Laravel là một lớp (class) PHP có nhiệm vụ nhận các yêu cầu (requests) từ Route và xử lý logic cho các yêu cầu đó. 🧑‍✈️ Nó đóng vai trò trung gian, điều phối giữa Model (dữ liệu) và View (giao diện người dùng)
code:<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Course;

class CourseController extends Controller
{
    public function index(){
        $courses = Course::all();
        return view('course.index',compact('courses'));
    }
    public function create(){

    }
    public function store(Request $request){

    }
    public function show($id){

    }
    public function edit($id){

    }
    public function update(Request $request, $id){

    }
    public  function destroy($id){

    }
}
view:View trong Laravel là thành phần chịu trách nhiệm hiển thị giao diện người dùng (UI).  Nó là tệp tin chứa mã HTML và CSS để trình bày dữ liệu mà người dùng thấy trên trình duyệt.
