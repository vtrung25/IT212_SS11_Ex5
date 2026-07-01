# BÀI 5: XÂY DỰNG WORKFLOW TÍCH HỢP TÍNH ĐIỂM THƯỞNG (LOYALTY POINTS)

## 1. Thiết kế luồng xử lý nghiệp vụ (What & Why)

### A. Định nghĩa dữ liệu đầu vào & đầu ra (Input/Output)
*   **Dữ liệu đầu vào (Input):**
    *   `amount` (`double`): Tổng giá trị thanh toán thực tế của đơn hàng (đơn vị: VNĐ). Ràng buộc: phải lớn hơn hoặc bằng 0.
    *   `orderDate` (`LocalDateTime`): Mốc thời gian thực hiện giao dịch mua hàng. Dùng để xác định ngày giao dịch có phải là ngày cuối tuần (Thứ Bảy hoặc Chủ Nhật) hay không.
    *   `isVip` (`boolean`): Trạng thái phân hạng khách hàng VIP (`true` nếu là VIP, `false` nếu là khách Standard).
*   **Dữ liệu đầu ra (Output):**
    *   `loyaltyPoints` (`int`): Tổng số điểm thưởng tích lũy được sau khi áp dụng đầy đủ các hệ số nhân và làm tròn xuống số nguyên gần nhất (theo nguyên tắc có lợi cho doanh nghiệp và đảm bảo số điểm là số nguyên).

---

### B. Sơ đồ xử lý logic tính toán (ASCII Flowchart)

```
                    +------------------------------------+
                    | Input: amount, orderDate, isVip    |
                    +-----------------+------------------+
                                      |
                                      v
                             /-----------------\
                            /   amount < 0?     \
                           <                     >
                            \                   /
                             \-----------------/
                                /             \
                              YES              NO
                              /                 \
            +----------------v---+       +-------v---------------------+
            | Throw Exception     |       | Tính basePoints =           |
            | IllegalArgumentEx   |       |   amount / 100,000          |
            +---------------------+       +--------------+--------------+
                                                         |
                                                         v
                                              /--------------------\
                                             /  orderDate thuộc     \
                                            <   Thứ 7 / Chủ Nhật?    >
                                             \                      /
                                              \--------------------/
                                                 /              \
                                               YES               NO
                                               /                  \
                                     +--------v---------+     +----v-------------+
                                     | Nhân đôi điểm:   |     | Giữ nguyên điểm: |
                                     | points =         |     | points =         |
                                     | basePoints * 2   |     | basePoints       |
                                     +--------+---------+     +----+-------------+
                                              |                    |
                                              +---------+----------+
                                                        |
                                                        v
                                              /--------------------\
                                             /      isVip ==        \
                                            <         true?          >
                                             \                      /
                                              \--------------------/
                                                 /              \
                                               YES               NO
                                               /                  \
                                     +--------v---------+     +----v-------------+
                                     | Cộng thêm 20%:   |     | Giữ nguyên điểm: |
                                     | finalPoints =    |     | finalPoints =    |
                                     | points * 1.2     |     | points           |
                                     +--------+---------+     +----+-------------+
                                              |                    |
                                              +---------+----------+
                                                        |
                                                        v
                                           +------------v-----------+
                                           | Làm tròn xuống số nguyên|
                                           | Math.floor(finalPoints)|
                                           +------------+-----------+
                                                        |
                                                        v
                                           +------------v-----------+
                                           | Output: Điểm thưởng    |
                                           +------------------------+
```

---

## 2. Nội dung của Workflow/Mega-Prompt đã sử dụng

Dưới đây là Mega-Prompt được thiết kế cho AI đóng vai Solution Architect để thực hiện yêu cầu từ số 0:

```markdown
[ROLE]
Đóng vai một Senior Java Developer kiêm Solution Architect trong dự án E-commerce TechShop.

[OBJECTIVE]
Chuyển hóa một yêu cầu kinh doanh thô (Raw Business Requirement) về tính năng tích lũy điểm thưởng thành mã nguồn Java hoàn chỉnh, cấu trúc tốt, an toàn và có mã kiểm thử bao phủ toàn bộ các trường hợp.

[RAW REQUIREMENT]
Thiết kế tính năng "Tính điểm thưởng (Loyalty Points)" cho đợt Sale cuối tuần:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
2. Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi.
3. Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác).

[CONSTRAINTS & DESIGN SPECIFICATIONS]
1. Viết class `LoyaltyPointsCalculator`. Phương thức chính: `public int calculatePoints(double amount, LocalDateTime orderDate, boolean isVip)`.
2. Đầu vào `amount` phải lớn hơn hoặc bằng 0. Nếu `amount < 0`, ném ra ngoại lệ `IllegalArgumentException` với thông điệp rõ ràng.
3. Điểm thưởng cuối cùng phải được làm tròn xuống số nguyên gần nhất (sử dụng `Math.floor` hoặc ép kiểu `int`) nhằm đáp ứng quy chuẩn hệ thống điểm thưởng của TechShop.
4. Kiểm tra cuối tuần bằng cách kiểm tra xem ngày của `orderDate` có phải là `DayOfWeek.SATURDAY` hoặc `DayOfWeek.SUNDAY` hay không.
5. Viết Javadoc chuẩn bằng tiếng Việt cho lớp và phương thức.
6. Viết mã kiểm thử `LoyaltyPointsCalculatorTest` bằng JUnit 5 bao phủ các trường hợp:
   - Ngày thường, khách thường.
   - Ngày thường, khách VIP.
   - Cuối tuần, khách thường.
   - Cuối tuần, khách VIP.
   - Giá trị biên: Đơn hàng âm (Exception), đơn hàng nhỏ hơn 100.000 VNĐ (trả về 0 điểm), đơn hàng tròn trịa và lẻ số.

[FORMAT]
Trả về mã nguồn Java cho cả 2 tệp tin:
1. `LoyaltyPointsCalculator.java` đặt trong code block `java`.
2. `LoyaltyPointsCalculatorTest.java` đặt trong code block `java`.
Không giải thích dông dài, chỉ trả về code và các comment cần thiết.
```

