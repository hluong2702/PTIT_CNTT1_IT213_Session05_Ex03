# BÀI 3: Đọc hiểu & Dò lỗi — Lập trình phòng thủ chống ảo tưởng tham số

> **Môn học:** AI Booking Agent — Spring AI Function Calling  
> **Mức độ:** Giỏi  
> **Ngày nộp:** 2026-08-18

---

## 1. Phân tích các lỗi logic và điểm yếu

### 1.1. Lỗi NullPointerException — Tham số null không được bảo vệ

```java
// Dòng nguy hiểm — checkIn có thể là null
LocalDate start = LocalDate.parse(checkIn);

// Dòng nguy hiểm — roomType có thể là null
boolean isAvailable = "Deluxe".equalsIgnoreCase(roomType);
```

**Nguyên nhân:** LLM hoạt động theo xác suất. Khi người dùng chưa cung cấp đủ thông tin (ví dụ: chưa nói ngày checkout), LLM vẫn có thể gọi tool và truyền `null` vào tham số còn thiếu thay vì hỏi lại người dùng — đặc biệt khi Tool Description không nêu rõ ràng buộc bắt buộc.

**Hệ quả:**
- `LocalDate.parse(null)` → ném `NullPointerException` ngay lập tức.
- `"Deluxe".equalsIgnoreCase(null)` → không ném lỗi (vì chuỗi hằng ở bên trái), nhưng đây là may mắn, không phải thiết kế đúng.
- Nếu đảo thành `roomType.equalsIgnoreCase("Deluxe")` → ném `NullPointerException`.

---

### 1.2. Lỗi DateTimeParseException — Không kiểm tra định dạng trước khi parse

```java
// Chỉ một dòng này, không có bất kỳ validation nào
LocalDate start = LocalDate.parse(checkIn);
```

**Nguyên nhân:** `LocalDate.parse()` mặc định kỳ vọng định dạng ISO 8601 (`yyyy-MM-dd`). LLM đôi khi bị "ảo tưởng" và truyền vào:
- `"15-07-2026"` (định dạng ngày/tháng/năm châu Âu đảo ngược)
- `"July 15, 2026"` (ngôn ngữ tự nhiên)
- `"2026/07/15"` (dấu gạch chéo thay vì gạch ngang)
- `"ngày 15 tháng 7"` (chuỗi tiếng Việt không quy đổi được)

**Hệ quả:** `DateTimeParseException` được ném ra, không được bắt, lan lên Spring AI Engine → HTTP 500 crash toàn bộ luồng hội thoại.

---

### 1.3. Lỗi nghiệp vụ làm gián đoạn hội thoại — Exception không được xử lý

```java
if (start.isAfter(end)) {
    throw new IllegalArgumentException("Ngày nhận phòng không thể sau ngày trả phòng.");
}
```

**Nguyên nhân:** Đây là lỗi thiết kế nghiêm trọng nhất về mặt kiến trúc. Khi một Tool trong Spring AI ném ra Exception không được bắt, toàn bộ luồng xử lý bị ngắt ngay lập tức. Spring AI Engine không thể tiếp tục hội thoại.

**Hệ quả:** Thay vì AI nhận được thông báo lỗi có cấu trúc và hỏi lại người dùng (*"Bạn có thể kiểm tra lại ngày nhận và trả phòng không?"*), ứng dụng trả về lỗi HTTP 500 thô — trải nghiệm người dùng bị phá hỏng hoàn toàn.

---

### 1.4. Lỗi thiết kế — Dùng tham số String thô, không có Schema

```java
public String getRoomAvailability(String checkIn, String checkOut, String roomType)
```

**Nguyên nhân:** Spring AI sinh JSON Schema từ chữ ký phương thức. Với tham số `String` đơn thuần, schema chỉ mô tả kiểu dữ liệu là `string` — không có ràng buộc định dạng, không có mô tả ngữ nghĩa. LLM không có đủ thông tin để tự áp dụng đúng định dạng.

**Hệ quả:** LLM không biết `checkIn` phải theo `yyyy-MM-dd` hay `dd/MM/yyyy`. Schema lỏng lẻo → tham số sai định dạng xảy ra thường xuyên hơn.

---

### 1.5. Lỗi output — Trả về String thô, AI khó phân tích

```java
return isAvailable ? "Còn phòng trống" : "Hết phòng";
```

