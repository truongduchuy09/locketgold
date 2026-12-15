# tdhlocket

Module Locket (Gold / RevenueCat + RemoteConfig) cho **Shadowrocket** — bản đóng gói lại, đổi tên thành `tdhlocket`.

Gốc script: **Crack By LuongThanhAnh**. Bản này chỉ repack + đổi tên + thêm hướng dẫn cài.

---

## 1. Trong zip có gì

```
tdhlocket/
├── tdhlocket.sgmodule            ← module chính (dùng cái này, script load từ link gốc → chạy ngay)
├── tdhlocket-selfhost.sgmodule   ← bản tự chứa (script load từ repo của bạn, cần thay YOUR_USER/YOUR_REPO)
├── tdhlocket.conf                ← snippet MITM + Script, cho ai muốn dán vào file .conf
├── scripts/
│   ├── locket_remote.js          ← sửa RemoteConfig: mở feature, video 60s, caption
│   ├── revenuecat_req.js         ← xoá header ETag (chống cache)
│   └── revenuecat_resp.js        ← giả lập subscriber Gold (hạn 9999)
└── README.md
```

---

## 2. Up lên GitHub

1. Tạo repo **public**, tên ví dụ `tdhlocket`.
2. Giải nén, up **nguyên cấu trúc thư mục** lên repo (kéo-thả được cả folder trên web GitHub):
   - `tdhlocket.sgmodule` ở **gốc repo**
   - folder `scripts/` giữ nguyên 3 file bên trong
3. Lấy link raw của module:
   ```
   https://raw.githubusercontent.com/<USER>/<REPO>/main/tdhlocket.sgmodule
   ```
   (nhánh mặc định là `main`, nếu repo bạn là `master` thì đổi lại)

> ⚠️ Up file **.zip** lên GitHub thì Shadowrocket **không đọc được** — link raw phải trỏ thẳng vào file `.sgmodule`. Zip chỉ để lưu trữ/chia sẻ.

---

## 3. Cài vào Shadowrocket

**Cách A — thêm bằng URL (khuyến nghị)**

1. Copy link raw ở bước 2.
2. Mở Shadowrocket → tab **Mô-đun / Modules** → nút **+** (góc trên phải) → dán link → **Tải về / Download**.
3. Module hiện trong danh sách → bật công tắc cho nó.

**Cách B — thêm bằng file**

1. Lưu `tdhlocket.sgmodule` vào app **Files** trên iPhone.
2. Nhấn giữ file → **Chia sẻ** → chọn **Shadowrocket** → nó tự thêm vào Mô-đun.

**Cách C — dán tay (nếu mạng chặn link raw)**

Mô-đun → **+** → dán nội dung file `tdhlocket.sgmodule` → Lưu.

---

## 4. Bắt buộc: bật MITM + cài chứng chỉ (không làm bước này = không có tác dụng)

1. Shadowrocket → **Cài đặt / Settings**:
   - Bật **MITM** (HTTPS Decryption)
   - Bật **Script** / **Rewrite**
2. Trong phần chứng chỉ: bấm **Tạo CA / Generate new CA** rồi **Cài chứng chỉ / Install CA Certificate** → iOS sẽ hỏi cài profile → **Cho phép / Allow** → nhập mật khẩu máy.
3. Ra ngoài iOS: **Cài đặt → Cài đặt chung → VPN & Thiết bị → Cài profile** đã tải về.
4. Vẫn trong iOS: **Cài đặt → Cài đặt chung → Giới thiệu → Cài đặt tin cậy chứng chỉ** → bật công tắc cho chứng chỉ Shadowrocket.
5. Kiểm tra trong Shadowrocket phần MITM đã có hostname:
   ```
   api.revenuecat.com, firebaseremoteconfig.googleapis.com
   ```
   (module tự append vào, nếu thiếu thì thêm tay)

---

## 5. Kích hoạt

1. Bật VPN Shadowrocket (biểu tượng trên cùng, phải xanh).
2. **Tắt hẳn Locket** (vuốt lên kill app, không chỉ bấm home).
3. Mở lại Locket → vào phần **Gold / Premium**.

Nếu vẫn chưa ăn:

- Tắt/bật lại module rồi mở lại app.
- Đăng xuất → đăng nhập lại trong Locket (để app gọi lại RevenueCat với header mới).
- Vào **Cài đặt của iOS → Locket → Xoá dữ liệu** (offload) rồi mở lại.
- Kiểm tra Shadowrocket đang chạy **Global / Toàn cầu** để chắc chắn request đi qua proxy.
- Nếu trước đó bạn từng cài module crack khác của Locket → xoá hết, tránh 2 script đánh nhau.

---

## 6. Muốn tự chứa (không phụ thuộc repo của tác giả gốc)

Repo gốc có thể bị xoá bất cứ lúc nào → script sẽ chết. Để tự chủ:

1. Up cả folder `scripts/` lên repo của bạn (đã có sẵn trong zip).
2. Mở `tdhlocket-selfhost.sgmodule`, thay:
   ```
   YOUR_USER → tên GitHub của bạn
   YOUR_REPO → tên repo
   ```
3. Up file đó lên repo, dùng link raw của **nó** thay cho `tdhlocket.sgmodule`.

Xong: module + script đều nằm trong repo bạn, không sợ ai xoá.

---

## 7. Lưu ý

- Chỉ dùng cho tài khoản của bạn. Đừng bán lại / chia sẻ công khai dưới dạng trả phí.
- Đây là can thiệp vào traffic của app thứ ba — có thể bị app cập nhật chặn bất cứ lúc nào, khi đó phải chờ script cập nhật.
- Mình không sở hữu code trong `scripts/` — credit thuộc **LuongThanhAnh** và **nguyencongan**.
