# Day 16 · Đề B · Tìm tình huống hiếm từ mô tả

Biến mô tả tình huống thành tiêu chí để kiểm từng kết quả tìm kiếm. So sánh hai cách tìm trên cùng kho. Đây là bài làm theo nhóm.

## Nộp bài theo 4 bước

1. Sao chép cả thư mục mẫu của đề B. Giữ nguyên tên tệp và tiêu đề cột CSV.
2. Mở `submission.json`. Điền mã nhóm vào `group_id` và cấu hình thử nghiệm vào mục `protocol`. Giữ nguyên `schema` và `track`. Đổi `status` thành `completed` nếu đã hoàn thành, hoặc `partial` nếu nộp phần đã làm. Với bài chạy lỗi, ghi bước lỗi, log và hướng sửa trong báo cáo.
3. Điền `data_manifest.csv` và các bảng trong `evidence/` rồi lưu CSV dạng UTF-8. Hoàn thành phần **Khung báo cáo nộp bài** bên dưới.
4. Chuẩn bị một link repo hoặc notebook mà người chấm có quyền xem. Đặt README, JSON và CSV cùng bài nộp. Nếu dùng notebook, đính kèm hoặc liên kết tới các tệp minh chứng từ notebook. Xem thông báo của Lab Coach về kênh nộp, thời hạn và ai cần gửi link.

## Cách làm và ghi kết quả

- Viết tình huống trong `protocol.scenario` và cách xác nhận một kết quả đúng trong `protocol.verification_rule`. Chọn `image` hoặc `clip` cho `evaluation_unit`. Dùng clip nếu tiêu chí đòi bằng chứng theo thời gian.
- Điền `evidence/selected.csv` với `method=baseline` cho cách tìm đơn giản và `method=proposed` cho cách của nhóm. Dùng cùng kho và cùng `K` (số kết quả cần kiểm mỗi cách). Đánh `rank` từ 1 đến `K` cho mỗi cách.
- Kiểm thủ công từng kết quả. Điền `verified=true` nếu đúng tình huống và `false` nếu đã kiểm và kết quả sai. Một mẫu xuất hiện ở cả hai danh sách dùng cùng kết quả xác minh.
- Tính **precision@K = số kết quả đúng trong K kết quả đầu ÷ K**. Ghi tử số, mẫu số, số nhóm cảnh và một ví dụ sai. Nếu chưa xác minh đủ K, nộp các dòng đã kiểm và ghi rõ phần còn thiếu.

## Các cột dễ nhầm

| Trường | Cách điền |
| --- | --- |
| `group_id` | Trong `submission.json` là mã **nhóm học viên**. Trong `data_manifest.csv` là mã **cảnh, chuyến, phiên thu hoặc người tham gia** dùng để gom mẫu liên quan. Dùng `unknown` khi chưa xác định. |
| `sample_id`, `source_item_id` | `sample_id` là mã nhóm đặt để nối manifest với các bảng minh chứng. `source_item_id` là mã mẫu tại nguồn. |
| `role` | `train` = huấn luyện, `dev` = phát triển, `pool` = kho ứng viên hoặc nguồn đang phân tích, `test` = kiểm tra độc lập, `excluded` = loại khỏi thử nghiệm. Mẫu trong danh sách đã chọn phải thuộc `pool`. Tách các nhóm mẫu liên quan khi chúng thuộc những tập cần độc lập. |
| Quyền sử dụng | Ghi nguồn, URL, giấy phép hoặc điều khoản dùng, mục đích dùng, ngày và người kiểm quyền. `rights_status` dùng `allowed`, `review` hoặc `blocked`. `share_allowed` dùng `yes`, `no` hoặc `review`. Đưa mẫu chưa rõ quyền dùng vào `excluded`. Chỉ chia sẻ tư liệu gốc khi có quyền chia sẻ. |
| `seed`, `reference` | `seed` là số nguyên để có thể lặp lại lựa chọn ngẫu nhiên. Dùng `null` cho cách chạy tất định. `reference` ghi vị trí bằng chứng đã kiểm trong báo cáo hoặc tệp được phép chia sẻ. Các cờ trong CSV dùng `true` hoặc `false`. |

