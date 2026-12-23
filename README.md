# Quy hoạch tổng thể TP.HCM 2025–2050, tầm nhìn 100 năm

Kho này lưu dữ liệu và hai trang trực quan hóa Quy hoạch tổng thể TP.HCM (sau sắp xếp với Bình Dương và Bà Rịa – Vũng Tàu cũ):

- **`sa-ban-3d/`** – sa bàn 3D gồm 168 phường, xã, 10 vùng, 5 cực, 5 vệ tinh, mạng giao thông và 6 lớp bản vẽ gốc phủ lên bản đồ.
- **`so-do-tu-duy/`** – sơ đồ tư duy tương tác: bấm vào một nhánh để mở các nhánh con, kèm thẻ chi tiết, biểu đồ và nguồn.
- **`data/`** – dữ liệu đã làm sạch (GeoJSON, JSON) để dùng lại trong GIS hoặc ứng dụng khác.

*English summary: datasets and two interactive visualisations (a 3D map and a click-to-expand mind map) of Ho Chi Minh City's 2025–2050 master plan with a 100-year vision. All text is in Vietnamese.*

## Xem trang

Hai trang là HTML tĩnh, đọc dữ liệu bằng đường dẫn tương đối, nên chạy được trên GitHub Pages hoặc một máy chủ tĩnh bất kỳ. Mở trực tiếp bằng `file://` sẽ không tải được dữ liệu.

```bash
python3 -m http.server 8000
# mở http://localhost:8000/sa-ban-3d/ và http://localhost:8000/so-do-tu-duy/
```

Thư viện MapLibre GL, D3 và phông Be Vietnam Pro được tải từ CDN.

## Cấu trúc dữ liệu (`data/`)

| Tệp | Nội dung |
|---|---|
| `phuong-xa.geojson` | 168 phường, xã, đặc khu. Thuộc tính: `ten`, `don_vi_cu`, `tinh_cu`, `vung` (1–10), `cuc` (1–5), `ve_tinh` (1–5), `dien_tich_km2` |
| `vung-cuc-ve-tinh.geojson` | Ranh gộp của từng vùng, cực, vệ tinh (`loai`, `so`) |
| `ranh-gioi-thanh-pho.geojson` | Đường ranh giới thành phố |
| `giao-thong/cao-toc-vanh-dai.geojson` | Mạng cao tốc, vành đai số hóa từ bản vẽ 07 |
| `giao-thong/duong-sat.geojson` | Mạng đường sắt quốc gia, liên vùng số hóa từ bản vẽ 08 |
| `giao-thong/ma-tuyen-cao-toc.geojson` | Vị trí nhãn mã tuyến (CT01…CT41, VĐ2…VĐ5) theo bản vẽ 07 |
| `giao-thong/dau-moi.geojson` | Sân bay, cảng biển, ga, trung tâm logistics, cảng cạn |
| `giao-thong/tuyen-ve-tay.geojson` | Metro số 1 và tuyến vượt biển Cần Giờ – Vũng Tàu |
| `noi-dung/cuc-ve-tinh-vung.json` | Mô tả 5 cực, 5 vệ tinh, 5 liên kết, 10 vùng (diện tích, dân số), đầu mối hạ tầng |
| `noi-dung/so-do-tu-duy.json` | Toàn bộ nội dung cây sơ đồ tư duy |
| `ban-ve/toa-do-lop-phu.json` | Tọa độ 4 góc để phủ 6 bản vẽ gốc (`sa-ban-3d/data/ov/*.webp`) lên bản đồ |

Hệ tọa độ: WGS84 (EPSG:4326), thứ tự `[kinh độ, vĩ độ]`.

`sa-ban-3d/data/hcm.json` là bản gộp riêng cho sa bàn. Trong tệp này, Côn Đảo được dời lại gần đất liền để hiển thị. Các tệp trong `data/` dùng tọa độ thật.

## Nguồn

- Nghị quyết 123/NQ-HĐND ngày 30/10/2026 của HĐND TP.HCM
- Quyết định 7308/QĐ-UBND ngày 31/10/2026 của UBND TP.HCM phê duyệt quy hoạch
- Kế hoạch 643/KH-UBND ngày 16/11/2026 về công bố quy hoạch
- Hồ sơ bản vẽ quy hoạch, các tờ 01–26 (tư vấn VIUP – BCG – Nikken Sekkei)

## Độ chính xác và lưu ý

- Mỗi phường, xã được xếp vào vùng theo màu trên bản vẽ 17. Diện tích từng vùng khớp QĐ 7308, sai lệch dưới 1%. Riêng vùng 7 (Cần Giờ) thấp hơn vì ranh giới không tính mặt nước.
- **Vùng 6:** văn bản QĐ ghi vùng 6 gồm cả Hóc Môn – Củ Chi, còn bản vẽ 17 xếp hai nơi này vào vùng 3 (3B). Dữ liệu ở đây theo bản vẽ.
- Số thứ tự 5 cực lấy theo bản vẽ 19 (1 Lõi, 2 Đông, 3 Tây, 4 Bắc, 5 Nam), vì văn bản QĐ không đánh số.
- Ranh cực, vệ tinh được gán theo địa danh nêu trong QĐ, chỉ để tham khảo.
- Mạng giao thông và lớp bản vẽ gốc được khớp tọa độ từ ảnh bản vẽ, sai số khoảng vài trăm mét.
- Vị trí cảng cạn và sân bay chuyên dùng là tham khảo, vì bản vẽ không ghi rõ. Tuyến CT33 chỉ có mã trên bản vẽ, chưa rõ tên.
- Ranh giới chính thức theo hồ sơ quy hoạch được phê duyệt và đóng dấu.
