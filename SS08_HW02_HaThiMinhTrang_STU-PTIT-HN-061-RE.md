**Nội dung Prompt gỡ lỗi:**

````
Vai trò: Bạn là Senior Java Debugger với chuyên môn sâu về Spring Boot, JPA, và xử lý ngoại lệ cơ sở dữ liệu.

Ngữ cảnh: Hệ thống SecureBank gặp lỗi khi lưu giao dịch vào cơ sở dữ liệu quan hệ. Lỗi xảy ra do vi phạm ràng buộc khóa ngoại khi userId không tồn tại trong bảng Users. Cần gỡ lỗi và tối ưu phương thức saveTransaction.

Mã nguồn gây lỗi (Java):
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
````

Stack Trace đầy đủ từ Console:

```
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
 INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
```

Yêu cầu:

1. Phân tích và giải thích chi tiết:
   - Ý nghĩa của thông báo lỗi "Referential integrity constraint violation"
   - Mã lỗi [23506-214] có ý nghĩa gì trong H2 Database
   - Tại sao lỗi xảy ra tại dòng 13 (ps.executeUpdate())
   - Root Cause: Chỉ ra nguyên nhân gốc rễ của lỗi dưới góc độ thiết kế CSDL và code

2. Tối ưu hàm saveTransaction:
   - Bổ sung phương thức kiểm tra sự tồn tại của userId trong bảng Users trước khi insert
   - Sử dụng SELECT COUNT(\*) hoặc EXISTS để kiểm tra
   - Nếu userId không tồn tại: Ném ngoại lệ tùy chỉnh UserNotFoundException
   - Nếu userId tồn tại: Thực hiện insert như bình thường
   - Sử dụng try-with-resources để quản lý PreparedStatement và ResultSet
   - Đảm bảo tất cả resource được đóng đúng cách
   - Xử lý các ngoại lệ SQLException cụ thể thay vì Exception chung

3. Các cải tiến bổ sung:
   - Thêm validation cho transactionId (không null, không rỗng)
   - Thêm validation cho amount (phải > 0)
   - Thêm logging sử dụng @Slf4j để ghi vết
   - Thêm transaction management nếu cần

4. Viết lại TransactionRepository.java hoàn chỉnh với tất cả cải tiến

5. Cung cấp giải thích từng thay đổi và lý do tại sao cách tiếp cận này an toàn hơn.

Yêu cầu đầu ra: Bắt đầu với phần giải nghĩa stack trace, sau đó đưa ra mã nguồn đã sửa hoàn chỉnh.

```

---

**Minh chứng chạy thực tế - Nội dung text log phản hồi của AI:**

```

[AI Response]

## 1. Phân tích và giải nghĩa Stack Trace

### Ý nghĩa của thông báo lỗi:

"Referential integrity constraint violation" nghĩa là câu lệnh INSERT vi phạm ràng buộc toàn vẹn tham chiếu (Foreign Key). Cụ thể, bảng TRANSACTIONS có khóa ngoại USER_ID tham chiếu đến cột ID của bảng USERS. Khi cố gắng chèn userId=99 vào TRANSACTIONS, H2 Database kiểm tra và thấy không tồn tại user nào có ID=99 trong bảng USERS, do đó từ chối thao tác.

### Mã lỗi [23506-214] trong H2 Database:

- **23506**: Mã lỗi chuẩn SQLState cho vi phạm ràng buộc khóa ngoại (Foreign Key Violation)
- **214**: Phiên bản cụ thể của H2 Database (H2 version 2.1.214)

### Tại sao lỗi xảy ra tại dòng 13 (ps.executeUpdate()):

Lỗi chỉ được phát hiện khi câu lệnh SQL thực sự được thực thi trên cơ sở dữ liệu. Phương thức ps.executeUpdate() gửi câu lệnh INSERT tới H2 Database, và tại thời điểm này H2 mới kiểm tra ràng buộc khóa ngoại và ném ngoại lệ.

### Root Cause (Nguyên nhân gốc rễ):

1. **Thiếu kiểm tra tiền điều kiện**: Code không kiểm tra xem userId có tồn tại trước khi insert
2. **Vi phạm nguyên tắc "Fail Fast"**: Hệ thống để lỗi xảy ra ở tầng CSDL thay vì bắt sớm ở tầng ứng dụng
3. **Thiếu validation**: Không kiểm tra transactionId và amount trước khi thực thi
4. **Xử lý ngoại lệ kém**: Sử dụng Exception chung thay vì ngoại lệ cụ thể
5. **Quản lý resource không an toàn**: Không đóng PreparedStatement, có thể gây rò rỉ kết nối

## 2. Mã nguồn TransactionRepository đã sửa hoàn chỉnh

### UserNotFoundException.java (Ngoại lệ tùy chỉnh)

```java
package com.securebank.exception;

public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }

    public UserNotFoundException(String message, Throwable cause) {
        super(message, cause);
    }

    public UserNotFoundException(Long userId) {
        super(String.format("User with ID %d not found in database", userId));
    }
}
```

### TransactionRepository.java (Đã sửa và tối ưu)

