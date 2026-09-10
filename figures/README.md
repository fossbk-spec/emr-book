# Quy Chuẩn Quản Lý Hình Vẽ SVG Sách EMR

Thư mục này quản lý toàn bộ hình vẽ định dạng Vector SVG chất lượng cao cho từng chương của sách:

```
docs/public/figures/
├── ch01/
│   ├── fig_01_01_ten_hinh_mo_ta.svg
│   └── fig_01_02_ten_hinh_mo_ta.svg
├── ch02/
│   ├── fig_02_01_ten_hinh_mo_ta.svg
│   └── ...
```

## Template Đặt Tên Chuẩn (Naming Convention):
* Cấu trúc: `fig_{chương}_{số_thứ_tự}_{tên_rút_gọn_không_dấu}.svg`
* Ví dụ:
  - Chương 1 Hình 1: `fig_01_01_quy_trinh_lam_sang_bpmn.svg`
  - Chương 2 Hình 3: `fig_02_03_so_do_eav_csdl.svg`
  - Chương 3 Hình 2: `fig_03_02_cau_truc_fhir_resource.svg`

## Cú Pháp Nhúng Trong Markdown:
```markdown
![Hình 1.1: Quy trình lâm sàng nội trú BPMN 2.0](/figures/ch01/fig_01_01_quy_trinh_lam_sang_bpmn.svg)
*Hình 1.1: Quy trình tiếp nhận và xử lý bệnh án nội trú theo chuẩn BPMN 2.0.*
```
