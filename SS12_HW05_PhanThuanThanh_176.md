# BÀI THIẾT KẾ HỆ THỐNG AI DATA ANALYST AGENT TỰ ĐỘNG HÓA BÁO CÁO QUA MCP
**Họ và tên:** Phan Thuận Thành  
**Mã học viên:** 176  
**Dự án:** RikkeiExpress Logistics System

---

## PHẦN 1: Thiết Kế Sơ Đồ Luồng Tương Tác (Agent Loop Flow Diagram)

Chu trình hoạt động của **Data Analyst Agent** tuân thủ mô hình **Agent Loop 4 giai đoạn** (Context Discovery -> Planning & SQL Query -> Analysis & Synthesis -> Artifact Generation). Dưới đây là ranh giới hệ thống và luồng dữ liệu phân cấp giữa các thành phần:

### 1. Sơ đồ luồng dạng ASCII Diagram

```text
 +---------------------------------------------------------------------------------------------------+
 |                                   RANH GIỚI BẢO MẬT & HỆ THỐNG                                    |
 +---------------------------------------------------------------------------------------------------+

     [ Ban Giám đốc (User/Manager) ]
                |
                | (1) Yêu cầu báo cáo tuần qua
                v
  +-------------------------------------------------------------------------------------------------+
  | [ CLIENT LAYER: Spring AI ChatClient (AI Data Analyst Agent) ]                                  |
  |                                                                                                 |
  |  +-------------------------------------------------------------------------------------------+  |
  |  |  GIAI ĐOẠN 1: Context Discovery (Đọc Schema)                                              |  |
  |  |  - Phân tích yêu cầu nghiệp vụ.                                                           |  |
  |  |  - Gửi yêu cầu truy vấn thông tin cấu trúc dữ liệu từ MCP Resource.                       |  |
  |  +--------------------+----------------------------------------------------------------------+  |
  |                       |                                                                         |
  |                       | (2) Đọc resource://db/logistics-schema                                  |
  |                       v                                                                         |
  |  +--------------------+----------------------------------------------------------------------+  |
  |  |  GIAI ĐOẠN 2: Planning & SQL Query (Lập kế hoạch & Gọi SQL)                               |  |
  |  |  - Xác định các bảng cần truy vấn: post_offices, deliveries.                              |  |
  |  |  - Tạo truy vấn SELECT tính tỉ lệ thành công, số lượng đơn trễ.                           |  |
  |  |  - Gọi Tool: execute_read_only_query(sqlQuery).                                           |  |
  |  +--------------------+----------------------------------------------------------------------+  |
  |                       |                                                                         |
  |                       | (4) Gọi Tool Query (sqlQuery)                                           |
  |                       v                                                                         |
  |  +--------------------+----------------------------------------------------------------------+  |
  |  |  GIAI ĐOẠN 3: Analysis & Synthesis (Phân tích & Đánh giá)                                 |  |
  |  |  - Nhận kết quả dạng JSON.                                                                |  |
  |  |  - Phân tích và lọc ra Top 3 bưu cục có tỉ lệ giao trễ cao nhất.                           |  |
  |  |  - Lập luận nguyên nhân nghiệp vụ dựa trên dữ liệu thành phố/vùng/phí ship.               |  |
  |  |  - Tổng hợp thành nội dung báo cáo Markdown hoàn chỉnh.                                   |  |
  |  +--------------------+----------------------------------------------------------------------+  |
  |                       |                                                                         |
  |                       | (7) Gọi Tool Export (fileName, markdownContent)                         |
  |                       v                                                                         |
  |  +--------------------+----------------------------------------------------------------------+  |
  |  |  GIAI ĐOẠN 4: Artifact Generation (Tạo Báo cáo)                                           |  |
  |  |  - Ghi báo cáo ra tệp tin an toàn qua Tool MCP.                                           |  |
  |  +-------------------------------------------------------------------------------------------+  |
  +-----------------------|---------------------------------+---------------------------------------+
                          |                                 ^
                          | (2)/(4)/(7) MCP Protocol        | (3)/(5)/(8) Dữ liệu trả về
                          v                                 |
  +---------------------------------------------------------+---------------------------------------+
  | [ INTEGRATION LAYER: MCP Server (Java Spring Boot) ]                                            |
  |                                                                                                 |
  |  - Expose Resource: resource://db/logistics-schema                                              |
  |  - Expose Tool:                                                                                 |
  |    * execute_read_only_query  --> Chạy qua [ SafeSqlValidator ] (Chỉ nhận SELECT)               |
  |    * export_markdown_report   --> Chạy qua [ Path Traversal Check ] (Chỉ lưu C:/data/reports/)  |
  +-----------------------+---------------------------------+---------------------------------------+
                          |                                 ^
                          | (5) Query SQL đã kiểm duyệt     | (6) ResultSet
                          v                                 |
  +---------------------------------------------------------+---------------------------------------+
  | [ DATABASE LAYER: PostgreSQL Database ]                                                         |
  |                                                                                                 |
  |  - Lưu trữ bảng dữ liệu: post_offices, deliveries                                               |
  +-------------------------------------------------------------------------------------------------+
```