```java
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;
import lombok.extern.slf4j.Slf4j;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

@Slf4j
public class TransactionRepository {

    private final Connection connection;

    // Constructor injection
    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Lưu giao dịch vào cơ sở dữ liệu
     * @param transactionId Mã giao dịch (không null, không rỗng)
     * @param userId ID người dùng (phải tồn tại trong bảng USERS)
     * @param amount Số tiền (phải > 0)
     * @throws UserNotFoundException Nếu userId không tồn tại
     * @throws IllegalArgumentException Nếu tham số đầu vào không hợp lệ
     * @throws SQLException Nếu có lỗi cơ sở dữ liệu
     */
    public void saveTransaction(String transactionId, Long userId, double amount)
            throws UserNotFoundException, IllegalArgumentException, SQLException {

        log.info("Saving transaction: id={}, userId={}, amount={}",
                 transactionId, userId, amount);

        // 1. Validate input parameters
        validateInput(transactionId, userId, amount);

        // 2. Kiểm tra userId tồn tại trong database
        if (!userExists(userId)) {
            log.error("User with ID {} not found", userId);
            throw new UserNotFoundException(userId);
        }

        // 3. Thực hiện INSERT nếu user tồn tại
        insertTransaction(transactionId, userId, amount);

        log.info("Transaction saved successfully: {}", transactionId);
    }

    /**
     * Kiểm tra tham số đầu vào
     */
    private void validateInput(String transactionId, Long userId, double amount) {
        if (transactionId == null || transactionId.trim().isEmpty()) {
            throw new IllegalArgumentException("Transaction ID cannot be null or empty");
        }

        if (userId == null || userId <= 0) {
            throw new IllegalArgumentException("User ID must be a positive number");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }
    }

    /**
     * Kiểm tra sự tồn tại của user trong cơ sở dữ liệu
     * Sử dụng SELECT COUNT(*) để kiểm tra hiệu quả
     */
    private boolean userExists(Long userId) throws SQLException {
        String checkSql = "SELECT COUNT(*) FROM users WHERE id = ?";

        try (PreparedStatement checkStmt = connection.prepareStatement(checkSql)) {
            checkStmt.setLong(1, userId);

            try (ResultSet rs = checkStmt.executeQuery()) {
                if (rs.next()) {
                    long count = rs.getLong(1);
                    log.debug("User with ID {} exists: {}", userId, count > 0);
                    return count > 0;
                }
                return false;
            }
        } catch (SQLException e) {
            log.error("Failed to check user existence for ID: {}", userId, e);
            throw e;
        }
    }

    /**
     * Thực hiện insert transaction
     * Sử dụng try-with-resources để tự động đóng PreparedStatement
     */
    private void insertTransaction(String transactionId, Long userId, double amount)
            throws SQLException {

        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps = connection.prepareStatement(insertSql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            int rowsAffected = ps.executeUpdate();

            if (rowsAffected != 1) {
                log.warn("Expected 1 row inserted, but got {}", rowsAffected);
                throw new SQLException("Failed to insert transaction: " + rowsAffected + " rows affected");
            }
        } catch (SQLException e) {
            log.error("SQL error while inserting transaction: {}", e.getMessage());
            throw e;
        }
    }
}
```

## 3. Giải thích các cải tiến và lý do an toàn hơn

| Thay đổi                             | Lý do an toàn                                                              |
| ------------------------------------ | -------------------------------------------------------------------------- |
| **Kiểm tra userExists trước insert** | Ngăn lỗi vi phạm khóa ngoại từ tầng CSDL, kiểm soát lỗi sớm hơn            |
| **Sử dụng try-with-resources**       | Đảm bảo PreparedStatement và ResultSet luôn được đóng, tránh rò rỉ kết nối |
| **Ném UserNotFoundException**        | Cung cấp lỗi có nghĩa rõ ràng cho developer, thay vì lỗi CSDL khó hiểu     |
| **Validate tham số đầu vào**         | Ngăn dữ liệu xấu vào database ngay từ tầng ứng dụng                        |
| **Logging chi tiết**                 | Ghi vết đầy đủ để debug khi có sự cố                                       |
| **Sử dụng SQLException cụ thể**      | Bắt và xử lý đúng loại ngoại lệ, tránh bắt Exception chung                 |
| **Kiểm tra rowsAffected**            | Xác minh INSERT thành công, phát hiện lỗi bất thường                       |
| **Sử dụng Connection injection**     | Dễ dàng test với mock connection, tuân thủ Dependency Injection            |

## 4. So sánh với code gốc

**Code gốc:**

- Không kiểm tra userId tồn tại → Lỗi vi phạm khóa ngoại
- Không đóng PreparedStatement → Rò rỉ resource
- Không validate input → Có thể insert dữ liệu xấu
- Bắt Exception chung → Khó xác định nguyên nhân lỗi
- Không logging → Khó debug

**Code mới:**

- Kiểm tra userId trước khi insert → Không còn lỗi khóa ngoại
- Tự động đóng resource → Không rò rỉ kết nối
- Validate đầy đủ → Dữ liệu sạch trước khi vào DB
- Ném UserNotFoundException → Lỗi rõ ràng, dễ xử lý
- Logging đầy đủ → Dễ dàng theo dõi và debug

## 5. Ví dụ sử dụng

```java
public class Main {
    public static void main(String[] args) {
        try {
            Connection conn = DriverManager.getConnection("jdbc:h2:mem:testdb", "sa", "");
            TransactionRepository repository = new TransactionRepository(conn);

            // Case 1: User tồn tại - Thành công
            repository.saveTransaction("TXN001", 1L, 1500.50);

            // Case 2: User không tồn tại - Ném UserNotFoundException
            repository.saveTransaction("TXN002", 99L, 2000.00);

        } catch (UserNotFoundException e) {
            System.err.println("User không tồn tại: " + e.getMessage());
        } catch (IllegalArgumentException e) {
            System.err.println("Dữ liệu không hợp lệ: " + e.getMessage());
        } catch (SQLException e) {
            System.err.println("Lỗi cơ sở dữ liệu: " + e.getMessage());
        }
    }
}
```

```

```