Chuỗi trả về không có cấu trúc. AI phải tự phân tích văn bản tự do để hiểu kết quả — dễ xảy ra nhầm lẫn khi cần chaining với tool `calculateTotalPrice` vì không có trường `pricePerNight` hay `isAvailable` rõ ràng.

---

## 2. Giải trình giải pháp validate dữ liệu phòng thủ

### 2.1. Nguyên tắc "Fail Gracefully, Not Loudly"

Trong kiến trúc AI Agent, Tool không được phép ném Exception ra ngoài. Lý do:
- Spring AI Engine không có cơ chế phục hồi khi Tool ném Exception — luồng hội thoại bị ngắt.
- Tool phải luôn trả về một kết quả có cấu trúc, kể cả khi đầu vào sai.
- AI đọc kết quả đó, tự hiểu có lỗi, và hỏi lại người dùng — hội thoại tiếp tục mượt mà.

### 2.2. Chiến lược validate 3 tầng

```
Tầng 1: Kiểm tra Null
   Nếu bất kỳ trường nào null → trả về Response lỗi ngay, không xử lý tiếp

Tầng 2: Kiểm tra định dạng bằng Regex
   Nếu checkIn hoặc checkOut không khớp yyyy-MM-dd → trả về Response lỗi ngay

Tầng 3: Kiểm tra logic nghiệp vụ
   Nếu checkIn >= checkOut → trả về Response lỗi ngay
   Nếu checkIn < ngày hiện tại → trả về Response lỗi ngay
```

### 2.3. Tại sao dùng Java Record thay vì String thô?

**Với tham số `RoomCheckRequest` (Record):**
- Spring AI tự động sinh JSON Schema chi tiết từ tên trường và kiểu dữ liệu.
- Có thể thêm annotation `@JsonPropertyDescription` để bổ sung mô tả định dạng trực tiếp vào Schema — LLM đọc được và tuân theo.
- Đóng gói dữ liệu gọn gàng, dễ mở rộng thêm trường mới (ví dụ: `guestCount`).

**Với kết quả `RoomCheckResponse` (Record):**
- AI nhận về object JSON có cấu trúc, không phải chuỗi văn bản tự do.
- Trường `isSuccess` là cờ tường minh: AI không cần phân tích ngữ nghĩa để biết có lỗi hay không.
- Trường `message` chứa hướng dẫn cụ thể để AI phản hồi người dùng.

---

## 3. Mã nguồn Java sau khi refactor thành công

### 3.1. Record đầu vào: `RoomCheckRequest`

```java
package com.rhotels.booking.model;

import com.fasterxml.jackson.annotation.JsonPropertyDescription;

/**
 * Đóng gói tham số đầu vào cho tool getRoomAvailability.
 * Spring AI tự động sinh JSON Schema từ Record này,
 * giúp LLM hiểu đúng kiểu dữ liệu và định dạng mong đợi.
 */
public record RoomCheckRequest(

    @JsonPropertyDescription("Ngày nhận phòng, định dạng bắt buộc: yyyy-MM-dd (ví dụ: 2026-09-01)")
    String checkIn,

    @JsonPropertyDescription("Ngày trả phòng, định dạng bắt buộc: yyyy-MM-dd (ví dụ: 2026-09-04). Phải sau checkIn.")
    String checkOut,

    @JsonPropertyDescription("Loại phòng: Standard, Deluxe hoặc Suite")
    String roomType
) {}
```

---

### 3.2. Record đầu ra: `RoomCheckResponse`

```java
package com.rhotels.booking.model;

/**
 * Đóng gói kết quả trả về của tool getRoomAvailability.
 * Cấu trúc rõ ràng giúp AI phân tích kết quả mà không cần
 * phân tích văn bản tự do.
 *
 * @param isSuccess     true nếu yêu cầu được xử lý thành công (kể cả khi hết phòng)
 *                      false nếu tham số đầu vào không hợp lệ
 * @param isAvailable   true nếu còn phòng trống; false nếu hết phòng hoặc lỗi
 * @param pricePerNight đơn giá mỗi đêm (VND); 0 nếu hết phòng hoặc lỗi
 * @param message       thông điệp chi tiết dành cho AI đọc để phản hồi người dùng
 */
public record RoomCheckResponse(
    boolean isSuccess,
    boolean isAvailable,
    double  pricePerNight,
    String  message
) {}
```

---

