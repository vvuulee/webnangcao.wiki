1. Create (Tạo user)
Form có @csrf để chống CSRF.

Validation Frontend: kiểm tra dữ liệu rỗng, email sai định dạng.

Validation Backend: kiểm tra username/email trùng, email hợp lệ, mật khẩu (nếu có).

Khi hợp lệ, lưu vào database (create).
code:public function create()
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
view:
<h1>Thêm Khóa Học Mới</h1>


@if ($errors->any())
    <div style="color: red;">
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

<form action="{{ route('courses.store') }}" method="POST">
    @csrf  {{-- Bắt buộc phải có để bảo mật --}}

    <div>
        <label for="title">Tên khóa học:</label><br>
        <input type="text" id="title" name="title" value="{{ old('title') }}" style="width: 100%;">
    </div>
    <br>
    <div>
        <label for="description">Mô tả:</label><br>
        <textarea id="description" name="description" rows="5" style="width: 100%;">{{ old('description') }}</textarea>
    </div>
    <br>
    <div>
        <label for="price">Giá tiền:</label><br>
        <input type="number" id="price" name="price" value="{{ old('price') }}">
    </div>
    <br>
    <div>
        <label for="instructor">Giảng viên:</label><br>
        <input type="text" id="instructor" name="instructor" value="{{ old('instructor') }}">
    </div>
    <br>
    <button type="submit">Lưu Khóa Học</button>
</form>

2. Read (Xem danh sách user)
Lấy toàn bộ user bằng User::all() hoặc query tương đương.

Có thể phân trang nếu cần.

Chỉ admin được xem danh sách.
code:
public function index()
    {
        $courses = Course::latest()->paginate(9);
        return view('courses.index',compact('courses'));
    }
public function show(Course $course)
    {
        return view('courses.show',compact('course'));
    }

3. Edit (Chỉnh sửa user)
Form có @csrf.

Validation tương tự phần Create, tránh sửa thành username/email bị trùng.

Có thể dùng userValidate() hoặc Request riêng để xác thực dữ liệu.
code:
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


4. Delete (Xóa user)
Xóa bằng method DELETE và dùng @csrf.

Có bước xác nhận trước khi xóa.

Chỉ admin có quyền.
code:
public function destroy(Course $course)
    {
$course ->delete();
return redirect()->route('courses.index')
->with('success','khoa hoc da bi xoa');
    }
