# Hướng Dẫn Cài Đặt Git & Kết Nối GitHub

## ⚙️ 1. Cài Đặt Git

### 🪟 **Windows**

1. Tải Git từ: https://git-scm.com/downloads
2. Mở file `.exe` và chọn **Next** cho đến khi cài xong.
3. Sau khi cài, mở **Command Prompt (CMD)** hoặc **PowerShell**, kiểm tra:

   ```bash
   git --version
   ```

   Nếu hiện `git version 2.x.x` → ✅ thành công!

### 🍎 **macOS**

Mở Terminal và gõ:

```bash
brew install git
git --version
```

## 👤 3. Cấu Hình Git (Chỉ Làm 1 Lần)

Khai báo tên & email để Git lưu thông tin người commit:

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email_github@gmail.com"
```

Kiểm tra lại:

```bash
git config --list
```

## ☁️ 4. Tạo Tài Khoản GitHub

1. Truy cập [https://github.com/](https://github.com/)
2. Nhấn **Sign up**
3. Đăng ký bằng email và xác nhận tài khoản.

# Hướng dẫn chạy để có thể chạy được project

## Yêu cầu:

- Python 3.x
- Streamlit
- Các thư viện cần thiết nằm trong `requirements.txt`

## Cài đặt:

### Trong visual studio code gõ các lệnh như sau:

```bash
git clone # điền liên link github sau
cd streamlit-chat
pip install -r requirements.txt (nếu câu lệnh lỗi vui lòng tìm những câu lệnh phù hợp với phiên bản python của bạn)
```

### Cài đặt FireBase:

1.  Tạo tài khoản Firebase và đăng nhập
2.  Chọn **Create a new Firebase project** sau đó tạo một project mới.
3.  Tiếp theo chọn **+ Add app** -> chọn Web.
4.  Sau khi đã đặt tên sẽ suất hiện ra một đoạn code bạn hãy:

    - vào folder **.streamlit** sẽ có file **secrets.toml**
    - copy đoạn code:

      - Ví dụ:
        apiKey: "AIzaSyAujCPCqcDDrI8pTszbR5LtaenTK2V8QlI",
        authDomain: "haha-522ff.firebaseapp.com",
        projectId: "haha-522ff",
        storageBucket: "haha-522ff.firebasestorage.app",
        messagingSenderId: "532992361099",
        appId: "1:532992361099:web:faada5d48f1b6846e64a8e",
        measurementId: "G-N776LH52PC"

    - Thay dấu ":" -> "=", bỏ những dấu "," ở cuối mỗi dòng và thêm dấu ""

      - Ví dụ:

            "apiKey" = "AIzaSyAujCPCqcDDrI8pTszbR5LtaenTK2V8QlI"
            "authDomain" = "haha-522ff.firebaseapp.com"
            "projectId" = "haha-522ff"
            "storageBucket" = "haha-522ff.firebasestorage.app"
            "messagingSenderId" = "532992361099"
            "appId" = "1:532992361099:web:faada5d48f1b6846e64a8e"
            "measurementId" = "G-N776LH52PC"

    - Paste vào **[firebase_client]**.

5.  chọn icon ⚙️ ở góc trên bên trái -> **project settings** -> **service accounts** -> chọn mục **python** -> chọn **Generate new private key**

6.  Sau khi tải về hãy mở file lên làm tương tự ở phần trên nhưng paste vào **[firebase_admin]**

7.  chọn **Build** tạo **Authentication** -> chọn **Get Started** -> chọn **Email/password** -> **Enable** cả 2 mục -> save

8.  chọn **Build** tạo **Firestore Database** -> chọn **Create database** -> cài đặt (nên để location ở singapore)

9.  chọn **Build** tạo **Realtime Database** -> chọn **Create database** -> cài đặt (nên để location ở singapore)

10. Lấy Link sau khi đã tạo được ở **Realtime Database** để thêm vào dòng cuối của **[firebase_client]**.

    - Ví dụ:

          "apiKey" = "AIzaSyAujCPCqcDDrI8pTszbR5LtaenTK2V8QlI"
          "authDomain" = "haha-522ff.firebaseapp.com"
          "projectId" = "haha-522ff"
          "storageBucket" = "haha-522ff.firebasestorage.app"
          "messagingSenderId" = "532992361099"
          "appId" = "1:532992361099:web:faada5d48f1b6846e64a8e"
          "measurementId" = "G-N776LH52PC"
          "databaseURL" = "https://haha-522ff-default-rtdb.asia-southeast1.firebasedatabase.app/"

### Chạy LLM trên Google Colab

1. Truy cập vào link google colab để chạy LLM: https://drive.google.com/file/d/1g22jHyLXOoBzmztR03bPcRzHuY9mOrDI/view?usp=sharing

2. Sau khi đã mở chạy theo thứ tự từ trên xuống.

3. Sau khi đã chạy xong sẽ suất hiện link để copy -> tiến hành copy link paste vào phần **host** trong file **app.py**

**Lưu ý:** Trong quá trình chạy không được tắt Google Colab

### Chạy chương trình

Chạy đoạn code bên dưới bằng terminal trong Visual Studio Code

```bash
  streamlit run app.py
```

Sau khi chạy chạy thì sẽ hiển thị trang web để có thể tương tác
