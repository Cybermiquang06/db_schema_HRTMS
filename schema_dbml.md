# 🐎 Schema DBML — Bản Markdown dễ nhìn

> File này được trình bày lại với màu sắc nhẹ để dễ theo dõi.  
> Toàn bộ nội dung DBML/comment gốc được giữ nguyên trong các khối code bên dưới.

---

## 📌 Mục lục

- <span style="color:#6C63FF; font-weight:700;">🟣 [1. PHÂN HỆ DANH TÍNH VÀ TÀI KHOẢN (Kế thừa IsA dạng Joined-Table)](#section-1)</span>
- <span style="color:#00A896; font-weight:700;">🟢 [2. PHÂN HỆ VẬN HÀNH BAN TỔ CHỨC (Mùa giải &amp; Trận đấu)](#section-2)</span>
- <span style="color:#F59E0B; font-weight:700;">🟠 [3. PHÂN HỆ QUẢN LÝ TÀI SẢN CHUYÊN MÔN (Assets)](#section-3)</span>
- <span style="color:#EF476F; font-weight:700;">🔴 [4. LUỒNG ĐĂNG KÝ ĐỘI ĐUA 2 GIAI ĐOẠN &amp; KIỂM TRA SỨC KHỎE (MainFlow)](#section-4)</span>
- <span style="color:#118AB2; font-weight:700;">🔵 [5. PHÂN HỆ VÍ ĐIỆN TỬ VÀ HOÁ ĐƠN GIẢI NGÂN (Transactions &amp; Wallets)](#section-5)</span>
- <span style="color:#8338EC; font-weight:700;">🟣 [6. PHÂN HỆ ĐƠN DỰ ĐOÁN, KẾT QUẢ VÀ ĐỔI PHẦN THƯỞNG (Gamification)](#section-6)</span>
- <span style="color:#2A9D8F; font-weight:700;">🟩 [7. PHÂN HỆ THÔNG BÁO (Notifications - Chuẩn hóa 3NF)](#section-7)</span>

---

<a id="section-1"></a>

<div style="border-left: 8px solid #6C63FF; background: #F0EFFF; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #6C63FF;">🟣 1. PHÂN HỆ DANH TÍNH VÀ TÀI KHOẢN (Kế thừa IsA dạng Joined-Table)</h2>
</div>

```dbml
// =====================================================================
// 1. PHÂN HỆ DANH TÍNH VÀ TÀI KHOẢN (Kế thừa IsA dạng Joined-Table)
// =====================================================================

Table users {
  id int [pk, increment]
  username varchar [not null, unique]
  password varchar [not null]
  email varchar [unique]
  role varchar [not null, note: "Constraint: 'ADMIN', 'SPECTATOR', 'HORSE_OWNER', 'JOCKEY', 'DOCTOR', 'REFEREE'"]
  created_at timestamp [default: `now()`]
}

Table admins {
  user_id int [pk, ref: - users.id] // Khóa chính đồng thời là Khóa ngoại trỏ về users
  avatar varchar
}

Table spectators {
  user_id int [pk, ref: - users.id]
  display_name varchar
  avatar varchar
}

Table horse_owners {
  user_id int [pk, ref: - users.id]
  owner_name varchar [not null]
  avatar varchar
}

Table jockeys {
  user_id int [pk, ref: - users.id]
  jockey_name varchar [not null]
  age int
  experience_years int
  avatar varchar
}

Table doctors {
  user_id int [pk, ref: - users.id]
}

Table race_referees {
  user_id int [pk, ref: - users.id]
}

```

<a id="section-2"></a>

<div style="border-left: 8px solid #00A896; background: #E6FAF6; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #00A896;">🟢 2. PHÂN HỆ VẬN HÀNH BAN TỔ CHỨC (Mùa giải &amp; Trận đấu)</h2>
</div>

```dbml
// =====================================================================
// 2. PHÂN HỆ VẬN HÀNH BAN TỔ CHỨC (Mùa giải & Trận đấu)
// =====================================================================

Table tournaments {
  id int [pk, increment]
  admin_id int [ref: > admins.user_id] // ADMIN <create> tournaments
  name varchar [not null]
  start_date date
  end_date date
  published_date date 
  open_Prediction_date date
  close_Prediction_date date
  status varchar [note: "UPCOMING, ONGOING, COMPLETED, CANCELED"]
}

Table races {
  id int [pk, increment]
  tournament_id int [ref: > tournaments.id] // tournaments <has> races
  referee_id int [ref: > race_referees.user_id] // race_referees <control> races (Được chỉ định bởi Admin)
  name varchar [not null]
  start_time timestamp
  expectedDurationMinutes timestamp //thgian thi dau 
  breakTimeMinutes timestamp// thgian nghi 
  endTime timestamp //thgian kthuc = b.dau + expectedDurationMinutes
  distance varchar [note:"1000-1400; 1600-2200; 2400 tro len"] //muc dich: de gan tri cho expectedDurationMinutes -> tinh nghiep vu 
  race_rules_id int [ref: > race_formats.id] // Nhiều cuộc đua chung 1 thể thức
  canceled_at timestamp [null]
  status varchar [note: "PENDING_REFEREE, PUBLIC, LIVE, COMPLETED, CANCELED"]
}
// NHO DOC LOGIC NAY DE CODE
//Logic de check trung lich: 
//start_time cua cuoc dua hien tai >= endTime_previous + breakTimeMinutes 
/*1. Các loại đua chính
Sprint (nước rút): 1.000–1.400m → ~55s–1’15
Middle distance (trung bình): ~1.600m → ~1’35–2’
Route (đường dài): từ 2.400m trở lên → ~2,5–3 phút
Endurance (siêu bền): 80–160 km → vài giờ đến nhiều ngày

2. Yếu tố ảnh hưởng thời gian
Mặt đường: đường đất nhanh hơn đường cỏ
Thời tiết: khô → nhanh, ướt/lầy → chậm hơn
*/

//Thể thức cuộc đua 
Table race_formats {
    id int [pk, increment]
    name varchar [not null, note: "Tên thể thức: Handicap, Maiden, Griffin, Weight-For-Age"]
    description text [null]
    
    //1. Quy định về phí và tiền thưởng
    entry_fee int [not null, note: "Phi tham gia cuoc dua"]
    first_prize_percent DECIMAL(5,2) [not null, note: "Tỷ lệ thưởng hạng 1 (Ví dụ: 70%)"]
    second_prize_percent DECIMAL(5,2) [not null, note: "Tỷ lệ thưởng hạng 2 (Ví dụ: 20%)"]
    third_prize_percent DECIMAL(5,2) [not null, note: "Tỷ lệ thưởng hạng 3 (Ví dụ: 10%)"]

    //2.Quy định cho đội đua 
    allowed_breed varchar [note: "Giống ngựa được phép (Ví dụ: Thoroughbred, Arabian)"]
    allowed_horse_age int [note: "Độ tuổi quy định chính xác của ngựa (Ví dụ: 3)"]
    min_jockey_experience int [note: "Số năm kinh nghiệm tối thiểu của nài ngựa để đủ điều kiện"]
    
    //3. Giới hạn cân nặng tạ (Weight Limits)
    min_weight int [not null, note: " Tạ tối thiểu (Ví dụ: 115 lbs)"]
    max_weight int [not null, note: " Tạ tối đa (Ví dụ: 135 lbs)"]
    
    //4.Hệ số công thức tính tạ tổng quát (Carry Weight Coefficients)
    base_weight int [not null, note: "Mức tạ nền mà mỗi con ngựa mang theo. Admin sẽ quyết định"]
    apply_female_allowance int [note: "Số lbs sẽ giảm nếu đó là con ngựa cái. VD:Giảm 4 lbs cho ngựa cái"] 
    //Ngoai ra con cac chi tiet lien quan sâu đến nghiệp vụ, nếu ae muốn hiểu phải đọc tài liệu nhen
}



```

<a id="section-3"></a>

<div style="border-left: 8px solid #F59E0B; background: #FFF7E6; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #F59E0B;">🟠 3. PHÂN HỆ QUẢN LÝ TÀI SẢN CHUYÊN MÔN (Assets)</h2>
</div>

```dbml
// =====================================================================
// 3. PHÂN HỆ QUẢN LÝ TÀI SẢN CHUYÊN MÔN (Assets)
// =====================================================================

Table horses {
  id int [pk, increment]
  owner_id int [ref: > horse_owners.user_id] // horse_owners <has> horses
  name varchar [not null]
  age int
  breed varchar
  sex varchar [note:"male, female"]
  status varchar [note: "ACTIVE, INJURED, RETIRED"]
}

Table jockey_certs { 
  id int [pk, increment]
  jockey_id int [ref: > jockeys.user_id] // jockeys <has> jockey_certs
  cert_name varchar [not null]
  cert_image_url varchar [note: "lưu nhị phân vào DB"]
  issued_at date
}

```

<a id="section-4"></a>

<div style="border-left: 8px solid #EF476F; background: #FFEAF0; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #EF476F;">🔴 4. LUỒNG ĐĂNG KÝ ĐỘI ĐUA 2 GIAI ĐOẠN &amp; KIỂM TRA SỨC KHỎE (MainFlow)</h2>
</div>

```dbml
// =====================================================================
// 4. LUỒNG ĐĂNG KÝ ĐỘI ĐUA 2 GIAI ĐOẠN & KIỂM TRA SỨC KHỎE (MainFlow)
// =====================================================================

Table registration_forms {
  id int [pk, increment]
  owner_id int [ref: > horse_owners.user_id]       // horse_owners <create> REGISTRATION_FORMS
  horse_id int [ref: > horses.id]                 // horses <registered> REGISTRATION_FORMS
  jockey_id int [ref: > jockeys.user_id]           // jockeys <accept> REGISTRATION_FORMS
  tournament_id int [ref: > tournaments.id]       // Giai đoạn 1: Bắt buộc chọn đăng ký vào GIẢI ĐẤU trước
  race_id int [ref: > races.id, null]             // Giai đoạn 2: Chọn đăng ký vào CUỘC ĐUA sau (nullable ban đầu)
  admin_id int [ref: > admins.user_id, null]       // ADMIN <check> REGISTRATION_FORMS để duyệt đội vào giải/trận
  status varchar [note: "PENDING, APPROVED, REJECTED, ACCEPTED"]
  created_at timestamp [default: `now()`]
}

Table health_checks {
  id int [pk, increment]
  registration_form_id int [unique, ref: - registration_forms.id] // REGISTRATION_FORMS <take> HEALTH_CHECKS (1-1)
  doctor_id int [ref: > doctors.user_id] // doctors <realize> HEALTH_CHECKS (Bác sĩ được chỉ định bởi Admin)
  status varchar [note: "PASSED, FAILED"]
  medical_notes text [note: "Lưu vết chấn thương/lý do loại đội đua trước giờ chạy 24h"]
  check_date timestamp [default: `now()`]
}

```

<a id="section-5"></a>

<div style="border-left: 8px solid #118AB2; background: #E8F7FC; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #118AB2;">🔵 5. PHÂN HỆ VÍ ĐIỆN TỬ VÀ HOÁ ĐƠN GIẢI NGÂN (Transactions &amp; Wallets)</h2>
</div>

```dbml
// =====================================================================
// 5. PHÂN HỆ VÍ ĐIỆN TỬ VÀ HOÁ ĐƠN GIẢI NGÂN (Transactions & Wallets)
// =====================================================================

Table wallets {
  id int [pk, increment]
  user_id int [unique, ref: - users.id] // Trỏ về users.id - nhu nay moi ko loi (co file g.thich)
  balance int [default: 50, note: "Cấp 1 số lượng Points nhất định khi tạo tài khoản Spectator"]
  updated_at timestamp
  //... (thieu gi thi bo sung vao)
}

Table transactions {
  id int [pk, increment]
  wallet_id int [ref: > wallets.id] // wallet <create> TRANSACTIONS
  tournament_id int [ref: > tournaments.id, null] // TRANSACTIONS <retrieved> tournaments (Hệ thống kéo thông tin giải đấu)
  race_id int [ref: > races.id, null]             // TRANSACTIONS <trigger> races (Hệ thống kéo thông tin trận đấu)
  horse_id int [ref: > horses.id, null]           // TRANSACTIONS <retrieved> horses (Hệ thống kéo thông tin ngựa chiến thắng)
  amount int [not null]
  type varchar [note: "SIGNUP_BONUS, PREDICTION_REWARD, REFUND"]
  created_at timestamp [default: `now()`]
  //... (thieu gi thi bo sung vao)
}

```

<a id="section-6"></a>

<div style="border-left: 8px solid #8338EC; background: #F4EBFF; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #8338EC;">🟣 6. PHÂN HỆ ĐƠN DỰ ĐOÁN, KẾT QUẢ VÀ ĐỔI PHẦN THƯỞNG (Gamification)</h2>
</div>

```dbml
// =====================================================================
// 6. PHÂN HỆ ĐƠN DỰ ĐOÁN, KẾT QUẢ VÀ ĐỔI PHẦN THƯỞNG (Gamification)
// =====================================================================

Table predictions {
  id int [pk, increment] // Bảng trung gian giải quyết quan hệ Nhiều - Nhiều (predict/see) giữa Spectators và Races
  spectator_id int [ref: > spectators.user_id]
  race_id int [ref: > races.id]
  predicted_horse_id int [ref: > horses.id] // Con ngựa mà khán giả tin là sẽ thắng
  points_invested int [not null]
  status varchar [note: "PENDING, WON, LOST, REFUNDED"]
  created_at timestamp [default: `now()`]
}

//CHUAN HOA LAI 

// Bảng thông tin kết quả chung (1-1 với races)
Table race_results {
  id int [pk, increment]
  race_id int [unique, ref: - races.id] // Quan hệ 1-1 với races
  referee_id int [ref: > race_referees.user_id] // Trọng tài xác nhận
  status varchar [note: "TEMPORARY, OFFICIAL"]
  created_at timestamp [default: `now()`]
}

// Bảng chi tiết thứ hạng (1-N với race_results)
Table race_placements {
  id int [pk, increment]
  race_result_id int [ref: > race_results.id] // Khóa ngoại trỏ về race_results
  registration_form_id int [ref: > registration_forms.id] // Đội đua (Ngựa + Nài)
  finish_position int [not null, note: "Vị trí về đích: 1, 2, 3..."]
  finish_time decimal [note: "Thời gian chạy về đích"]
  weigh_in_weight decimal [note: "Cân nặng sau đua để đối soát tạ"] 
  //may feild nay thi hien thi screen -> referee nhap kqua -> save DB !
}

//Bo VOUCHERS luôn. Em thấy hiện trong các flow ko có luồng xử lí áp mã voucher, tránh out-of-scope 
//thì mình ko áp vouchers nữa, số point có được sẽ được tham gia đổi quả (hay làm gì đó trực tiếp tại sân)
//tại sân sẽ có 1 thiết bị khác để check tài khoản này chưa spectator (in mind: mình sẽ là 1 module của 1 app # nữa)

```

<a id="section-7"></a>

<div style="border-left: 8px solid #2A9D8F; background: #E8F8F5; padding: 14px 18px; border-radius: 12px; margin: 18px 0 10px 0;">
  <h2 style="margin: 0; color: #2A9D8F;">🟩 7. PHÂN HỆ THÔNG BÁO (Notifications - Chuẩn hóa 3NF)</h2>
</div>

```dbml
// =====================================================================
// 7. PHÂN HỆ THÔNG BÁO (Notifications - Chuẩn hóa 3NF)
// =====================================================================

Table notifications {
  id int [pk, increment]
  sender_id int [ref: > users.id, note: "Người hoặc hệ thống gửi thông báo"] // users <create> notifications
  title varchar [not null]
  content text [not null]
  created_at timestamp [default: `now()`]
}

Table notification_recipients {
  id int [pk, increment]
  notification_id int [ref: > notifications.id] // notifications <has> recipients
  recipient_id int [ref: > users.id] // users <receive> notifications
  status varchar [not null, default: "None", note: "Apccept, Reject, None"]
  read_at timestamp [null, note: "Thời điểm người dùng click đọc thông báo"]
  }
```

