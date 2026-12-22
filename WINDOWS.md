# Toán cho AI Research trên Windows

Hướng dẫn cho Windows 10/11 x64 dùng PowerShell, Python 3.12 và uv. Bạn có thể chạy trực tiếp trên Windows mà không cần WSL.

## 1. Chuẩn bị máy mới

Mở PowerShell và chỉ cài những công cụ còn thiếu. VS Code dùng để chỉnh sửa mã và mở notebook.

```powershell
winget install --exact --id Git.Git
winget install --exact --id astral-sh.uv
winget install --exact --id Microsoft.VisualStudioCode
```

Đóng rồi mở lại PowerShell để nhận đường dẫn mới. Nếu lệnh `winget` chưa có, cài hoặc cập nhật **App Installer** trong Microsoft Store.

```powershell
git --version
uv --version
uv python install 3.12
```

## 2. Clone và tạo môi trường

Ví dụ này lưu mã trong thư mục cá nhân. Nếu đã clone, mở thư mục dự án và chuyển đến phần 4. Với repo riêng tư, đăng nhập tài khoản GitHub có quyền truy cập khi Git yêu cầu.

```powershell
$base = Join-Path $HOME "workspace\learning"
New-Item -ItemType Directory -Force -Path $base | Out-Null
Set-Location $base
git clone https://github.com/viettt0119/basic_ai_researcher.git basic_ai_researcher
Set-Location .\basic_ai_researcher
uv sync --locked --python 3.12
```

uv tạo `.venv` riêng cho Windows. Không sao chép môi trường từ WSL. Bạn có thể dùng `uv run` mà không cần kích hoạt môi trường thủ công.

## 3. Kiểm tra môi trường và học tiếp

```powershell
uv run --locked python -c "import numpy as np, matplotlib, ipykernel; print(np.mean([1, 2, 3]))"
```

Nếu thấy `2.0`, các thư viện cần cho bài toán cơ bản đã nạp được. Nhóm `dev` trong dự án đã có `ipykernel`.

### Mở notebook trong VS Code

```powershell
code .
```

Cài hai extension **Python** và **Jupyter** của Microsoft. Mở [01_math/1_math_function.ipynb](01_math/1_math_function.ipynb), bấm **Select Kernel → Python Environments** rồi chọn `.venv\Scripts\python.exe` trong thư mục hiện tại. Chạy ô mã đầu tiên bằng **Shift+Enter**.

Nếu thiếu kernel, dùng **Python: Select Interpreter** trong **Ctrl+Shift+P** để chọn đúng file Python trên rồi mở lại notebook.

Chạy các ô theo thứ tự từ trên xuống để xem đồ thị hàm tuyến tính. Phần hàm bậc hai hiện có ví dụ bằng văn bản.

## 4. Làm việc trên nhiều máy

Mở PowerShell tại `basic_ai_researcher`. Chạy `git status` trước. Nếu còn thay đổi, lưu và commit phần đang làm trước khi cập nhật. Khi thư mục làm việc sạch, chạy lần lượt các lệnh sau. Nếu Git báo lỗi, dừng để kiểm tra trước khi đồng bộ môi trường.

```powershell
git pull --ff-only
uv sync --locked --python 3.12
```

Sau khi sửa, lưu file và xem `git status`. Thay đường dẫn ví dụ bằng file bạn muốn gửi. Kiểm tra nội dung trước khi commit, tránh đưa `.venv`, khóa truy cập hay dữ liệu riêng tư vào Git.

```powershell
git add -- "01_math/1_math_function.ipynb"
git diff --cached
git commit -m "Cập nhật bài hàm số"
git push
git status -sb
```

Nếu `uv sync --locked` báo lỗi định dạng lockfile, kiểm tra phiên bản uv và cập nhật bằng `winget upgrade --exact --id astral-sh.uv` nếu đã cài qua WinGet. Giữ nguyên `uv.lock` khi thiết lập máy mới.
