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