---

## 3. Nhật ký cuộc hội thoại thực tế (Text Log) chứng minh code hoạt động đúng

Dưới đây là phần ghi chép toàn bộ văn bản cuộc hội thoại thực tế với AI:

**User:**
*(Gửi nội dung Mega-Prompt ở trên)*

**Antigravity:**

```java
// File: LoyaltyPointsCalculator.java
package com.techshop.loyalty;

import java.time.DayOfWeek;
import java.time.LocalDateTime;

/**
 * Lớp chịu trách nhiệm tính toán điểm thưởng (Loyalty Points) cho khách hàng
 * dựa trên các quy tắc nghiệp vụ của chiến dịch khuyến mãi TechShop.
 */
public class LoyaltyPointsCalculator {

    private static final double RATE_PER_POINT = 100000.0; // 100,000 VNĐ đổi lấy 1 điểm
    private static final double VIP_BONUS_MULTIPLIER = 1.2; // VIP được cộng thêm 20%
    private static final double WEEKEND_MULTIPLIER = 2.0;    // Cuối tuần nhân đôi điểm

    /**
     * Tính toán tổng điểm thưởng tích lũy được từ giá trị đơn hàng.
     *
     * <p>Quy trình tính toán:</p>
     * 1. Kiểm tra tính hợp lệ của số tiền đơn hàng (amount >= 0).
     * 2. Tính điểm thưởng cơ bản (basePoints = amount / 100,000).
     * 3. Nếu ngày đặt hàng rơi vào Thứ 7 hoặc Chủ Nhật, nhân đôi điểm cơ bản.
     * 4. Nếu khách hàng thuộc hạng VIP, cộng thêm 20% vào số điểm sau khi đã tính ưu đãi cuối tuần.
     * 5. Làm tròn xuống kết quả cuối cùng để lấy số điểm tích lũy nguyên.
     *
     * @param amount    Tổng số tiền thanh toán thực tế của đơn hàng (VNĐ).
     * @param orderDate Mốc thời gian đặt hàng thực tế của khách hàng.
     * @param isVip     Trạng thái hạng thành viên của khách hàng (true: VIP, false: Standard).
     * @return Tổng số điểm tích lũy được làm tròn xuống dưới dạng số nguyên (int).
     * @throws IllegalArgumentException Nếu số tiền đơn hàng nhỏ hơn 0 hoặc orderDate bị null.
     */
    public int calculatePoints(double amount, LocalDateTime orderDate, boolean isVip) {
        // Kiểm tra dữ liệu đầu vào hợp lệ
        if (amount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được phép nhỏ hơn 0.");
        }
        if (orderDate == null) {
            throw new IllegalArgumentException("Thời gian đặt hàng không được phép để trống (null).");
        }

        // Bước 1: Tính điểm cơ sở
        double points = amount / RATE_PER_POINT;

        // Bước 2: Nhân hệ số ngày cuối tuần (Thứ 7 & Chủ Nhật)
        DayOfWeek day = orderDate.getDayOfWeek();
        if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) {
            points *= WEEKEND_MULTIPLIER;
        }

        // Bước 3: Áp dụng hệ số cộng thêm 20% cho khách hàng VIP
        if (isVip) {
            points *= VIP_BONUS_MULTIPLIER;
        }

        // Bước 4: Làm tròn xuống số nguyên gần nhất theo nghiệp vụ tích điểm
        return (int) Math.floor(points);
    }
}
```