### 3.3. BookingService sau khi refactor

```java
package com.rhotels.booking.service;

import com.rhotels.booking.model.RoomCheckRequest;
import com.rhotels.booking.model.RoomCheckResponse;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.Map;
import java.util.regex.Pattern;

@Service
public class BookingService {

    // Regex kiểm tra định dạng yyyy-MM-dd trước khi parse
    private static final Pattern DATE_PATTERN =
            Pattern.compile("^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])$");

    // Bảng đơn giá mỗi đêm theo loại phòng (VND)
    private static final Map<String, Double> PRICE_TABLE = Map.of(
            "standard", 800_000.0,
            "deluxe",   1_500_000.0,
            "suite",    3_000_000.0
    );

    /**
     * Kiểm tra phòng trống khách sạn.
     * Nhận vào RoomCheckRequest, trả về RoomCheckResponse có cấu trúc.
     * Tuyệt đối không ném Exception ra ngoài — mọi lỗi đều được đóng gói
     * trong RoomCheckResponse với isSuccess = false và message mô tả lỗi.
     */
    @Tool(description = """
            Kiểm tra tính trạng còn phòng trống của khách sạn dựa trên ngày nhận phòng \
            (checkIn, định dạng yyyy-MM-dd), ngày trả phòng (checkOut, định dạng yyyy-MM-dd) \
            và loại phòng (roomType: Standard, Deluxe hoặc Suite). \
            Trả về trạng thái còn/hết phòng, đơn giá mỗi đêm và thông điệp chi tiết.
            """)
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {

        // --- TANG 1: Kiem tra Null ---
        if (request == null) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Khong nhan duoc yeu cau. Vui long cung cap day du thong tin dat phong."
            );
        }

        if (request.checkIn() == null || request.checkIn().isBlank()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Thieu ngay nhan phong (checkIn). " +
                    "Vui long hoi khach de biet ngay nhan phong cu the (dinh dang yyyy-MM-dd)."
            );
        }

        if (request.checkOut() == null || request.checkOut().isBlank()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Thieu ngay tra phong (checkOut). " +
                    "Vui long hoi khach de biet ngay tra phong cu the (dinh dang yyyy-MM-dd)."
            );
        }

        if (request.roomType() == null || request.roomType().isBlank()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Thieu loai phong (roomType). " +
                    "Vui long hoi khach muon dat loai phong nao: Standard, Deluxe hay Suite."
            );
        }

        // --- TANG 2: Kiem tra dinh dang ngay bang Regex ---
        if (!DATE_PATTERN.matcher(request.checkIn()).matches()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Ngay nhan phong '" + request.checkIn() + "' khong dung dinh dang. " +
                    "Yeu cau dinh dang yyyy-MM-dd (vi du: 2026-09-01). " +
                    "Vui long hoi lai khach va chinh sua lai ngay nhan phong."
            );
        }

        if (!DATE_PATTERN.matcher(request.checkOut()).matches()) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Ngay tra phong '" + request.checkOut() + "' khong dung dinh dang. " +
                    "Yeu cau dinh dang yyyy-MM-dd (vi du: 2026-09-04). " +
                    "Vui long hoi lai khach va chinh sua lai ngay tra phong."
            );
        }

        // --- TANG 3: Parse an toan sau khi da xac nhan dinh dang ---
        LocalDate checkInDate;
        LocalDate checkOutDate;

        try {
            checkInDate  = LocalDate.parse(request.checkIn());
            checkOutDate = LocalDate.parse(request.checkOut());
        } catch (DateTimeParseException e) {
            // Truong hop phong thu: Regex da kiem tra nhung parse van that bai
            // (vi du: 2026-02-30 — ngay khong ton tai trong lich)
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Ngay khong ton tai trong lich (vi du: 30/02 khong co). " +
                    "Vui long hoi lai khach de xac nhan lai ngay nhan va tra phong."
            );
        }

        // --- TANG 3 (tiep): Kiem tra logic nghiep vu ---
        LocalDate today = LocalDate.now();

        if (!checkInDate.isAfter(today.minusDays(1))) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Ngay nhan phong " + request.checkIn() + " da o trong qua khu. " +
                    "Vui long hoi lai khach muon nhan phong tu ngay nao (phai la hom nay tro di)."
            );
        }

        if (!checkOutDate.isAfter(checkInDate)) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Ngay tra phong " + request.checkOut() +
                    " phai sau ngay nhan phong " + request.checkIn() + ". " +
                    "Vui long hoi lai khach de dieu chinh lai ngay tra phong."
            );
        }

        // Kiem tra loai phong hop le
        String roomKey = request.roomType().toLowerCase();
        if (!PRICE_TABLE.containsKey(roomKey)) {
            return new RoomCheckResponse(
                    false, false, 0,
                    "Loi: Loai phong '" + request.roomType() + "' khong ton tai. " +
                    "Cac loai phong hien co: Standard, Deluxe, Suite. " +
                    "Vui long hoi lai khach muon dat loai phong nao."
            );
        }

        // --- Logic nghiep vu chinh: tra cuu database (gia lap) ---
        boolean isAvailable = simulateDatabaseCheck(request.roomType(), checkInDate, checkOutDate);
        double pricePerNight = PRICE_TABLE.get(roomKey);

        if (isAvailable) {
            return new RoomCheckResponse(
                    true, true, pricePerNight,
                    String.format(
                            "Phong %s con trong tu %s den %s. Don gia: %.0f VND/dem.",
                            request.roomType(), request.checkIn(), request.checkOut(), pricePerNight
                    )
            );
        } else {
            return new RoomCheckResponse(
                    true, false, 0,
                    String.format(
                            "Phong %s da het trong khoang thoi gian tu %s den %s. " +
                            "Ban co muon thu loai phong khac khong?",
                            request.roomType(), request.checkIn(), request.checkOut()
                    )
            );
        }
    }

    /**
     * Gia lap truy van database kiem tra phong trong.
     * Trong thuc te, day se goi BookingRepository.
     */
    private boolean simulateDatabaseCheck(String roomType, LocalDate checkIn, LocalDate checkOut) {
        // Logic gia lap: Deluxe va Suite con phong, Standard het phong
        String type = roomType.toLowerCase();
        return "deluxe".equals(type) || "suite".equals(type);
    }
}
```