## Ví dụ điền mẫu

Các ID, số liệu và nguồn dưới đây là dữ liệu giả lập. Khi nộp, thay bằng dữ liệu của nhóm.

`submission.json`

```json
{
  "schema": "day16-codex-v1",
  "group_id": "NHOM-DEMO",
  "track": "B",
  "status": "completed",
  "protocol": {
    "pool": "kho-demo-v1",
    "evaluation_unit": "clip",
    "baseline": {
      "name": "Lọc theo metadata",
      "seed": null
    },
    "proposed": {
      "name": "Tìm theo mô tả",
      "seed": null
    },
    "split_rule": "Chốt kho clip trước khi tìm.",
    "verification_rule": "Xem từng clip và xác minh người đi bộ di chuyển từ bên này sang bên kia đường.",
    "k": 2,
    "scenario": "Một người đi bộ băng qua đường."
  }
}
```

`data_manifest.csv` minh họa một dòng. Thêm một dòng cho mỗi mẫu dùng trong các bảng minh chứng.

```csv
sample_id,source_name,source_url,source_version,source_item_id,access_date,license_ref,rights_status,approved_use,rights_checked_on,rights_checked_by,share_allowed,transformations,checksum,role,group_id
clip-01,DuLieuDemo,https://example.org/day16-demo,v1,goc-01,2026-11-29,Giay-phep-demo,allowed,lab,2026-11-29,Nguoi-kiem-demo,no,none,,pool,scene-01
```

`evidence/selected.csv`

```csv
method,rank,sample_id,verified,reference
baseline,1,clip-02,false,README.md
baseline,2,clip-03,true,README.md
proposed,1,clip-01,true,README.md
proposed,2,clip-03,true,README.md
```

Kết quả ví dụ: precision@2 của đối chứng là **1/2 (50%)** và của cách nhóm đề xuất là **2/2 (100%)**.

## Khung báo cáo nộp bài

Điền nội dung thật dưới từng mục sau.

### Vấn đề và nghiên cứu

**Phạm vi:** tìm ảnh "phố đông về đêm" (đường phố ngoài trời vào ban đêm, có người đi bộ và phương tiện giao thông) trong kho COCO val2017.

**Giả thuyết:** nhãn COCO chỉ cho biết ảnh *có* người và phương tiện, không có thông tin thời điểm chụp, nên tìm theo metadata không phân biệt được ngày và đêm. Giữ nguyên bộ lọc metadata nhưng xếp hạng lại bằng CLIP zero-shot (so khớp ảnh với mô tả "phố đêm") kết hợp độ tối của ảnh sẽ cho precision@K cao hơn ở cùng K.

**Tài liệu đã đọc:**
- Radford et al. (2021), *Learning Transferable Visual Models From Natural Language Supervision* (CLIP): mô hình học chung ảnh và văn bản, cho phép phân loại zero-shot bằng câu mô tả mà không cần huấn luyện lại.
- Lin et al. (2014), *Microsoft COCO: Common Objects in Context*: mô tả 80 lớp đối tượng, cách gán nhãn và giấy phép của kho.

**Lý do chọn phương pháp:** CLIP ViT-B/32 chạy nhanh trên GPU Colab, không cần gán nhãn thêm, và hiểu được khái niệm "ban đêm" mà nhãn COCO không có. Độ tối trung bình của ảnh (kênh V trong HSV) là tín hiệu đơn giản bổ trợ cho "ban đêm".

### Dữ liệu và quyền sử dụng

