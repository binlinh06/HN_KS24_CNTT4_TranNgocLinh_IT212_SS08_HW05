# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

### 1. Mô tả ngắn gọn ý đồ thiết kế quy trình đối soát giao dịch
Quy trình được thiết kế nhằm giải quyết bài toán đối soát quy mô lớn (5 triệu giao dịch/ngày) với sự chặt chẽ về dữ liệu:
- **Bước 1 (Đánh giá kiến trúc):** Đánh giá tính khả thi giữa việc xử lý "In-memory" (tốc độ cao nhưng tốn RAM) so với "SQL Join" (tận dụng sức mạnh engine database nhưng tốn I/O). Với 5 triệu bản ghi, việc so sánh này giúp tránh tình trạng sập Heap Memory hoặc nghẽn Database.
- **Bước 2 (Xử lý dữ liệu chuẩn hóa):** Giải quyết vấn đề "sai lệch ngữ nghĩa" (Timezone mismatch) - lỗi kinh điển trong thanh toán quốc tế, đảm bảo tất cả các điểm mốc thời gian đều được đưa về UTC trước khi so sánh.
- **Bước 3 (Thực thi & Kiểm toán):** Sử dụng tư duy lập trình defensive (phòng thủ) để tạo ra bản ghi đối soát chi tiết, phục vụ mục đích kiểm toán (Audit Trail) cho ngân hàng, đồng thời đảm bảo mã nguồn bền vững.

---

### 2. Nội dung của 3 đoạn Prompt tương ứng với các bước

#### ○ Bước 1: Tư vấn giải pháp đối soát (Options & Trade-offs)
```text
[Vai trò] Hãy đóng vai trò là một System Architect chuyên về hệ thống tài chính.
[Bối cảnh] Tôi cần xây dựng hệ thống đối soát (Reconciliation) cho SecureBank, so sánh dữ liệu từ Core Banking và đối tác Visa/Mastercard với quy mô 5 triệu giao dịch/ngày.
[Nhiệm vụ] Đừng viết code ngay. Hãy phân tích 2 phương án sau:
1. Phương án 1: Nạp toàn bộ vào Java Collection (In-memory) để xử lý.
2. Phương án 2: Sử dụng SQL Join trực tiếp trên Database.
[Yêu cầu] Lập bảng so sánh về: Hiệu năng (Performance), Mức tiêu thụ RAM, và Khả năng mở rộng (Scalability) với khối lượng 5 triệu bản ghi.
```

#### ○ Bước 2: Phân tích kịch bản What-if (Timezone Mismatch)
```text
[Bối cảnh] Tiếp tục ngữ cảnh ở bước 1. Dữ liệu từ Core Banking đang là múi giờ GMT+7, trong khi đối tác Visa gửi dữ liệu là GMT+0. Việc so sánh trực tiếp ngày tháng đang gây ra hàng loạt lỗi chênh lệch giả tạo.
[Nhiệm vụ] Hãy phân tích hậu quả của việc so sánh trực tiếp này. Đề xuất giải pháp sử dụng Java 8 `ZonedDateTime` để chuẩn hóa tất cả về múi giờ UTC (GMT+0) trước khi thực hiện đối soát. Hãy giải thích tại sao cần dùng `ZonedDateTime` thay vì `LocalDateTime` trong bài toán này.
```

#### ○ Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT)
```text
[Vai trò] Hãy đóng vai trò là một Senior Java Developer.
[Nhiệm vụ] Viết class `ReconciliationService` để thực hiện đối soát giữa danh sách `coreTxns` và `partnerTxns`.
[Quy trình CoT] Hãy suy nghĩ và trình bày từng bước:
1. Chuẩn hóa: Sử dụng `ZonedDateTime` chuyển đổi toàn bộ thời gian của 2 danh sách về UTC.
2. So khớp: Sử dụng `Map<String, Transaction>` để so khớp theo `transactionId` với độ phức tạp O(N).
3. Đối soát: So sánh `amount` và `status`. Nếu lệch, tạo đối tượng `ReconciliationReport` ghi lại chi tiết lỗi.
4. Ghi log: Sử dụng `@Slf4j` để log các giao dịch bị lệch số tiền hoặc trạng thái.
[Ràng buộc] Viết code Java 17, chuẩn Clean Code, sử dụng `BigDecimal` cho mọi phép tính so sánh tiền tệ.
```