---

## 4. So sánh trước và sau khi refactor

| Khía cạnh | Trước khi refactor | Sau khi refactor |
|---|---|---|
| Bảo vệ Null | Không có | Kiem tra null 3 truong, tra ve Response loi |
| Kiem tra dinh dang ngay | Khong co | Regex `yyyy-MM-dd` truoc khi parse |
| Xu ly DateTimeParseException | Khong bat, crash HTTP 500 | Try-catch, tra ve Response loi |
| Kiem tra logic ngay thang | Throw IllegalArgumentException | Tra ve Response loi co message |
| Kiem tra ngay trong qua khu | Khong co | Co, bao gom ngay hien tai |
| Kiem tra loai phong hop le | Khong co | Co, bao gom danh sach phong |
| Kieu tham so | String tho | Java Record voi @JsonPropertyDescription |
| Kieu tra ve | String van ban tu do | Java Record co cau truc |
| Hanh vi khi loi | Throw Exception, ngat hoi thoai | Tra Response loi, AI tiep tuc hoi |
| Schema LLM nhan duoc | Loi (chi biet kieu String) | Chi tiet (ten truong, mo ta, dinh dang) |

---

## 5. Ket luan

### Nguyen tac cot loi: "Tool la bien phap bao ve cuoi cung"

```
User Chat
    |
    v
System Prompt (phong thu tang 1 — huong dan LLM tao tham so dung)
    |
    v
LLM sinh tham so
    |
    v
Spring AI goi Tool
    |
    v
Tool Validation (phong thu tang 2 — kiem tra lai toan bo truoc khi xu ly)
    |
    v
Business Logic + Database
```

Viec ket hop hai tang phong thu dam bao:
- **Tang System Prompt** giam thieu xac suat LLM truyen tham so sai ngay tu dau.
- **Tang Tool Validation** xu ly hoan toan cac truong hop LLM van truyen sai.
- **Khong co Exception nao thoat ra ngoai** → Ung dung khong bao gio crash.
- **AI luon nhan duoc thong tin de tiep tuc hoi thoai** → Trai nghiem nguoi dung lien tuc, khong bi ngat.

> Trong he thong AI Agent san xuat thuc te, moi Exception khong duoc xu ly trong Tool la mot diem chet co the phong tranh duoc. Defensive Programming khong phai la viet them code — ma la thiet ke dung ranh gioi trach nhiem giua LLM va Java backend.
