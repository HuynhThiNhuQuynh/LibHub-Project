
# LibHub - Library Management & E-Reading System

## 1. Giới thiệu

Hệ thống quản lý thư viện và đọc sách điện tử.

- Nhóm: N4-K1
- Kiến trúc: Microservices
- Nền tảng: Web và Android
- Số thành viên: 4

## 2. Backend Repositories

| Service | Repository | Port |
|---|---|---|
| User & Wallet | [User Service](https://github.com/nguyenvanquyen-p3t/library-user-service) | 5001 |
| Book & E-Reading | [Book Service](https://github.com/HuynhThiNhuQuynh/library-book-service) | 3002 |
| Borrow & Return | [Borrow Service](https://github.com/HuynhThiNhuQuynh/library-borrow-service) | 5003 |
| System Admin | [Admin Servic](https://github.com/HuynhThiNhuQuynh/library-admin-service) | 4000 |
| API Gateway | [API Gateway](https://github.com/HuynhThiNhuQuynh/library-api-gateway) | 8080 |

## 3. Frontend Repositories

| Nền tảng | Repository |
|---|---|
| Web Frontend | [web Fronend](https://github.com/HuynhThiNhuQuynh/library-web-frontend) |
| Android Mobile | [Android Mobile](https://github.com/HuynhThiNhuQuynh/library-mobile-android) |

## 4. Tài liệu và công cụ

| Tài liệu | Đường dẫn |
|---|---|
| Báo cáo đồ án | Bổ sung link  |
| Thiết kế Figma | Bổ sung link |
| Postman Workspace | Bổ sung link |
| API Contract | Bổ sung link |

## 5. Kiến trúc hệ thống

```mermaid
flowchart TD
    WEB[Web Application] --> GW[API Gateway :8080]
    MB[Android Application] --> GW
    GW --> U[User Service :5001]
    GW --> B[Book Service :3002]
    GW --> BR[Borrow Service :5003]
    GW --> A[Admin Service :4000]
```

## 6. Quy định chung

- Client gọi API thông qua API Gateway.
- Các service sử dụng API Contract đã thống nhất.
- Không commit password, JWT, API Key hoặc private key.
- Không tự ý thay đổi endpoint khi chưa thống nhất với nhóm.