---

### 3. Minh chứng chạy thực tế (Log phản hồi của AI)

#### ================= LƯỢT CHAT 1 =================
**AI Phản hồi (Bước 1):**
Dưới đây là so sánh cho bài toán 5 triệu giao dịch/ngày:

| Tiêu chí | In-memory (Java Collection) | SQL Join (Database) |
| :--- | :--- | :--- |
| **Hiệu năng** | Rất cao (xử lý trên RAM). | Phụ thuộc vào Index và độ mạnh của DB Server. |
| **Mức tiêu thụ RAM** | **Rất lớn.** 5 triệu bản ghi sẽ chiếm hàng GB RAM, nguy cơ OutOfMemoryError cao. | Rất thấp (DB engine sử dụng bộ nhớ đệm thông minh). |
| **Khả năng mở rộng** | Kém. Cần cụm máy chủ RAM lớn. | Tốt. DB có thể tối ưu bằng partitioning. |

**Lời khuyên:** Với 5 triệu bản ghi, **Phương án 2 (SQL Join)** hoặc sử dụng giải pháp Big Data (Spark) là tối ưu. Nếu bắt buộc làm trong Java, bạn cần xử lý theo phương pháp "Chunking" (chia nhỏ dữ liệu theo lô) để không làm quá tải RAM.

#### ================= LƯỢT CHAT 2 =================
**AI Phản hồi (Bước 2):**
Việc so sánh trực tiếp 2 múi giờ khác nhau sẽ khiến hệ thống báo động giả (False Alarm) hàng loạt.
- **Tại sao dùng ZonedDateTime?** `LocalDateTime` chỉ là mốc thời gian "câm", không chứa thông tin múi giờ. `ZonedDateTime` chứa toàn bộ thông tin offset, giúp Java tự động tính toán chính xác sự chênh lệch (ví dụ: chuyển GMT+7 về GMT+0 bằng cách trừ đi 7 tiếng).
- **Giải pháp:** Sử dụng `ZonedDateTime.parse(dateStr).withZoneSameInstant(ZoneOffset.UTC)`. Điều này đảm bảo tính "đúng về thời điểm thực" (absolute time) bất kể bạn đang ở đâu.

#### ================= LƯỢT CHAT 3 =================
**AI Phản hồi (Bước 3):**

**Phân tích CoT:**
1. **Chuẩn hóa:** Chuyển đổi mọi thời gian về `ZonedDateTime` theo `ZoneOffset.UTC`.
2. **Indexing:** Đưa `partnerTxns` vào một `Map<String, Transaction>` để tìm kiếm O(1).
3. **Đối soát:** Duyệt danh sách `coreTxns`, tìm trong Map, nếu khớp ID thì so sánh số tiền và trạng thái.
4. **Log:** Nếu sai lệch, log lỗi ra console/file.

**Mã nguồn hoàn chỉnh:**

```java
import lombok.extern.slf4j.Slf4j;
import java.math.BigDecimal;
import java.time.ZonedDateTime;
import java.time.ZoneOffset;
import java.util.*;

@Slf4j
public class ReconciliationService {

    public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        // Tạo Map để tìm kiếm nhanh
        Map<String, Transaction> partnerMap = new HashMap<>();
        for (Transaction t : partnerTxns) {
            partnerMap.put(t.getId(), t);
        }

        for (Transaction core : coreTxns) {
            // Chuẩn hóa thời gian về UTC
            ZonedDateTime coreTimeUtc = core.getTimestamp().withZoneSameInstant(ZoneOffset.UTC);
            Transaction partner = partnerMap.get(core.getId());

            if (partner == null) {
                log.error("LỖI ĐỐI SOÁT: Không tìm thấy giao dịch ID {} phía đối tác", core.getId());
                continue;
            }

            // Đối soát số tiền (BigDecimal) và trạng thái
            if (core.getAmount().compareTo(partner.getAmount()) != 0 || 
                !core.getStatus().equals(partner.getStatus())) {
                log.error("LỆCH DỮ LIỆU: ID {} | Core: {} - {} | Partner: {} - {}", 
                    core.getId(), core.getAmount(), core.getStatus(), partner.getAmount(), partner.getStatus());
            }
        }
        log.info("Kết thúc quá trình đối soát.");
    }
}
```