- **Kho (pool):** `coco-val2017-5000-v1`, gồm 5.000 ảnh COCO 2017 val, chốt trước khi tìm.
- **Bộ ứng viên chung cho hai cách:** 595 ảnh có ≥ 1 người, ≥ 1 phương tiện (car, bus, truck, motorcycle, bicycle) và có giấy phép.
- **Mẫu dùng trong minh chứng:** 40 ảnh (20 baseline + 20 proposed, không trùng nhau), thuộc 40 nhóm cảnh khác nhau. Ảnh gần trùng được gom bằng pHash, khoảng cách Hamming ≤ 8; không phát hiện ảnh gần trùng nào.
- **Đơn vị đánh giá:** ảnh tĩnh.
- **Cách chia tập:** toàn bộ mẫu trong minh chứng có `role=pool`. Không huấn luyện mô hình; prompt CLIP và trọng số 0,7/0,3 được chốt trước khi chấm, không tinh chỉnh theo kết quả chấm.
- **Quyền dữ liệu:** nhãn COCO theo CC BY 4.0. Ảnh gốc từ Flickr, mỗi ảnh có một giấy phép Creative Commons riêng (ghi ở cột `license_ref`); ảnh không có giấy phép bị loại. Mục đích dùng: học tập (`approved_use=lab`). Repo không chứa ảnh gốc, chỉ có ID ảnh và checksum SHA-256. Ảnh có giấy phép NonCommercial hoặc NoDerivs được đánh `share_allowed=review`.
- **Quyền mô hình:** CLIP `openai/clip-vit-base-patch32`, giấy phép MIT.
- **Người kiểm quyền:** Huỳnh Nhật Quang, ngày 2026-11-30.
- **Giới hạn:** COCO không thu thập riêng cảnh đêm, nên số ảnh phố đêm trong kho ít. 39/40 ảnh được chấm có thời tiết khô (1 ảnh không rõ), nên kết quả chưa phản ánh điều kiện mưa hoặc sương mù.

### Cài đặt và chạy lại

- **Notebook:** https://colab.research.google.com/drive/1kj7anHqqIEo6-hGCMyaFG2pj3jCypY06
- **Thư mục minh chứng:** https://drive.google.com/drive/folders/1hon0SgBf70RYPcY_dLUUdOoxDmC5HC_D?usp=drive_link
- **Môi trường:** Google Colab, GPU T4, Python 3; danh sách thư viện trong `requirements.txt` (torch, transformers, pandas, numpy, pillow, imagehash, ipywidgets, matplotlib).
- **Dữ liệu:** `val2017.zip` và `annotations_trainval2017.zip` từ trang COCO, tải trong ô 3.
- **Thứ tự chạy:**
  1. Ô 1: kết nối Drive, cài `imagehash`.
  2. Ô 2: cấu hình (K = 20) và luật chấm.
  3. Ô 3: tải COCO val2017.
  4. Ô 4: đọc metadata, giấy phép, tạo 595 ứng viên.
  5. Ô 5: baseline.
  6. Ô 6: proposed (CLIP + độ tối).
  7. Ô 7: chấm mù.
  8. Ô 8A: xuất `selected.csv`, `data_manifest.csv`.
  9. Ô 8B: precision@K và phân tích lỗi.
- **Bước chạy lại khi demo:** chạy ô 8B để tính lại precision@K từ `work/review_detail.csv`; kết quả trùng với bảng bên dưới.

### Đối chứng và kết quả

- **Baseline:** lọc metadata COCO (≥ 1 người, ≥ 1 phương tiện), xếp theo tổng số người và phương tiện giảm dần (tất định, `seed = null`).
- **Proposed:** cùng 595 ứng viên, xếp theo điểm = 0,7 × xác suất "phố đêm" của CLIP + 0,3 × (1 − độ sáng trung bình), tất định.
- **Điều kiện so sánh:** cùng kho, cùng bộ ứng viên, cùng K = 20. Chấm mù: trộn hai danh sách theo seed 2026 và ẩn tên cách.
- **Tiêu chí đúng:** ảnh phải đạt đủ 5 tiêu chí: thời điểm (ban đêm), bối cảnh (đường phố ngoài trời), người đi bộ, phương tiện, độ đông (≥ 3 người và/hoặc phương tiện).

| Cách | precision@10 | precision@20 | Số nhóm cảnh (top 20) |
|---|---|---|---|
| Baseline | 0/10 (0%) | **1/20 (5%)** | 20 |
| Proposed | 2/10 (20%) | **11/20 (55%)** | 20 |

**Đơn vị đếm:** ảnh.

**Nhận xét:** proposed cao hơn baseline 10 ảnh đúng ở K = 20. Ảnh đúng duy nhất của baseline nằm ở hạng 18 (`img-000000336658`). Ảnh đúng của proposed dồn ở giữa danh sách: hạng 11–19 đúng cả 9/9 ảnh, trong khi hạng 1–5 sai cả 5.

