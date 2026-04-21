# Phần 1 – Phân tích quản lý version trong Spring Boot

## Vì sao không cần ghi version cho dependency Spring?

Trong Spring Boot, ta thường KHÔNG cần ghi version cho các thư viện thuộc hệ sinh thái Spring vì:

Spring Boot sử dụng cơ chế **Dependency Management** thông qua:

- spring-boot-dependencies (BOM - Bill of Materials)

---

## Cách nó hoạt động

Khi bạn dùng:

```gradle
implementation 'org.springframework.boot:spring-boot-starter-web'