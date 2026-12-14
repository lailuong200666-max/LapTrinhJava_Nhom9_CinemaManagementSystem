# Hệ thống Quản lý Rạp chiếu phim (CinemaManager) — Nhóm 9

Project Java Swing (Maven + NetBeans) sử dụng giao diện **FlatLaf** và kết nối **SQL Server (JDBC)** theo mô hình **MVC**.

## Cấu trúc thư mục (`CinemaManager/`)

```text
CinemaManager/
├── pom.xml                                        # Khai báo thư viện FlatLaf & mssql-jdbc, cấu hình JDK 17
└── src/main/java/com/nhom9/cinema/
    ├── model/                                     # Các lớp Entity: User, Movie, Room, Seat, Showtime, Ticket, Customer (JV-06)
    ├── dao/                                       # Các lớp DAO truy vấn SQL Server (JV-07..10)
    ├── util/                                      # DBConnection.java & tiện ích dùng chung (JV-06)
    └── ui/
        └── MainFrame.java                         # Cửa sổ chính: Sidebar + CardLayout (JV-01)
```

## Cách mở & chạy trên NetBeans

1. Mở **Apache NetBeans** → **File → Open Project...** → chọn thư mục `CinemaManager`.
2. Chuột phải vào project **CinemaManager** → **Clean and Build** (Maven tự tải `flatlaf` và `mssql-jdbc`).
3. Chuột phải vào `com.nhom9.cinema.ui.MainFrame` → **Run File** (`Shift + F6`).

## Quy ước ghép màn hình cho các thành viên

- Mỗi phân hệ (`JV-03`, `JV-04`, `JV-05`) thiết kế màn hình dưới dạng `JPanel` trong package `com.nhom9.cinema.ui`.
- Khi tích hợp vào `MainFrame`, gọi:
  - `mainFrame.registerPanel(MainFrame.CARD_MOVIES, panel)`
  - `mainFrame.registerPanel(MainFrame.CARD_TICKETING, panel)`
  - `mainFrame.registerPanel(MainFrame.CARD_CUSTOMERS, panel)`
  - `mainFrame.registerPanel(MainFrame.CARD_REPORTS, panel)`