**Bằng chứng:** `evidence/selected.csv`, `data_manifest.csv`, `work/review_detail.csv` (kết quả từng tiêu chí và thời tiết của 40 ảnh), `work/precision.csv`, `work/figures/baseline_top10.png`, `work/figures/proposed_top10.png`.

### Phân tích lỗi và bước tiếp theo

**Số lần trượt theo tiêu chí** (một ảnh có thể trượt nhiều tiêu chí):

| Cách | Số ảnh sai | thoi_diem | boi_canh | nguoi_di_bo | phuong_tien | dong |
|---|---|---|---|---|---|---|
| Baseline | 19/20 | **19** | 2 | 0 | 0 | 0 |
| Proposed | 9/20 | 2 | 0 | 1 | 0 | **8** |

**Baseline:** cả 19 ảnh sai đều là ảnh **ban ngày**; 2 ảnh trong số đó còn không phải bối cảnh đường phố (`img-000000433515`, `img-000000432898`). Ví dụ `img-000000210273` (hạng 1) có rất nhiều người và xe nhưng chụp ban ngày. Điều này xác nhận giả thuyết: metadata tìm đúng "đông" (0 lần trượt tiêu chí `dong`) nhưng hoàn toàn không biết "đêm".

**Proposed:** lỗi chính chuyển sang **độ đông** (8/9 ảnh sai).
- Ca sai điển hình `img-000000255749` (hạng 1): đúng là phố đêm, có người và xe, nhưng thưa, không đạt ≥ 3 đối tượng. Hạng 2, 3, 5 có cùng lỗi.
- Nguyên nhân: thành phần độ tối (30% trọng số) và prompt "at night" đẩy các cảnh **rất tối, ít đối tượng** lên đầu; điểm xếp hạng không có thành phần nào đo độ đông.
- Các lỗi khác: 2 ảnh không phải ban đêm (`img-000000545219` hạng 4, `img-000000194875` hạng 20), có thể là ảnh tối hoặc chạng vạng mà CLIP nhầm là đêm; 1 ảnh không có người đi bộ (`img-000000410712`).

**Giới hạn:**
- K = 20 là mẫu nhỏ, kết quả có độ dao động lớn.
- Kho COCO có ít ảnh phố đêm.
- Chỉ đo precision, chưa đo recall (số ảnh phố đêm bị bỏ sót).
- Ảnh tĩnh không cho biết xe đang chạy hay đỗ.
- Trọng số 0,7/0,3 chưa được kiểm trên tập dev riêng.
- Mỗi ảnh chỉ có một người chấm.

**Bước tiếp theo:**
1. Thêm thành phần độ đông vào điểm, ví dụ score = điểm đêm × min(số người + phương tiện, 10)/10. Nhãn COCO đã có sẵn số đối tượng, nên cách kết hợp này dự kiến sửa phần lớn lỗi ở top 5.
2. Thêm prompt phân biệt "dusk / dark indoor" để giảm nhầm ảnh không phải ban đêm.
3. Chọn trọng số trên một tập dev riêng.
4. Thử trên BDD100K, bộ này có nhãn thời điểm trong ngày để đối chiếu tự động.
5. Cho người thứ hai chấm lại một phần mẫu để đo độ đồng thuận.

### Demo và đóng góp

| Thành viên | Phần việc |
|---|---|
| Huỳnh Nhật Quang | Triển khai notebook ((baseline và CLIP), kiểm quyền |
| Võ Khắc Xuân Nguyên | Chọn tài liệu, Tải dữ liệu, luật chấm |
| Nguyễn Xuân Khánh | chấm thủ công, phân tích lỗi |
| Trương Thành Đức | Xuất minh chứng,viết báo cáo |

**Demo:** chạy ô 8B ra bảng precision@K, mở `selected.csv` để đối chiếu hạng và kết quả. Giải thích ca sai `img-000000255749`: proposed xếp hạng 1 vì ảnh tối và đúng cảnh phố đêm, nhưng chỉ có vài người và xe, nên trượt tiêu chí "đông". Điều này cho thấy điểm xếp hạng cần thêm thành phần độ đông.
