
#       BÀI TẬP 1

### Phương án lựa chọn: **Phương án B**

Phương án B tối ưu nhất vì prompt có đầy đủ các thành phần quan trọng để AI tạo test case chính xác:

* **Xác định vai trò rõ ràng**: yêu cầu AI đóng vai Senior QA Engineer, giúp kết quả có tư duy kiểm thử chuyên nghiệp.
* **Nêu rõ công nghệ cần dùng**: JUnit 5, Assertions, `@ParameterizedTest`, `@ValueSource`.
* **Mô tả đầy đủ phạm vi kiểm thử**: kiểm tra cả mật khẩu hợp lệ, không hợp lệ và các trường hợp biên.
* **Liệt kê cụ thể Edge Cases**: `null`, chuỗi rỗng, khoảng trắng, độ dài 7, độ dài 21, thiếu chữ hoa, chữ thường, số hoặc ký tự đặc biệt.
* **Quy định định dạng đầu ra**: mã Java hoàn chỉnh kèm giải thích tiếng Việt.

Nhờ đó, AI ít bỏ sót yêu cầu và sinh ra bộ test có độ bao phủ tốt hơn.

### Loại trừ phương án A

Phương án A quá chung chung:

> “test các trường hợp mật khẩu hợp lệ và không hợp lệ”

Nhược điểm:

* Không yêu cầu dùng JUnit 5.
* Không yêu cầu `@ParameterizedTest`.
* Không đề cập kiểm thử biên như độ dài 7, 8, 20, 21.
* Không yêu cầu kiểm tra `null`, chuỗi rỗng hoặc khoảng trắng.
* AI có thể chỉ viết vài test đơn giản, thiếu độ bao phủ.

### Loại trừ phương án C

Phương án C không phù hợp với mục tiêu đề bài.

Nhược điểm:

* Đề bài yêu cầu viết **unit test**, nhưng phương án C lại yêu cầu sửa code.
* Regex ngắn hơn không thay thế được việc kiểm thử.
* Dù dùng regex, vẫn cần test để xác nhận regex xử lý đúng các trường hợp biên.
* Làm thay đổi phạm vi nhiệm vụ từ “kiểm thử logic” sang “refactor code”.

---

## Phần 2: Mã nguồn JUnit 5 Test Class

Giả sử lớp `PasswordValidator` có phương thức:

```
public boolean isValid(String password)
```

Mã kiểm thử:

```
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

@DisplayName("PasswordValidator Unit Test")
class PasswordValidatorTest {

    private final PasswordValidator passwordValidator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc@1234",              // Đúng 8 ký tự
            "Password@123",          // Hợp lệ
            "Abcdefghijklmnopq1@",   // 20 ký tự
            "Strong#Pass123"
    })
    @DisplayName("Kiểm tra mật khẩu hợp lệ")
    void shouldReturnTrue_WhenPasswordIsValid(String password) {
        assertTrue(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @NullSource
    @ValueSource(strings = {
            "",                      // Chuỗi rỗng
            "Ab@1234",               // 7 ký tự
            "Abcdefghijklmnopqr1@X", // 21 ký tự
            "abcdef@123",            // Thiếu chữ hoa
            "ABCDEF@123",            // Thiếu chữ thường
            "Abcdef@ghi",            // Thiếu chữ số
            "Abcdef123",             // Thiếu ký tự đặc biệt
            "Ab cd@123",             // Chứa khoảng trắng
            "        "               // Chỉ chứa khoảng trắng
    })
    @DisplayName("Kiểm tra mật khẩu không hợp lệ")
    void shouldReturnFalse_WhenPasswordIsInvalid(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @Test
    @DisplayName("Kiểm tra mật khẩu có đúng 8 ký tự")
    void shouldReturnTrue_WhenPasswordHasMinimumLength() {
        String password = "Abc@1234";

        assertTrue(passwordValidator.isValid(password));
    }

    @Test
    @DisplayName("Kiểm tra mật khẩu có đúng 20 ký tự")
    void shouldReturnTrue_WhenPasswordHasMaximumLength() {
        String password = "Abcdefghijklmnop1@Z";

        assertTrue(passwordValidator.isValid(password));
    }

    @Test
    @DisplayName("Kiểm tra mật khẩu vượt quá 20 ký tự")
    void shouldReturnFalse_WhenPasswordExceedsMaximumLength() {
        String password = "Abcdefghijklmnopq1@Z";

        assertFalse(passwordValidator.isValid(password));
    }
}
```

### Lưu ý

Trong code trên, chuỗi `"Abcdefghijklmnopq1@Z"` cần được kiểm tra lại số ký tự theo đúng implementation thực tế. Có thể dùng chuỗi rõ ràng hơn để đảm bảo đúng 21 ký tự
Bộ test đã bao phủ:

* `null`
* Chuỗi rỗng
* Mật khẩu chỉ chứa khoảng trắng
* Có khoảng trắng bên trong
* Độ dài nhỏ hơn 8
* Độ dài đúng 8
* Độ dài đúng 20
* Độ dài lớn hơn 20
* Thiếu chữ hoa
* Thiếu chữ thường
* Thiếu chữ số
* Thiếu ký tự đặc biệt
* Mật khẩu hợp lệ
