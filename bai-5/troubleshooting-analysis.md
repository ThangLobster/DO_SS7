# Phân tích sự cố CI: `UnsupportedClassVersionError` trên `notification-service`

## 1. Phân tích nguyên nhân gốc rễ (Root Cause)

### Bối cảnh xảy ra lỗi
Thông báo lỗi trên pipeline GitHub Actions:
```text
UnsupportedClassVersionError: class file has been compiled by a more recent version of the Java Runtime (class file version 65.0), this version of the Java Runtime only recognizes class file versions up to 61.0
```
Lỗi `java.lang.UnsupportedClassVersionError` xảy ra khi **JVM dùng để chạy (runtime)** có phiên bản **thấp hơn** phiên bản **JDK đã dùng để biên dịch (compile-time)** mã nguồn hoặc thư viện phụ thuộc (`.class` / `.jar`).

### Vai trò của số hiệu "class file version"
Mỗi phiên bản Java compiler (`javac`) sẽ gắn một mã số **major class file version** vào header của file `.class` được sinh ra (theo quy chuẩn của Java Virtual Machine Specification, công thức cho các bản Java hiện đại là `major_version = 44 + Java_SE_version`):

| Phiên bản Java (JDK) | Class file version |
| :--- | :--- |
| Java 8 | 52.0 |
| Java 11 | 55.0 |
| Java 17 | **61.0** |
| Java 21 | **65.0** |

*(Thông tin này có thể tra cứu trực tiếp trong tài liệu chính thức của Oracle Java Virtual Machine Specification - Chapter 4: The `class` File Format, hoặc danh sách `ClassFileFormatVersion` trong JDK).*

Từ bảng ánh xạ trên, có thể kết luận chính xác:
- **65.0**: Mã bytecode được biên dịch bởi **Java 21**.
- **61.0**: Môi trường Java Runtime đang chạy trên GitHub Actions chỉ là **Java 17** (chỉ đọc được tối đa class file version 61.0).

### Tại sao chạy được trên máy cá nhân nhưng lại lỗi trên GitHub Actions?
Sự khác biệt cốt lõi nằm ở **sự không đồng nhất giữa môi trường phát triển (local) và môi trường CI**:
- Trên **máy cá nhân của lập trình viên**: Đã cài đặt và cấu hình sẵn **JDK 21** (`JAVA_HOME` trỏ tới JDK 21), nên cả quá trình biên dịch lẫn chạy đều dùng Java 21.
- Trên **GitHub Actions runner (`ubuntu-latest`)**: File cấu hình `.github/workflows/ci.yml` đang thiết lập phiên bản Java thấp hơn (cụ thể là **Java 17** qua `actions/setup-java`), hoặc bỏ qua bước cài đặt Java nên runner sử dụng phiên bản JDK mặc định thấp hơn 21. Khi Gradle hoặc ứng dụng cố gắng nạp bytecode được biên dịch cho Java 21 (version 65.0) trên JVM 17 (tối đa 61.0), JVM lập tức ném ra `UnsupportedClassVersionError`.

---

## 2. Đề xuất giải pháp

### Vị trí cần điều chỉnh trong `ci.yml`
Cần rà soát bước thiết lập môi trường Java sử dụng `actions/setup-java` trong `.github/workflows/ci.yml`, đảm bảo thuộc tính `java-version` khớp với phiên bản JDK mà dự án đang phát triển (**Java 21**):

```yaml
      - name: Setup Java JDK
        uses: actions/setup-java@v4
        with:
          java-version: '21'   # Điều chỉnh từ '17' (hoặc phiên bản cũ hơn) lên '21'
          distribution: 'temurin'
```

**Giải thích:** Khi cập nhật `java-version: '21'`, `actions/setup-java@v4` sẽ cài đặt JDK 21 và thiết lập `JAVA_HOME` + `PATH` trên runner trỏ về JDK 21. Nhờ đó, JVM trên CI có thể nhận diện được class file version 65.0, khắc phục triệt để lỗi `UnsupportedClassVersionError`.

### Nguyên tắc phòng tránh tái diễn trong tương lai
1. **Khai báo phiên bản Java tập trung (Single Source of Truth):**
   Sử dụng Gradle **Java Toolchains** trong `build.gradle`:
   ```groovy
   java {
       toolchain {
           languageVersion = JavaLanguageVersion.of(21)
       }
   }
   ```
   Hoặc lưu phiên bản vào file `.java-version` / `gradle.properties` và dùng tham số `java-version-file` trong `actions/setup-java@v4` để máy local và CI luôn đồng bộ cùng một phiên bản JDK.
2. **Kiểm soát thay đổi cấu hình CI qua Pull Request:** Khi nâng cấp phiên bản Java cho service, cần cập nhật đồng thời `build.gradle` và `.github/workflows/ci.yml` trong cùng một PR, tránh để CI chạy lệch phiên bản với local.