```java
// File: LoyaltyPointsCalculatorTest.java
package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import java.time.LocalDateTime;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Kiểm thử tính năng tích lũy điểm thưởng - LoyaltyPointsCalculator")
class LoyaltyPointsCalculatorTest {

    private LoyaltyPointsCalculator calculator;
    
    // Mốc thời gian giả định
    private final LocalDateTime weekday = LocalDateTime.of(2026, 6, 29, 10, 0); // Thứ Hai
    private final LocalDateTime weekend = LocalDateTime.of(2026, 7, 4, 15, 30); // Thứ Bảy

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointsCalculator();
    }

    @Test
    @DisplayName("Kịch bản 1: Đơn hàng ngày thường - Khách hàng thường")
    void testCalculatePoints_Weekday_StandardUser() {
        // Đơn hàng: 250,000 VNĐ -> 2.5 điểm -> làm tròn xuống thành 2 điểm
        int points = calculator.calculatePoints(250000.0, weekday, false);
        assertEquals(2, points, "Ngày thường khách thường chi tiêu 250,000 VNĐ phải được 2 điểm.");
        
        // Đơn hàng tròn: 100,000 VNĐ -> 1 điểm -> 1 điểm
        int pointsRound = calculator.calculatePoints(100000.0, weekday, false);
        assertEquals(1, pointsRound, "Ngày thường khách thường chi tiêu 100,000 VNĐ phải được 1 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 2: Đơn hàng ngày thường - Khách hàng VIP")
    void testCalculatePoints_Weekday_VipUser() {
        // Đơn hàng: 250,000 VNĐ -> 2.5 điểm cơ bản
        // VIP Bonus: 2.5 * 1.2 = 3.0 điểm -> làm tròn xuống thành 3 điểm
        int points = calculator.calculatePoints(250000.0, weekday, true);
        assertEquals(3, points, "Ngày thường khách VIP chi tiêu 250,000 VNĐ phải được 3 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 3: Đơn hàng ngày cuối tuần - Khách hàng thường")
    void testCalculatePoints_Weekend_StandardUser() {
        // Đơn hàng: 250,000 VNĐ -> 2.5 điểm cơ bản
        // Hệ số cuối tuần: 2.5 * 2.0 = 5.0 điểm -> làm tròn xuống thành 5 điểm
        int points = calculator.calculatePoints(250000.0, weekend, false);
        assertEquals(5, points, "Cuối tuần khách thường chi tiêu 250,000 VNĐ phải được 5 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 4: Đơn hàng ngày cuối tuần - Khách hàng VIP")
    void testCalculatePoints_Weekend_VipUser() {
        // Đơn hàng: 250,000 VNĐ -> 2.5 điểm cơ bản
        // Hệ số cuối tuần: 2.5 * 2 = 5.0 điểm
        // VIP Bonus: 5.0 * 1.2 = 6.0 điểm -> làm tròn xuống thành 6 điểm
        int points = calculator.calculatePoints(250000.0, weekend, true);
        assertEquals(6, points, "Cuối tuần khách VIP chi tiêu 250,000 VNĐ phải được 6 điểm.");

        // Đơn lẻ: 290,000 VNĐ -> 2.9 điểm cơ bản
        // Cuối tuần: 2.9 * 2 = 5.8 điểm
        // VIP Bonus: 5.8 * 1.2 = 6.96 điểm -> làm tròn xuống thành 6 điểm
        int pointsOdd = calculator.calculatePoints(290000.0, weekend, true);
        assertEquals(6, pointsOdd, "Cuối tuần khách VIP chi tiêu 290,000 VNĐ phải được 6 điểm sau làm tròn xuống.");
    }

    @Test
    @DisplayName("Kịch bản 5: Trường hợp biên - Số tiền quá nhỏ không đủ quy đổi")
    void testCalculatePoints_InsufficientAmount() {
        // Đơn hàng: 50,000 VNĐ -> 0.5 điểm -> làm tròn xuống thành 0 điểm
        int points = calculator.calculatePoints(50000.0, weekday, false);
        assertEquals(0, points, "Đơn hàng nhỏ hơn 100,000 VNĐ ngày thường khách thường phải nhận 0 điểm.");

        // Đơn hàng cuối tuần khách VIP: 40,000 VNĐ -> 0.4 điểm cơ bản -> 0.8 -> 0.96 -> làm tròn xuống thành 0 điểm
        int pointsVipWeekend = calculator.calculatePoints(40000.0, weekend, true);
        assertEquals(0, pointsVipWeekend, "Đơn hàng nhỏ hơn 100,000 VNĐ cuối tuần khách VIP vẫn nhận 0 điểm.");
    }

    @Test
    @DisplayName("Kịch bản 6: Trường hợp biên - Đơn hàng âm (Ném IllegalArgumentException)")
    void testCalculatePoints_NegativeAmount_ThrowsException() {
        assertThrows(IllegalArgumentException.class, () -> {
            calculator.calculatePoints(-100.0, weekday, false);
        }, "Đơn hàng có số tiền âm bắt buộc phải ném IllegalArgumentException.");
    }

    @Test
    @DisplayName("Kịch bản 7: Trường hợp biên - Ngày đặt hàng bị rỗng (Ném IllegalArgumentException)")
    void testCalculatePoints_NullDate_ThrowsException() {
        assertThrows(IllegalArgumentException.class, () -> {
            calculator.calculatePoints(100000.0, null, false);
        }, "Ngày đặt hàng bị null bắt buộc phải ném IllegalArgumentException.");
    }
}
```
