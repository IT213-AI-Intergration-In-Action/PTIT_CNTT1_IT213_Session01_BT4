# BÀI TẬP 4: THỰC HÀNH CẤU HÌNH HYBRID AI RUNTIME (SPRING BOOT)

---

## 1. MỤC TIÊU DỰ ÁN
Thiết lập dự án Spring Boot sử dụng Spring AI, cung cấp khả năng chuyển đổi linh hoạt (switch) giữa hai môi trường trí tuệ nhân tạo thông qua Spring Profiles:
1. **Local Environment:** Sử dụng mô hình `qwen2.5-coder:7b` chạy nội bộ qua Ollama.
2. **Cloud Environment:** Sử dụng mô hình `google/gemini-2.5-flash` chạy qua API Aggregator OpenRouter (tương thích chuẩn OpenAI).

---

## 2. CẤU HÌNH DEPENDENCIES (GRADLE)

File `build.gradle` cần khai báo cả hai bộ thư viện Starter của Spring AI cho Ollama và OpenAI, đồng thời nạp Spring AI BOM (Bill of Materials) để quản lý phiên bản đồng nhất.

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.4'
    id 'io.spring.dependency-management' version '1.1.6'
}

group = 'com.rikkei'
version = '1.0.0-SNAPSHOT'
sourceCompatibility = '17'

repositories {
    mavenCentral()
    // Khai báo repository milestone để tải các phiên bản Spring AI mới nhất
    maven { url 'https://repo.spring.io/milestone' }
}

ext {
    set('springAiVersion', "1.0.0-M2")
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Spring AI Starter cho môi trường Local (Ollama)
    implementation 'org.springframework.ai:spring-ai-ollama-spring-boot-starter'
    
    // Spring AI Starter cho môi trường Cloud (OpenAI API / OpenRouter)
    implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter'
    
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

dependencyManagement {
    imports {
        // Quản lý phiên bản thống nhất cho toàn bộ hệ sinh thái Spring AI
        mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}"
    }
}
```

---

## 3. CẤU HÌNH SPRING PROFILES (PROPERTIES)

Hệ thống sử dụng 3 file properties riêng biệt đặt trong thư mục `src/main/resources/` để đảm bảo tính đóng gói (encapsulation) và bảo mật.

### 3.1. File cấu hình mặc định: `application.properties`
File này đóng vai trò cấu hình chung và thiết lập profile mặc định khởi chạy là `local`.

```properties
spring.application.name=hybrid-ai-runtime

# Thiết lập profile mặc định là local
spring.profiles.active=local
```

### 3.2. File cấu hình Local: `application-local.properties`
File này chỉ được nạp khi profile `local` được kích hoạt. Chứa cấu hình kết nối tới engine Ollama đang chạy trên máy tính lập trình viên.

```properties
# Cấu hình Spring AI kết nối tới Ollama
spring.ai.ollama.base-url=http://localhost:11434

# Chỉ định mô hình Qwen2.5-Coder (7 Tỷ tham số)
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

### 3.3. File cấu hình Cloud: `application-cloud.properties`
File này chỉ được nạp khi profile `cloud` được kích hoạt. Chứa cấu hình kết nối tới OpenRouter thông qua bộ thư viện OpenAI Starter của Spring AI. API Key được ánh xạ qua biến môi trường để đảm bảo an toàn tuyệt đối.

```properties
# Ghi đè Base URL của OpenAI thành Base URL của OpenRouter
spring.ai.openai.base-url=https://openrouter.ai/api/v1

# Nhận API Key từ biến môi trường hệ thống để bảo mật (Không ghi cứng mật khẩu)
spring.ai.openai.api-key=${OPENROUTER_API_KEY}

# Chỉ định mô hình Gemini 2.5 Flash trên hệ thống OpenRouter
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

---

## 4. HƯỚNG DẪN KHỞI CHẠY ỨNG DỤNG TỪ DÒNG LỆNH (CLI)

Để chuyển đổi sang môi trường Cloud mà không cần sửa đổi bất kỳ mã nguồn hay file properties nào, lập trình viên sử dụng Command Line Interface (CLI) và truyền tham số trực tiếp.

### Bước 1: Khai báo biến môi trường API Key
Trước khi chạy ứng dụng, bạn cần cung cấp giá trị cho biến `${OPENROUTER_API_KEY}`. Có thể truyền trực tiếp cùng lệnh khởi chạy (Inline Environment Variable).

### Bước 2: Chạy ứng dụng với Profile Cloud
Sử dụng công cụ Gradle Wrapper (`gradlew`) đi kèm dự án Spring Boot:

**Trên hệ điều hành Linux / macOS (Terminal):**
```bash
OPENROUTER_API_KEY="sk-or-v1-abc123xyz..." ./gradlew bootRun --args='--spring.profiles.active=cloud'
```

**Trên hệ điều hành Windows (PowerShell):**
```powershell
$env:OPENROUTER_API_KEY="sk-or-v1-abc123xyz..."
.\gradlew bootRun --args='--spring.profiles.active=cloud'
```

**Giải thích lệnh:**
* `$env:OPENROUTER_API_KEY` (hoặc `OPENROUTER_API_KEY=...`): Gán khóa bảo mật vào biến môi trường hệ thống. Khi Spring Boot khởi động, nó sẽ tự động đọc giá trị này và nhúng vào `application-cloud.properties`.
* `./gradlew bootRun`: Lệnh Gradle để compile và khởi chạy ứng dụng Spring Boot.
* `--args='--spring.profiles.active=cloud'`: Ghi đè cấu hình profile mặc định (local) thành `cloud`. Quá trình này sẽ kích hoạt `OpenAiAutoConfiguration` thay vì `OllamaAutoConfiguration`.
