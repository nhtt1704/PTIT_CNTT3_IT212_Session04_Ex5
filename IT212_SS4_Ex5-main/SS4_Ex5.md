# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

### 1. Ý đồ thiết kế quy trình 2 bước

Quy trình 2 bước này áp dụng tư duy tách bạch mối quan tâm (Separation of Concerns) trong phát triển phần mềm, chia quá trình giải quyết vấn đề thành hai pha:
* **Bước 1 (Functional Focus - Maker):** Ưu tiên sự chính xác của nghiệp vụ (Business Logic). AI tập trung vào việc hiện thực hóa đúng các quy tắc như: vượt quá 100,000,000 VND, sai lệch vị trí địa lý dưới 10 phút, và xử lý an toàn các dữ liệu biên (null, rỗng). Ở bước này, cách tiếp cận thuật toán thường là vét cạn (Brute-force) để đảm bảo không bỏ sót logic.
* **Bước 2 (Non-functional Focus - Checker/Optimizer):** Ưu tiên hiệu năng (Performance). Bằng cách gán cho AI một vai trò khắt khe hơn (Chuyên gia tối ưu thuật toán), chúng ta ép AI nhìn nhận lại chính mã nguồn của mình để phát hiện nút thắt cổ chai (độ phức tạp O(N^2)) và đề xuất thuật toán gom nhóm/sắp xếp giúp giảm độ phức tạp xuống O(N log N), đảm bảo hệ thống chịu tải tốt khi đưa vào thực tế.

### 2. Thiết kế Prompt

**Prompt sinh mã nguồn (Bước 1):**
> **[Role]** Hãy đóng vai trò là một Java Backend Developer cho ứng dụng FinTech "SmartCheck".
> **[Goal]** Nhiệm vụ của bạn là viết một lớp `FraudDetector` có phương thức `List<Transaction> detectFraud(List<Transaction> transactions)` để trả về danh sách các giao dịch bị gắn cờ đáng ngờ.
> **[Context & Rules]** Quy tắc nghiệp vụ như sau:
> 1. Bất kỳ giao dịch nào có giá trị > 100,000,000 VND đều là đáng ngờ.
> 2. Nếu 2 giao dịch trên cùng 1 thẻ (`cardId`) diễn ra ở 2 địa điểm (`location`) khác nhau với khoảng cách thời gian dưới 10 phút, cả 2 giao dịch đều bị coi là đáng ngờ.
> **[Constraints]** > - Đối tượng Transaction có các trường: `String id`, `String cardId`, `double amount`, `String location`, `LocalDateTime timestamp`.
> - Xử lý an toàn các trường hợp biên: danh sách đầu vào `null` hoặc rỗng, các trường dữ liệu như `location` bị `null`.
> **[Format]** Trình bày mã nguồn Java ngắn gọn, dễ hiểu.

**Prompt kiểm chứng chéo hiệu năng (Bước 2):**
> **[Role]** Bây giờ, hãy đóng vai trò là một Performance/Algorithm Expert (Chuyên gia Tối ưu Thuật toán).
> **[Goal]** Nhiệm vụ của bạn là rà soát lại phương thức `detectFraud` vừa viết để tìm điểm nghẽn hiệu năng.
> **[Context]** Trong thực tế, danh sách `transactions` có thể lên tới hàng chục nghìn phần tử. Nếu bạn đang dùng 2 vòng lặp lồng nhau (độ phức tạp O(N^2)) để kiểm tra quy tắc thời gian/địa điểm, hệ thống sẽ bị quá tải.
> **[Constraints]**
> - Hãy phân tích điểm nghẽn của mã nguồn cũ.
> - Tối ưu lại toàn bộ thuật toán. Gợi ý: Hãy gom nhóm (Group) các giao dịch theo `cardId` bằng cấu trúc dữ liệu `Map`, sau đó sắp xếp (Sort) từng nhóm theo `timestamp`. Nhờ đó, bạn chỉ cần so sánh các giao dịch lân cận (độ phức tạp giảm xuống O(N log N)).
> **[Format]** Đưa ra phân tích ngắn gọn, sau đó cung cấp lại toàn bộ lớp `FraudDetector` với mã nguồn đã tối ưu.

### 3. Minh chứng thực tế (Log chat Iterative Prompting)

Dưới đây là biên bản mô phỏng chạy thử nghiệm quy trình 2 bước:

**[USER - LƯỢT CHAT 1]**
*(Gửi nội dung Prompt Bước 1)*

**[AI - PHẢN HỒI LƯỢT 1: MÃ NGUỒN CƠ BẢN O(N^2)]**
Dưới đây là lớp `FraudDetector` được thiết kế theo đúng quy tắc nghiệp vụ bạn đưa ra. Tôi sử dụng 2 vòng lặp để kiểm tra chéo các giao dịch với nhau nhằm bắt được giao dịch có thời gian dưới 10 phút.

```java
import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        Set<Transaction> fraudSet = new HashSet<>();

        for (int i = 0; i < transactions.size(); i++) {
            Transaction t1 = transactions.get(i);
            
            // Xử lý an toàn null
            if (t1 == null) continue;

            // Quy tắc 1: Lớn hơn 100 triệu
            if (t1.getAmount() > 100_000_000) {
                fraudSet.add(t1);
            }

            // Quy tắc 2: Kiểm tra khoảng cách địa lý/thời gian với tất cả giao dịch khác
            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction t2 = transactions.get(j);
                
                if (t2 == null || t1.getCardId() == null || !t1.getCardId().equals(t2.getCardId())) {
                    continue;
                }

                if (t1.getLocation() != null && t2.getLocation() != null 
                        && !t1.getLocation().equals(t2.getLocation())) {
                    
                    long minutesBetween = Math.abs(ChronoUnit.MINUTES.between(t1.getTimestamp(), t2.getTimestamp()));
                    
                    if (minutesBetween < 10) {
                        fraudSet.add(t1);
                        fraudSet.add(t2);
                    }
                }
            }
        }
        return new ArrayList<>(fraudSet);
    }
}