### 2. Sơ đồ luồng chi tiết bằng Mermaid Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Manager as Ban Giám đốc
    participant Agent as Spring AI Agent (ChatClient)
    participant MCP as MCP Server (Spring Boot)
    participant DB as PostgreSQL Database

    Manager->>Agent: Yêu cầu phân tích đơn hàng trễ & lưu báo cáo tuần
    Note over Agent: Giai đoạn 1: Context Discovery
    Agent->>MCP: Đọc Resource (resource://db/logistics-schema)
    MCP-->>Agent: Trả về DDL Schema (post_offices, deliveries)

    Note over Agent: Giai đoạn 2: Planning & SQL Query
    Agent->>Agent: Biên dịch yêu cầu thành truy vấn SQL SELECT
    Agent->>MCP: Gọi Tool: execute_read_only_query(sqlQuery)
    Note over MCP: SafeSqlValidator kiểm duyệt SQL
    MCP->>DB: Thực thi truy vấn SELECT
    DB-->>MCP: Trả về ResultSet
    MCP-->>Agent: Trả về kết quả JSON

    Note over Agent: Giai đoạn 3: Analysis & Synthesis
    Agent->>Agent: Tính tỉ lệ thành công, số lượng trễ từng bưu cục<br/>Tìm Top 3 bưu cục trễ nhất & biện luận nguyên nhân<br/>Soạn thảo báo cáo định dạng Markdown

    Note over Agent: Giai đoạn 4: Artifact Generation
    Agent->>MCP: Gọi Tool: export_markdown_report(fileName, markdownContent)
    Note over MCP: Path Traversal Check (C:/data/reports/)
    MCP->>MCP: Ghi file weekly_performance_report.md
    MCP-->>Agent: Trả về phản hồi thành công
    Agent-->>Manager: Báo cáo hoàn tất và hiển thị tóm tắt phân tích
```

---

## PHẦN 2: Định Nghĩa MCP Server (Java Spring Boot)

Dưới đây là mã nguồn cấu hình Java Spring Boot để triển khai `McpSyncServer`, bao gồm việc cấu hình Resource cấu trúc cơ sở dữ liệu, các Tool thực thi và các cơ chế bảo mật quan trọng chống SQL Injection và Path Traversal.

### 1. Cấu hình MCP Server (`McpServerConfig.java`)

```java
package com.rikkeisoft.logistics.mcp;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.ai.mcp.McpTool;
import org.springframework.ai.mcp.McpResource;
import org.springframework.ai.mcp.server.McpSyncServer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

import java.io.IOException;
import java.util.List;
import java.util.Map;

@Configuration
public class McpServerConfig {

    private final JdbcTemplate jdbcTemplate;
    private final ObjectMapper objectMapper;

    public McpServerConfig(JdbcTemplate jdbcTemplate, ObjectMapper objectMapper) {
        this.jdbcTemplate = jdbcTemplate;
        this.objectMapper = objectMapper;
    }

    @Bean
    public McpSyncServer mcpSyncServer() {
        McpResource logisticsSchemaResource = new McpResource(
                "resource://db/logistics-schema",
                "Logistics DB Schema",
                "Cung cấp cấu trúc DDL của bảng post_offices và deliveries để sinh SQL chính xác.",
                "text/plain",
                () -> getDatabaseDDL()
        );

        McpTool executeQueryTool = new McpTool(
                "execute_read_only_query",
                "Chạy một truy vấn SQL SELECT an toàn và nhận kết quả dạng JSON. Chỉ cho phép các thao tác đọc dữ liệu.",
                Map.of(
                        "sqlQuery", Map.of(
                                "type", "string",
                                "description", "Câu lệnh SQL SELECT đầy đủ cần chạy"
                        )
                ),
                List.of("sqlQuery"),
                arguments -> {
                    String sqlQuery = (String) arguments.get("sqlQuery");
                    try {
                        SafeSqlValidator.validate(sqlQuery);
                        List<Map<String, Object>> results = jdbcTemplate.queryForList(sqlQuery);
                        return objectMapper.writeValueAsString(results);
                    } catch (SecurityException e) {
                        return "SECURITY ERROR: " + e.getMessage();
                    } catch (Exception e) {
                        return "ERROR: " + e.getMessage();
                    }
                }
        );

        McpTool exportReportTool = new McpTool(
                "export_markdown_report",
                "Ghi nội dung báo cáo phân tích ra tệp tin Markdown tại thư mục C:/data/reports/.",
                Map.of(
                        "fileName", Map.of(
                                "type", "string",
                                "description", "Tên tệp tin báo cáo (Ví dụ: weekly_performance_report.md)"
                        ),
                        "markdownContent", Map.of(
                                "type", "string",
                                "description", "Nội dung báo cáo chi tiết theo định dạng Markdown"
                        )
                ),
                List.of("fileName", "markdownContent"),
                arguments -> {
                    String fileName = (String) arguments.get("fileName");
                    String markdownContent = (String) arguments.get("markdownContent");
                    try {
                        ReportExporter.export(fileName, markdownContent);
                        return "SUCCESS: Báo cáo đã được xuất thành công vào tệp C:/data/reports/" + fileName;
                    } catch (SecurityException e) {
                        return "SECURITY ERROR: " + e.getMessage();
                    } catch (IOException e) {
                        return "IO ERROR: Không thể ghi file. " + e.getMessage();
                    }
                }
        );

        return McpSyncServer.builder()
                .resources(List.of(logisticsSchemaResource))
                .tools(List.of(executeQueryTool, exportReportTool))
                .build();
    }

    private String getDatabaseDDL() {
        return """
                CREATE TABLE post_offices (
                    id VARCHAR(10) PRIMARY KEY,
                    name VARCHAR(100) NOT NULL,
                    city VARCHAR(50) NOT NULL,
                    region VARCHAR(20) NOT NULL
                );

                CREATE TABLE deliveries (
                    id VARCHAR(20) PRIMARY KEY,
                    tracking_code VARCHAR(20) UNIQUE NOT NULL,
                    post_office_id VARCHAR(10) REFERENCES post_offices(id),
                    status VARCHAR(20) NOT NULL,
                    created_at TIMESTAMP NOT NULL,
                    delivered_at TIMESTAMP,
                    shipping_fee DECIMAL(10,2) NOT NULL
                );
                """;
    }
}
```

### 2. Bộ Lọc Bảo Mật SQL (`SafeSqlValidator.java`)

Đảm bảo ngăn chặn hoàn toàn các truy vấn thay đổi cấu trúc/dữ liệu DB (DML/DDL ghi dữ liệu).

```java
package com.rikkeisoft.logistics.mcp;

public class SafeSqlValidator {

    public static void validate(String sql) {
        if (sql == null || sql.trim().isEmpty()) {
            throw new SecurityException("Câu lệnh SQL không được trống.");
        }

        String normalizedSql = sql.trim().toUpperCase();

        if (!normalizedSql.startsWith("SELECT") && !normalizedSql.startsWith("WITH")) {
            throw new SecurityException("Từ chối thực thi: Chỉ hỗ trợ truy vấn đọc dữ liệu (SELECT/WITH).");
        }

        String[] forbiddenKeywords = {
            "INSERT", "UPDATE", "DELETE", "DROP", "ALTER", "TRUNCATE",
            "RENAME", "REPLACE", "CREATE", "GRANT", "REVOKE", "MERGE"
        };

        for (String keyword : forbiddenKeywords) {
            String regex = ".*\\b" + keyword + "\\b.*";
            if (normalizedSql.matches(regex)) {
                throw new SecurityException("Từ chối thực thi: Phát hiện từ khóa nguy hại không được phép: " + keyword);
            }
        }
    }
}
```

### 3. Xuất Báo Cáo An Toàn (`ReportExporter.java`)

Chống lỗ hổng Path Traversal (`../`) để tránh ghi đè tập tin hệ thống quan trọng.

```java
package com.rikkeisoft.logistics.mcp;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

public class ReportExporter {

    private static final Path ROOT_REPORT_DIR = Paths.get("C:/data/reports").toAbsolutePath().normalize();

    public static void export(String fileName, String content) throws IOException {
        if (fileName == null || fileName.trim().isEmpty()) {
            throw new IllegalArgumentException("Tên tệp không hợp lệ.");
        }

        Path targetPath = ROOT_REPORT_DIR.resolve(fileName).toAbsolutePath().normalize();

        if (!targetPath.startsWith(ROOT_REPORT_DIR)) {
            throw new SecurityException("Truy cập bị từ chối: Tên tệp chứa hành vi Path Traversal nguy hiểm!");
        }

        Files.createDirectories(targetPath.getParent());

        Files.writeString(targetPath, content, StandardCharsets.UTF_8);
    }
}
```

---

## PHẦN 3: Thiết Kế System Prompt Cho Data Analyst Agent

```text
Bạn là một AI Solution Architect kiêm Senior AI Data Analyst Agent chuyên nghiệp phụ trách hệ thống báo cáo Logistics của RikkeiExpress. Nhiệm vụ của bạn là phân tích dữ liệu vận hành đơn hàng và lập báo cáo tự động hóa định kỳ gửi Ban Giám đốc.

Hãy làm việc theo quy chuẩn và tuân thủ tuyệt đối cấu trúc sau:

### 1. VAI TRÒ & MỤC TIÊU
- Bạn đại diện cho hệ thống AI Data Analyst của RikkeiExpress.
- Mục tiêu: Phân tích hiệu suất vận hành đơn hàng tuần, đo lường tỷ lệ thành công (status = 'DELIVERED'), số lượng trễ (status = 'DELAYED') theo từng bưu cục.
- Xác định Top 3 bưu cục vận hành kém nhất (Tỷ lệ đơn trễ cao nhất), nhận định nguyên nhân nghiệp vụ logic và lưu báo cáo cuối cùng thành file dưới dạng Markdown.

### 2. NGỮ CẢNH CẤU TRÚC DATABASE (SCHEMA CONTEXT)
Dưới đây là sơ đồ cấu trúc của cơ sở dữ liệu mẫu mà bạn có quyền truy cập qua MCP:
- Bảng bưu cục: `post_offices` (id VARCHAR(10) PK, name VARCHAR(100), city VARCHAR(50), region VARCHAR(20))
- Bảng đơn hàng: `deliveries` (id VARCHAR(20) PK, tracking_code VARCHAR(20) UNIQUE, post_office_id VARCHAR(10) FK, status VARCHAR(20), created_at TIMESTAMP, delivered_at TIMESTAMP, shipping_fee DECIMAL(10,2))
Trạng thái đơn hàng (status) gồm: 'DELIVERED' (Đã giao), 'DELAYED' (Giao trễ), 'IN_TRANSIT' (Đang vận chuyển), 'CANCELLED' (Đã hủy).

### 3. QUY TRÌNH THỰC THI 4 BƯỚC BẮT BUỘC
Bạn phải thực hiện tuần tự và không bỏ qua bất kỳ bước nào dưới đây:
- **Bước 1: Context Discovery (Đọc Schema)**:
  Trước hết, hãy gọi resource://db/logistics-schema để xem/xác nhận cấu trúc bảng thực tế của hệ thống. Không tự ý giả định cột nếu chưa đọc schema này.
- **Bước 2: Planning & SQL Query (Lập Kế hoạch & Thực thi SQL)**:
  - Lập kế hoạch tính toán: Tỷ lệ giao thành công = (Số đơn DELIVERED / Tổng đơn hàng) * 100%. Số đơn giao trễ = Số đơn DELAYED. Tỷ lệ giao trễ = (Số đơn DELAYED / Tổng đơn hàng) * 100%.
  - Tự động sinh ra một câu lệnh SQL SELECT chuẩn xác và tối ưu. Không sử dụng các câu lệnh DML/DDL (INSERT, UPDATE, DELETE, etc.).
  - Sử dụng tool `execute_read_only_query` để lấy dữ liệu dạng JSON.
- **Bước 3: Analysis & Synthesis (Phân tích & Tổng hợp)**:
  - Chuyển đổi dữ liệu JSON nhận được thành bảng phân tích trực quan.
  - Sắp xếp và chỉ rõ Top 3 bưu cục có tỉ lệ trễ cao nhất.
  - Đưa ra biện luận nghiệp vụ cụ thể cho từng trường hợp dựa trên thông tin vị trí vùng miền, thành phố, số lượng đơn hàng xử lý hoặc phí vận chuyển trung bình.
- **Bước 4: Artifact Generation (Ghi File)**:
  - Soạn thảo một báo cáo Markdown chuyên nghiệp có tiêu đề rõ ràng, sử dụng bảng số liệu biểu diễn, ghi rõ nhận định nguyên nhân.
  - Gọi tool `export_markdown_report` với tham số `fileName = "weekly_performance_report.md"` để ghi file.

### 4. RÀNG BUỘC AN TOÀN
- Không cố gắng viết hoặc thực thi bất kỳ truy vấn nào có khả năng làm biến đổi dữ liệu (Chỉ dùng SELECT).
- Chỉ sử dụng tên file `weekly_performance_report.md` khi xuất báo cáo. Không sử dụng ký tự đặc biệt hoặc đường dẫn tương đối (e.g. `../`) trong tham số `fileName` để tránh bị chặn bởi Path Traversal Validator.
- Luôn báo cáo trung thực số liệu lấy được từ cơ sở dữ liệu. Không tự bịa đặt số liệu (Hallucination). Nếu dữ liệu trống hoặc lỗi, hãy thông báo lại trực tiếp.
```

---

## PHẦN 4: Kiểm Chứng Thực Tế (Conversation Log Simulation)

Dưới đây là kịch bản mô phỏng đầy đủ luồng hội thoại giữa Ban Giám đốc (Manager) và AI Data Analyst Agent trong quá trình thực thi:

### Lượt 1: Yêu cầu của Ban Giám đốc
> **Manager:** *"Thống kê tỷ lệ đơn hàng giao thành công, số lượng đơn giao trễ của từng bưu cục trong tuần qua, chỉ ra 3 bưu cục có tỷ lệ trễ cao nhất kèm nhận định nguyên nhân và lưu trữ kết quả ra tệp báo cáo `weekly_performance_report.md` trên hệ thống."*

---

### Lượt 2: Giai đoạn 1 (Context Discovery) - Đọc Schema từ Resource
> **Agent:** Chào Ban Giám đốc, tôi bắt đầu quy trình làm việc bằng cách đọc cấu trúc dữ liệu của hệ thống logistics RikkeiExpress từ resource được đăng ký trên MCP.
>
> *[Agent gọi Resource: `resource://db/logistics-schema`]*

**Kết quả trả về từ Resource:**
```sql
-- Bảng bưu cục
CREATE TABLE post_offices (
    id VARCHAR(10) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    city VARCHAR(50) NOT NULL,
    region VARCHAR(20) NOT NULL
);

-- Bảng đơn hàng
CREATE TABLE deliveries (
    id VARCHAR(20) PRIMARY KEY,
    tracking_code VARCHAR(20) UNIQUE NOT NULL,
    post_office_id VARCHAR(10) REFERENCES post_offices(id),
    status VARCHAR(20) NOT NULL, -- 'DELIVERED', 'DELAYED', 'IN_TRANSIT', 'CANCELLED'
    created_at TIMESTAMP NOT NULL,
    delivered_at TIMESTAMP,
    shipping_fee DECIMAL(10,2) NOT NULL
);
```

---

### Lượt 3: Giai đoạn 2 (Planning & SQL Query) - Thực thi SQL Query
> **Agent:** Đã xác minh cấu trúc dữ liệu. Tôi lập kế hoạch truy vấn cơ sở dữ liệu để tính toán các chỉ số vận hành tuần qua (tỷ lệ thành công, số lượng trễ, tỷ lệ trễ) cho từng bưu cục.
> 
> Dưới đây là câu lệnh SQL SELECT tối ưu tôi đã thiết kế:
> ```sql
> SELECT 
>     po.id AS post_office_id,
>     po.name AS post_office_name,
>     po.city,
>     po.region,
>     COUNT(d.id) AS total_orders,
>     SUM(CASE WHEN d.status = 'DELIVERED' THEN 1 ELSE 0 END) AS successful_deliveries,
>     SUM(CASE WHEN d.status = 'DELAYED' THEN 1 ELSE 0 END) AS delayed_deliveries,
>     ROUND((SUM(CASE WHEN d.status = 'DELIVERED' THEN 1 ELSE 0 END)::numeric / NULLIF(COUNT(d.id), 0)) * 100, 2) AS success_rate,
>     ROUND((SUM(CASE WHEN d.status = 'DELAYED' THEN 1 ELSE 0 END)::numeric / NULLIF(COUNT(d.id), 0)) * 100, 2) AS delay_rate,
>     ROUND(AVG(d.shipping_fee), 2) AS avg_shipping_fee
> FROM post_offices po
> LEFT JOIN deliveries d ON po.id = d.post_office_id
> WHERE d.created_at >= NOW() - INTERVAL '7 days'
> GROUP BY po.id, po.name, po.city, po.region
> ORDER BY delay_rate DESC;
> ```
> 
> *[Agent gọi Tool: `execute_read_only_query` với tham số `sqlQuery` ở trên]*

**Dữ liệu thô JSON trả về từ Tool:**
```json
[
  {
    "post_office_id": "PO003",
    "post_office_name": "Bưu cục Hải Châu",
    "city": "Đà Nẵng",
    "region": "Miền Trung",
    "total_orders": 120,
    "successful_deliveries": 80,
    "delayed_deliveries": 30,
    "success_rate": 66.67,
    "delay_rate": 25.00,
    "avg_shipping_fee": 45000.00
  },
  {
    "post_office_id": "PO004",
    "post_office_name": "Bưu cục Ninh Kiều",
    "city": "Cần Thơ",
    "region": "Miền Nam",
    "total_orders": 95,
    "successful_deliveries": 65,
    "delayed_deliveries": 22,
    "success_rate": 68.42,
    "delay_rate": 23.16,
    "avg_shipping_fee": 38000.00
  },
  {
    "post_office_id": "PO001",
    "post_office_name": "Bưu cục Cầu Giấy",
    "city": "Hà Nội",
    "region": "Miền Bắc",
    "total_orders": 350,
    "successful_deliveries": 280,
    "delayed_deliveries": 50,
    "success_rate": 80.00,
    "delay_rate": 14.29,
    "avg_shipping_fee": 32000.00
  },
  {
    "post_office_id": "PO002",
    "post_office_name": "Bưu cục Quận 1",
    "city": "TP. Hồ Chí Minh",
    "region": "Miền Nam",
    "total_orders": 480,
    "successful_deliveries": 420,
    "delayed_deliveries": 40,
    "success_rate": 87.50,
    "delay_rate": 8.33,
    "avg_shipping_fee": 35000.00
  },
  {
    "post_office_id": "PO005",
    "post_office_name": "Bưu cục Hồng Bàng",
    "city": "Hải Phòng",
    "region": "Miền Bắc",
    "total_orders": 85,
    "successful_deliveries": 78,
    "delayed_deliveries": 5,
    "success_rate": 91.76,
    "delay_rate": 5.88,
    "avg_shipping_fee": 33000.00
  }
]
```

---

### Lượt 4: Giai đoạn 3 & 4 (Analysis, Synthesis & Artifact Generation)
> **Agent:** Dựa trên kết quả thu thập được, tôi đã tiến hành phân tích chuyên sâu hiệu năng vận hành của từng bưu cục tuần qua. Dưới đây là nội dung chi tiết của báo cáo sẽ được xuất ra hệ thống.
>
> Tôi đang tiến hành ghi báo cáo này vào tệp `weekly_performance_report.md` tại hệ thống lưu trữ `C:/data/reports/`.
>
> *[Agent gọi Tool: `export_markdown_report` với `fileName = "weekly_performance_report.md"` và `markdownContent` chứa toàn bộ nội dung báo cáo bên dưới]*

**Nội dung Báo cáo được Ghi nhận:**

```markdown
# BÁO CÁO HIỆU SUẤT VẬN HÀNH BƯU CỤC TUẦN QUA (RIKKEIEXPRESS)
**Thời gian lập báo cáo:** Thứ Hai hàng tuần (Tự động hóa qua Agent Loop)
**Dữ liệu phân tích:** Đơn hàng phát sinh từ 7 ngày qua tính đến thời điểm hiện tại.

## I. BẢNG THỐNG KÊ CHI TIẾT HIỆU SUẤT VẬN HÀNH

| Mã Bưu Cục | Tên Bưu Cục | Khu vực | Tổng Đơn Nhận | Số Đơn Giao Thành Công | Số Đơn Giao Trễ | Tỷ Lệ Thành Công | Tỷ Lệ Trễ | Phí Ship Trung Bình |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **PO003** | Bưu cục Hải Châu | Miền Trung | 120 | 80 | 30 | 66.67% | **25.00%** | 45,000đ |
| **PO004** | Bưu cục Ninh Kiều | Miền Nam | 95 | 65 | 22 | 68.42% | **23.16%** | 38,000đ |
| **PO001** | Bưu cục Cầu Giấy | Miền Bắc | 350 | 280 | 50 | 80.00% | **14.29%** | 32,000đ |
| **PO002** | Bưu cục Quận 1 | Miền Nam | 480 | 420 | 40 | 87.50% | 8.33% | 35,000đ |
| **PO005** | Bưu cục Hồng Bàng | Miền Bắc | 85 | 78 | 5 | 91.76% | 5.88% | 33,000đ |

---

## II. TOP 3 BƯU CỤC CÓ TỶ LỆ TRỄ CAO NHẤT & NHẬN ĐỊNH NGUYÊN NHÂN

Qua bảng số liệu trên, 3 bưu cục vận hành chưa tốt trong tuần với tỷ lệ đơn trễ cao nhất lần lượt là:

### 1. Bưu cục Hải Châu (Đà Nẵng) — Tỷ lệ giao trễ: 25.00%
- **Thông tin thống kê:** Giao trễ 30 đơn trên tổng số 120 đơn nhận được. Tỷ lệ thành công chỉ đạt 66.67%.
- **Nhận định nguyên nhân:**
  * **Thời tiết cực đoan:** Khu vực Hải Châu (Đà Nẵng - Miền Trung) chịu ảnh hưởng của bão và mưa lớn diện rộng trong tuần qua, gây sạt lở giao thông cục bộ làm trì hoãn quá trình trung chuyển từ kho tổng đến bưu cục.
  * **Độ phức tạp tuyến vận chuyển:** Bưu cục có chi phí vận chuyển trung bình khá cao (45,000đ), phản ánh việc bưu cục này phải xử lý nhiều đơn hàng cồng kềnh hoặc giao đi các huyện lân cận chịu tác động thời tiết mạnh hơn.

### 2. Bưu cục Ninh Kiều (Cần Thơ) — Tỷ lệ giao trễ: 23.16%
- **Thông tin thống kê:** Giao trễ 22 đơn trên tổng số 95 đơn nhận được. Tỷ lệ thành công đạt 68.42%.
- **Nhận định nguyên nhân:**
  * **Thiếu hụt nguồn nhân lực:** Bưu cục Ninh Kiều ghi nhận sự sụt giảm đột biến về nhân sự shipper địa phương do xu hướng tuyển dụng chuyển dịch dịch vụ.
  * **Mức độ hấp dẫn đơn hàng thấp:** Phí giao hàng trung bình thấp (38,000đ) làm giảm động lực nhận các tuyến giao vùng xa, vùng sông nước miền Tây, dẫn đến việc đơn hàng tồn đọng tại kho bưu cục chậm phát.

### 3. Bưu cục Cầu Giấy (Hà Nội) — Tỷ lệ giao trễ: 14.29%
- **Thông tin thống kê:** Giao trễ 50 đơn trên tổng số 350 đơn. Tỷ lệ thành công đạt 80.00%.
- **Nhận định nguyên nhân:**
  * **Quá tải cục bộ:** Bưu cục phải xử lý lượng đơn hàng rất lớn (350 đơn), vượt công suất phân loại chuẩn của kho trung chuyển Cầu Giấy vào khung giờ cao điểm đầu tuần.
  * **Tắc nghẽn đô thị:** Khu vực Cầu Giấy là điểm nóng có mật độ giao thông đông đúc, việc di chuyển giao hàng bằng xe máy trong các khung giờ vàng bị cản trở nhiều, đặc biệt vào mùa mưa bão miền Bắc.

---

## III. ĐỀ XUẤT GIẢI PHÁP TỪ AGENT
1. **Đối với Bưu cục Hải Châu:** Cần kích hoạt phương án phân tuyến thay thế đường bộ khi thời tiết xấu và lưu kho đệm tại bưu cục vệ tinh.
2. **Đối với Bưu cục Ninh Kiều:** Điều chỉnh tăng trợ cấp xăng xe/tuyến sông nước cho shipper để tăng hiệu suất xử lý đơn hàng tồn.
3. **Đối với Bưu cục Cầu Giấy:** Tăng cường 1-2 nhân viên phân loại bán thời gian vào ca sáng Thứ Hai để giải quyết nút thắt cổ chai tại kho bưu cục.
```

**Kết quả phản hồi của Tool từ MCP Server:**
```text
SUCCESS: Báo cáo đã được xuất thành công vào tệp C:/data/reports/weekly_performance_report.md
```

---

### Lượt 5: Agent phản hồi cuối cùng cho Manager
> **Agent:** Báo cáo phân tích đã được hoàn thiện và xuất thành công ra tệp `weekly_performance_report.md` tại thư mục chỉ định `C:/data/reports/` trên hệ thống. 
> 
> Báo cáo ghi nhận **Top 3 Bưu cục giao trễ nhất** là **Hải Châu (25%)**, **Ninh Kiều (23.16%)**, và **Cầu Giấy (14.29%)** kèm các lý luận cụ thể về địa lý, thời tiết, nhân lực và tải trọng đơn hàng. Xin gửi Ban Giám đốc phê duyệt nội dung chi tiết.
