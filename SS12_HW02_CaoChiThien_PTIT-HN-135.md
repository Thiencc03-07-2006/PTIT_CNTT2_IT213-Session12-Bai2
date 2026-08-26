# Bài 2: Dò Lỗi & Tối Ưu Cấu Hình — Xử Lý Bẫy Ô Nhiễm Standard Output (Stdio Pollution)

## 1. Phân tích nguyên nhân kỹ thuật

### Nguyên nhân gốc rễ

Trong Model Context Protocol (MCP) khi sử dụng Stdio Transport, toàn bộ giao tiếp giữa MCP Client (Claude Desktop) và MCP Server được thực hiện qua hai luồng của hệ điều hành:

* Standard Input (stdin): Server nhận yêu cầu JSON-RPC từ Client.

* Standard Output (stdout): Server trả về phản hồi JSON-RPC cho Client.

Luồng `stdout` chỉ được phép chứa dữ liệu JSON-RPC hợp lệ.

### Điều gì xảy ra với Spring Boot mặc định?

Khi khởi động bằng:

Java

```
SpringApplication.run(LogisticsMcpServerApplication.class, args);
```

Spring Boot sẽ tự động:

* In banner ASCII.

* In log khởi động (`INFO`, `DEBUG`, `ERROR`).

* Ghi các thông điệp này ra `System.out`.

Ví dụ, thay vì Client nhận:

JSON

```
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{}}}
```

nó lại nhận:

```
  .   ____          _            __ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \\ \\ \\
( ( )\\___ | '_ | '_| | '_ \\/ _` | \\ \\ \\
```

Sau đó mới đến JSON.

Claude Desktop cố phân tích byte đầu tiên của `stdout` như JSON nên gặp:

```
Unexpected token '.'
```

và ngay lập tức đóng kết nối.

### Luồng dữ liệu bị ô nhiễm

```mermaid
graph LR
    A["Claude Desktop<br/>(MCP Client)"] -- "stdout (JSON-RPC)<br/>Banner + Log + JSON → Parse Error" --> B["Spring Boot<br/>(MCP Server)"]
```

Kết luận: Chỉ cần một ký tự ngoài JSON xuất hiện trên `stdout` cũng đủ làm giao thức Stdio ngừng hoạt động.

## 2. Bản vá mã nguồn `LogisticsMcpServerApplication.java`

### Phiên bản đã sửa

Java

```
package com.rikkei.mcp;

import org.springframework.boot.Banner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LogisticsMcpServerApplication {

    public static void main(String[] args) {

        // Khởi tạo SpringApplication thủ công
        SpringApplication app =
                new SpringApplication(LogisticsMcpServerApplication.class);

        // Tắt hoàn toàn Banner ASCII
        app.setBannerMode(Banner.Mode.OFF);

        // Khởi động ứng dụng
        app.run(args);
    }
}
```

### Điểm thay đổi

|
Trước

|

Sau

|
| --- | --- |
|

`SpringApplication.run()`

|

`new SpringApplication(...)`

|
|

Banner mặc định

|

`Banner.Mode.OFF`

|
|

Banner ghi stdout

|

Không còn banner

|

Việc tắt banner loại bỏ toàn bộ phần ASCII gây lỗi ngay từ thời điểm khởi động.

## 3. Bản vá `logback-spring.xml`

Tạo file:

`src/main/resources/logback-spring.xml`

### Nội dung hoàn chỉnh

XML

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Appender ghi toàn bộ log sang Standard Error -->
    <appender name="STDERR"
              class="ch.qos.logback.core.ConsoleAppender">

        <target>System.err</target>

        <encoder>
            <pattern>
                %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
            </pattern>
        </encoder>
    </appender>

    <!-- Root logger -->
    <root level="INFO">
        <appender-ref ref="STDERR"/>
    </root>

</configuration>
```

### Kết quả

|
Loại log

|

Đầu ra

|
| --- | --- |
|

INFO

|

`System.err`

|
|

DEBUG

|

`System.err`

|
|

ERROR

|

`System.err`

|
|

JSON-RPC MCP

|

`System.out`

|

Nhờ đó, `stdout` hoàn toàn sạch để phục vụ giao thức MCP.

## 4. Giải thích cơ chế hoạt động

### Vì sao `System.err` không phá MCP?

Hệ điều hành cung cấp ba luồng chuẩn độc lập:

|
Luồng

|

Chức năng

|
| --- | --- |
|

`stdin`

|

Nhận dữ liệu

|
|

`stdout`

|

Xuất dữ liệu chuẩn

|
|

`stderr`

|

Xuất lỗi và log

|

Trong Stdio Transport:

* MCP Client đọc chỉ `stdout`.

* Log ghi sang `stderr` không được Client phân tích như JSON.

### Luồng sau khi sửa

```mermaid
graph TD
    A["Spring Boot<br/>MCP Server"]

    A -- "stdout<br/>JSON-RPC sạch" --> B["Claude Desktop<br/>Đọc stdout (JSON-RPC)"]
    A -- "stderr<br/>INFO / DEBUG / ERROR" --> C["Terminal / IDE<br/>Hiển thị stderr (Logs)"]

```

### Lợi ích

* Claude Desktop nhận được JSON-RPC hợp lệ 100%.

* Log vẫn xuất hiện đầy đủ trong Terminal hoặc cửa sổ IDE.

* Lập trình viên vẫn theo dõi được:

  * Startup.

  * INFO.

  * DEBUG.

  * ERROR.

  * Stack trace.

* Không làm ô nhiễm giao thức Stdio.

## So sánh trước và sau khi vá

|
Thành phần

|

Trước khi vá

|

Sau khi vá

|
| --- | --- | --- |
|

Banner Spring Boot

|

In ra `stdout`

|

Tắt hoàn toàn

|
|

Log INFO

|

`stdout`

|

`stderr`

|
|

Log DEBUG

|

`stdout`

|

`stderr`

|
|

Log ERROR

|

`stdout`

|

`stderr`

|
|

JSON-RPC

|

Bị trộn với log

|

Sạch hoàn toàn

|
|

Claude Desktop

|

Parse Error

|

Kết nối thành công

|

## Kết luận

Bẫy Stdio Pollution là một lỗi đặc trưng khi xây dựng MCP Server bằng Spring Boot. Giải pháp đúng gồm hai bước bắt buộc:

1. Tắt Banner bằng `Banner.Mode.OFF` để loại bỏ ký tự ASCII khỏi `stdout`.

2. Chuyển toàn bộ Logback sang `System.err` để giữ `stdout` chỉ chứa thông điệp JSON-RPC.

Sau khi áp dụng hai bản vá này, MCP Server vẫn ghi log đầy đủ cho việc debug nhưng không còn làm hỏng quá trình giao tiếp Stdio với Claude Desktop hoặc các MCP Client khác.
