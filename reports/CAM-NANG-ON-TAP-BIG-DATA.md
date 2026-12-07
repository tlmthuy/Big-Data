# Cẩm nang ôn tập và vấn đáp đồ án Big Data

**Đề tài:** Gợi ý sản phẩm tiếp theo theo phiên mua sắm.

**Dành cho:** Cả nhóm. Phần lý thuyết viết bằng tiếng Việt, phần luyện nói có câu hỏi và câu trả lời tiếng Anh. Số liệu lấy từ gói TV2 phát hành ngày 24/11/2026 và được làm tròn khi trình bày.

## Mục lục

1. [Bài toán và ý nghĩa Big Data](#1-bài-toán-và-ý-nghĩa-big-data)
2. [Dữ liệu và tiền xử lý](#2-dữ-liệu-và-tiền-xử-lý)
3. [Ba mô hình](#3-ba-mô-hình)
4. [Quy trình đánh giá](#4-quy-trình-đánh-giá)
5. [Hạ tầng và cách đo hiệu năng](#5-hạ-tầng-và-cách-đo-hiệu-năng)
6. [Thực nghiệm E1–E5](#6-thực-nghiệm-e1e5)
7. [Demo và truy vết kết quả](#7-demo-và-truy-vết-kết-quả)
8. [Ngân hàng câu hỏi vấn đáp](#8-ngân-hàng-câu-hỏi-vấn-đáp)
9. [Bài tập tính tay và diễn tập](#9-bài-tập-tính-tay-và-diễn-tập)

## 1. Bài toán và ý nghĩa Big Data

### Nhớ trong 60 giây

Nhóm dự đoán **sản phẩm được tương tác tiếp theo trong một phiên** từ thứ tự sản phẩm đã tương tác. Nhóm lấy mẫu theo phiên trên tuần đầu tháng 10/2019, xây chuỗi dài tối đa 20 item gồm cả target và so sánh Popularity, GRU, XLNet trên cùng test set ở E1. Ngoài Recall@20 và NDCG@20, nhóm đo thời gian đọc, tiền xử lý, huấn luyện, đánh giá và lấy mẫu bộ nhớ. Kết quả đáng nhớ là XLNet đạt điểm cao nhất trong E1, Popularity có chi phí thấp nhất, còn bước chậm nhất chuyển từ tiền xử lý sang huấn luyện khi tăng quy mô trong E2/E5.

### Đầu vào, nhãn và đầu ra

- **Event** là một dòng ghi tương tác của một người dùng với một sản phẩm tại một thời điểm. **Session** là nhóm event có cùng `user_session`. Một người dùng có thể có nhiều session. Nhóm dùng session ID có sẵn trong dữ liệu.
- Sau tiền xử lý, một session có dãy item `[i₁, i₂, …, iₗ]`. Khi đánh giá, **prefix** là `[i₁, …, iₗ₋₁]`, **target** là `iₗ`. Với giới hạn 20 item, prefix đánh giá dài từ 1 đến 19.
- Mô hình cho điểm các ứng viên và xuất tối đa 20 sản phẩm thực, theo thứ tự giảm dần. Chỉ một item quan sát được làm nhãn cho mỗi session đánh giá. Một sản phẩm khác trong top-20 vẫn có thể phù hợp với người dùng, nhưng log offline không cho phép xác nhận điều đó.
- Gợi ý theo phiên phản ánh ý định ngắn hạn. Cùng người dùng có thể xem áo trong phiên này và tìm giày trong phiên sau. Nhóm dùng chuỗi ID sản phẩm để mô hình hóa ngữ cảnh hiện tại. Một item có thể quay lại sau các item khác, ví dụ `A → B → A`.

### Liên hệ 5V

| Đặc trưng | Dẫn chứng trong đồ án |
| --- | --- |
| Volume | CSV tháng có 42.448.764 dòng. Quần thể dùng lấy mẫu trong tuần có 8.829.314 event. Các mức 10–100% giúp đo chi phí theo quy mô. |
| Velocity | Event có thứ tự theo thời gian. Nhóm mô phỏng cập nhật theo partition và đánh giá ở partition kế tiếp. Dữ liệu đầu vào là log lịch sử và pipeline chạy theo lô. |
| Variety | Log có timestamp, ID, loại hành vi, giá, danh mục, thương hiệu. Ba baseline so sánh dùng ID sản phẩm. Các cột còn lại phục vụ audit hoặc ETL. |
| Veracity | Nhóm kiểm tra schema, missing, session null, timestamp, lặp liên tiếp và thứ tự. Cleanup làm thay đổi cơ cấu loại event, nên phải giải thích ảnh hưởng lên bài toán. |
| Value | Xếp hạng item tiếp theo phục vụ gợi ý. Thực nghiệm cho thấy sự đánh đổi giữa chất lượng gợi ý và tài nguyên. Giá trị kinh doanh như conversion cần một thiết kế đánh giá riêng. |

Đề bài môn học cho phép dùng subset và tái sử dụng thuật toán. Phần nhóm thực hiện gồm lấy mẫu theo session, chuyển pipeline sang artifact của nhóm, thêm Popularity và protocol chung, thiết kế E1–E5, ghi log và phân tích. Buổi bảo vệ có **15 phút trình bày và 5 phút Q&A**. Báo cáo, slide và phần trình bày dùng tiếng Anh. [Yêu cầu môn học](../docs/course_requirements.txt) · [Quyết định của nhóm](../AGENTS.md)

## 2. Dữ liệu và tiền xử lý

### 2.1. Nguồn và phạm vi

Nhóm dùng `2019-Oct.csv` từ bộ *eCommerce Behavior Data from Multi-Category Store*. Cửa sổ chính thức là **[01/10/2019 00:00:00, 08/10/2019 00:00:00) UTC**, giữ `view`, `cart`, `purchase` và bỏ dòng thiếu `user_session`. Audit tuần trước khi bỏ session null có 8.829.315 dòng. Quần thể hợp lệ dùng sampling còn 8.829.314 event và 1.877.365 session.

| Cột | Vai trò |
| --- | --- |
| `event_time` | Chuẩn hóa UTC, sắp thứ tự, tính first-seen và gán partition. |
| `user_session`, `user_id` | Session ID để lấy mẫu và gom chuỗi. User ID để thống kê số người dùng. |
| `product_id` | Định danh item, làm sạch lặp, mã hóa, tạo chuỗi và tra ngược gợi ý. |
| `event_type` | Phân loại view/cart/purchase, thống kê cơ cấu hành vi. |
| `category_id`, `category_code`, `brand`, `price` | Mô tả item, audit và xây feature theo workflow tham chiếu. |

[Dataset](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) · [Data dictionary](../docs/data_dictionary.md) · [Raw audit](../docs/raw_audit.md)

### 2.2. Lấy mẫu nguyên session bằng stable hash

1. Ghép chuỗi `42:<user_session gốc>`, mã hóa UTF-8 và tính SHA-256.
2. Đọc 8 byte đầu digest thành số nguyên không dấu big-endian `h`.
3. Với mức `p%`, chọn session nếu `h < floor(p × 2⁶⁴ / 100)`. Giữ mọi event hợp lệ của session **trong cửa sổ tuần**.

Cùng hàm hash và seed tạo các tập lồng nhau `10% ⊆ 25% ⊆ 50% ⊆ 100%`. Cùng ID và rule cho cùng quyết định lấy mẫu. Tỷ lệ là ngưỡng kỳ vọng theo session. Session có độ dài khác nhau nên tỷ lệ event phải tính riêng, và người dùng có nhiều session có nhiều cơ hội xuất hiện hơn. Lấy từng dòng có thể làm mất item trung gian hoặc biến một item khác thành target. **Seed 42 dùng sampling, seed 1 dùng GPU split và là seed cấu hình model trong các run công bố.**

| Ngưỡng | Raw session | Tỷ lệ session thực | Raw event | Tỷ lệ event thực | Raw user | Cleaned event | Chuỗi hợp lệ | Item trong catalog |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10% | 187.563 | 9,9908% | 882.808 | 9,9986% | 163.847 | 638.089 | 96.433 | 63.398 |
| 25% | 469.728 | 25,0206% | 2.213.138 | 25,0658% | 356.271 | 1.601.068 | 241.715 | 87.247 |
| 50% | 938.071 | 49,9674% | 4.421.037 | 50,0723% | 601.608 | 3.197.007 | 482.239 | 103.940 |
| 100% | 1.877.365 | 100% | 8.829.314 | 100% | 957.543 | 6.390.928 | 965.304 | 118.333 |

Ở cả bốn mức, median độ dài session sau cleanup là 2, p90 là 8 và p95 là 12. Khoảng cách **total variation** của phân bố độ dài so với 100% lớn nhất khoảng 0,001824, tính bằng `0,5 × Σ|p(l) − q(l)|`. Đây là bằng chứng mô tả cho đặc trưng đã kiểm tra. Subset 10% bao phủ khoảng 53,58% item của catalog 100%. Độ phủ này phù hợp với việc có nhiều item xuất hiện ở nhiều session. Độ phủ long tail, phân bố từng nhóm người dùng và khả năng đại diện cho tháng khác vẫn cần kiểm chứng. Các subset lồng nhau nên không xem là các mẫu độc lập để suy ra ý nghĩa thống kê. [Quy tắc sampling](../docs/session_sampling.md) · [Manifest](../data/manifests/session_sampling_manifest.json) · [Phân tích theo góp ý giảng viên](tables/tv2-20261124/instructor_feedback_analysis.md)

### 2.3. Từ event đến chuỗi và các artifact

```text
2019-Oct.csv
  ├─ Nhánh tháng · DuckDB CPU → làm sạch sơ bộ → first-seen theo sản phẩm
  └─ Nhánh tuần · audit → lọc UTC và session hợp lệ → chọn nguyên session bằng hash
        → cuDF cleanup → ghép first-seen tháng
        → NVTabular fit workflow riêng theo subset và tạo feature
        → gom event theo session, sắp theo timestamp, lọc/cắt chuỗi
        → gán day_index, chia split → Parquet + schema + mapping + catalog + manifest
```

1. **Làm sạch.** Nguồn chạy chính thức E1–E3 là cleanup cuDF từ raw tuần. Sắp theo session và timestamp, loại sản phẩm lặp **liên tiếp** trong cùng session. Ví dụ `A, A, B, A` thành `A, B, A`. Với timestamp bằng nhau, thứ tự phụ thuộc runtime và thao tác nguồn. Nhóm không đặt số dòng CSV làm khóa phụ. Bản DuckDB tháng dùng cho first-seen chung, còn các artifact tuần từng tạo từ DuckDB được giữ để đối chiếu.
2. **First-seen và recency.** Tính timestamp nhỏ nhất quan sát được của từng product trong dữ liệu tháng sau xử lý sơ bộ. Ghép vào nhánh tuần để tạo độ tuổi quan sát của sản phẩm tại lúc event xảy ra, theo hiệu giữa event time và first-seen. Workflow tham chiếu tạo recency theo ngày, biến đổi log và chuẩn hóa. First-seen là lần đầu nhìn thấy trong dữ liệu, không suy ra ngày ra mắt. Chi phí tạo lookup báo riêng vì bốn subset dùng chung.
3. **Fit, transform và mapping.** Fit học bảng mã và thống kê biến đổi trên toàn bộ dữ liệu tuần của từng subset trước split. Transform dùng các giá trị đã fit để mã hóa và tạo feature. Một mapping cố định cho các partition của một subset. Trong runtime đã xác minh, padding = 0, null = 1, OOV = 2, mã product đã biết bắt đầu từ 3. Cùng product ID gốc có thể có encoded ID khác ở subset khác. Mã là chỉ số tra bảng, không biểu thị độ lớn hay khoảng cách giữa sản phẩm.
4. **Gom và cắt chuỗi.** Sau cleanup, chỉ dùng session có ít nhất hai interaction. Giữ 20 item cuối bằng `ListSlice(-20, pad=True)`, cắt đồng bộ các feature dạng list và thêm padding phải khi cần. Giữ đoạn cuối giúp lấy ngữ cảnh gần target và giới hạn kích thước tensor. Cái giá là mất lịch sử xa hơn với phiên dài.
5. **Lưu kết quả.** Parquet chứa chuỗi đã chia theo partition/split. Schema mô tả kiểu/cột, chiều dài và thông tin categorical. Mapping liên kết ID gốc và encoded ID. Catalog nêu những product thực được xếp hạng. Manifest ghi nguồn, phiên bản, seed, counts, đường dẫn và checksum. Chọn đúng bộ artifact của cùng subset/run.

**Hai ảnh hưởng quan trọng của cleanup.** Ở 100%, view tăng từ 96,21% raw-week event lên khoảng 99,98% cleaned event. Dedup theo product có thể rút `view(A) → cart(A) → purchase(A)` còn một A. Nhóm chưa truy vết từng dòng bị bỏ để gán toàn bộ mức chênh cho cơ chế này. Tỷ lệ trên event đã làm sạch cũng chưa cho biết loại event của target cuối ở test. Sau cleanup, 48,58% session chỉ có một interaction. Số này gồm cả phiên vốn ngắn và phiên bị rút ngắn. Trong các session đủ điều kiện, 2,87% dài hơn 20. Kết quả vì vậy đánh giá next-product trên các phiên đủ lịch sử, với tín hiệu chủ yếu phản ánh browsing. [Đối chiếu notebook](../docs/preprocessing_review.md) · [Manifest cuDF chính thức](../data/manifests/e2_preprocessing_verified.json) · [Phân tích dữ liệu](tables/tv2-20261124/instructor_feedback_analysis.md)

### 2.4. Split theo session và cập nhật theo partition

- Gom từng session trước khi chia. `day_index = floor((timestamp đầu session − min(timestamp đầu session)) / 24 giờ) + 1`, theo phép tính `.dt.days` của workflow nguồn. Mốc bắt đầu tính từ dữ liệu, nên partition có thể lệch ngày lịch UTC. Ví dụ với mốc 01/10 06:00 UTC, session bắt đầu 02/10 05:59 vẫn ở partition 1.
- Trong từng partition, sort theo `user_session`; runtime GPU dùng CuPy seed 1 sinh số ngẫu nhiên và chia theo ngưỡng khoảng 80% train, 10% validation, 10% test. Tỷ lệ thực dao động theo lần chia. Membership đã lưu xác định chính xác tập nào chứa session nào. Cùng user có thể có session ở nhiều tập.
- Train partition `t`, đánh giá validation partition `t+1`. Neural giữ trọng số và trạng thái optimizer giữa các partition, đặt lại lịch learning rate mỗi partition. Popularity cộng lượt đếm từ train partition mới. Với các run final test có `D = 7`, dùng train 1–6, validation 2–7 theo lịch và test partition 7 sau khi chốt cấu hình. Train partition 7 và test các partition trước 7 nằm ngoài lần final test này.
- Session được gán theo thời điểm bắt đầu và giữ nguyên khối trong tuần. Một session có thể chứa event sau ranh giới partition. Đây là lịch đánh giá theo partition của session. Triển khai mô phỏng online theo từng event cần kiểm tra thêm cutoff và availability của dữ liệu.

[Protocol và lịch test](../docs/modeling/model_protocol.md) · [Notebook NVIDIA 02](https://nvidia-merlin.github.io/Transformers4Rec/stable/examples/tutorial/02-ETL-with-NVTabular.html)

## 3. Ba mô hình

### 3.1. Popularity

Đếm mỗi product xuất hiện bao nhiêu lần trong **toàn bộ tương tác thực của các chuỗi train đã dùng**, sau cleanup và truncation, gồm item cuối của chuỗi train. Bỏ padding. Mỗi partition đóng góp một lần. Item thuộc catalog mà chưa có tương tác train có điểm 0. Sắp theo số đếm giảm dần, khi bằng điểm dùng encoded ID tăng dần. Mọi session dùng cùng bảng xếp hạng tại một mốc cập nhật.

Baseline này trả lời liệu việc học ngữ cảnh phiên có mang lại lợi ích so với gợi ý theo xu hướng chung. Nó nhanh và dễ giải thích, nhưng hai prefix khác nhau vẫn nhận cùng danh sách. Phần train time của Popularity bao gồm đọc và đếm; phần này có thể khác 0 dù mô hình không cập nhật trọng số bằng gradient. [Code Popularity](../models/popularity.py)

### 3.2. GRU

**Embedding** biến mỗi encoded item thành vector học được. Trong pipeline nhóm, embedding qua lớp chiếu MLP, rồi GRU đọc dãy theo thứ tự thời gian. Tại bước `t`, GRU nhận vector item `xₜ` và trạng thái `hₜ₋₁`. **Reset gate** điều chỉnh lượng thông tin quá khứ đi vào trạng thái ứng viên. **Update gate** trộn thông tin cũ với trạng thái ứng viên, giúp mang tín hiệu qua nhiều bước.

Theo quy ước PyTorch, có thể viết rút gọn `nₜ = tanh(Wₙxₜ + rₜ ⊙ (Uₙhₜ₋₁ + bₕₙ) + bᵢₙ)` và `hₜ = (1 − zₜ) ⊙ nₜ + zₜ ⊙ hₜ₋₁`. Hai gate `rₜ`, `zₜ` lấy giá trị qua sigmoid từ input và hidden state. Mô tả này giải thích cách trạng thái giữ thông tin. Nó không đảm bảo mô hình nhớ mọi chi tiết của chuỗi.

**Causal masking/label shift** dùng lịch sử đến mỗi vị trí để học dự đoán item tiếp theo. Với `[A,B,C]`, có thể học `A → B` và `[A,B] → C`. Khi đánh giá, giữ đúng ví dụ cuối: `[A,B] → C`. GRU chạy tuần tự theo chiều dài chuỗi, nhưng vẫn xử lý nhiều session song song trong batch. Cấu hình nhóm có một GRU layer, `d_model=128`, learning rate `0.00071`. [Bài báo GRU](https://arxiv.org/abs/1406.1078) · [GRU cho session recommendation](https://arxiv.org/abs/1511.06939) · [Code mô hình của nhóm](../models/session_models.py)

### 3.3. XLNet

XLNet trong đồ án là Transformer block cho **chuỗi item**, khởi tạo từ config kiến trúc. Với attention, mỗi vị trí tạo query, key và value từ biểu diễn đầu vào. Trọng số attention được tính từ độ tương hợp query–key, đi qua softmax rồi dùng để trộn value. Dạng cơ bản là `Attention(Q,K,V)=softmax(QKᵀ/√dₖ + mask)V`. Nhiều head học các cách liên kết vị trí khác nhau. XLNet có cơ chế vị trí tương đối trong kiến trúc; mô hình cần tín hiệu vị trí để phân biệt thứ tự chuỗi.

**Objective của nhóm là MLM:** che một số item trong train rồi dự đoán các item bị che từ ngữ cảnh được phép nhìn. Khi đánh giá, mô hình dự đoán item cuối đã bị che theo quy tắc của thư viện. Ví dụ hoàn chỉnh `[A,B,C]` dùng C làm nhãn và chỉ đưa ngữ cảnh A,B vào quyết định xếp hạng. Phân biệt việc dùng kiến trúc XLNet trong Transformers4Rec với bài báo XLNet gốc, vốn mô tả permutation language modeling để pretrain trên văn bản. Nhóm chạy embedding/item model trên dữ liệu mua sắm. Cấu hình có 2 layer, 4 head, `d_model=192`, learning rate `0.000666`. [Bài báo XLNet](https://arxiv.org/abs/1906.08237) · [Notebook NVIDIA 03](https://nvidia-merlin.github.io/Transformers4Rec/stable/examples/tutorial/03-Session-based-recsys.html) · [Code mô hình của nhóm](../models/session_models.py)

### 3.4. Huấn luyện, xếp hạng và chi phí

- **Prediction head** chuyển vector ngữ cảnh thành logit theo vocabulary của mô hình. Cross-entropy `−log p(target)` khuyến khích điểm của target cao. Softmax biến logits thành xác suất trong tính loss. Để xếp hạng, so điểm trực tiếp giữ cùng thứ tự softmax trên tập điểm đó. Weight tying dùng chung trọng số embedding item với lớp chấm điểm đầu ra, tiết kiệm tham số so với hai bảng độc lập.
- **Epoch** là một lượt qua train của partition. **Batch size** là số chuỗi xử lý trong một bước train. Backprop tính gradient. AdamW cập nhật tham số. Runner dùng lịch learning rate giảm tuyến tính trong mỗi partition, giữ trọng số và trạng thái optimizer khi chuyển partition. Config E1/E2 cho neural là 3 epoch/partition, train batch 256, eval batch 32 và seed 1.
- **Chi phí có hai nguồn chính.** GRU phụ thuộc tuần tự theo số bước `L`. Thành phần cặp vị trí trong attention chuẩn có quy mô `L²`, nhưng còn chi phí projection, feed-forward, batch và phần cứng. Với `L ≤ 20`, số item ứng viên `V` vẫn có thể lớn, nên embedding và tính điểm trên vocabulary cũng tốn bộ nhớ/tính toán. Chỉ từ ký hiệu độ phức tạp không thể suy ra model nào có process wall hoặc VRAM cao hơn trong một run.
- **Nguồn và điều chỉnh.** Nhóm tham chiếu Transformers4Rec tại commit `f0ca2b5343dd1e40b5d2422b942f014b224f5c20`, Apache-2.0. Popularity do nhóm bổ sung. Runner điều chỉnh loader, lịch test, catalog, cách đo và artifact; số liệu lấy từ benchmark nhóm.

[Runner huấn luyện](../evaluation/run_neural.py) · [Runbook neural](../docs/modeling/neural_runbook.md) · [Nguồn và license](../docs/references.md)

## 4. Quy trình đánh giá

### 4.1. Điều kiện so sánh công bằng ở E1

Cùng subset, membership train/test, prefix, target, catalog, luật seen-item, K và cách tính điểm. Candidate catalog gồm mọi product ID thực trong vocabulary tuần đã fit của subset. Lọc token kỹ thuật trước khi chọn Top-20 và trả ID gốc khi trình bày. Catalog có thể chứa item chưa được train quan sát. **Có mã nhưng chưa xuất hiện trong train** khác với **OOV**, tức item ngoài vocabulary đã fit.

Seen items được phép xuất hiện trong top-20. Với `A → B → A`, target A lặp lại hợp lệ. Dedup chỉ bỏ lặp **liên tiếp**. Với neural, truyền sequence đầy đủ cho runner; cơ chế masking/label của thư viện tạo nhãn cuối đúng một lần và che/chuyển vị trí phù hợp. Runner kiểm tra nhãn trả về khớp item thật cuối. Với Popularity, prefix và target được tách theo cùng quy tắc nhưng điểm của bảng đếm độc lập với prefix. [Model protocol](../docs/modeling/model_protocol.md) · [Ranking code](../evaluation/ranking.py)

### 4.2. Recall@20 và NDCG@20

Mỗi session có một target. Nếu target ở hạng `r ≤ 20`, Recall@20 của session là 1 và NDCG@20 là `1/log₂(r+1)`. Nếu thiếu target trong top-20, cả hai bằng 0. NDCG chia DCG cho IDCG, với IDCG = 1 vì danh sách lý tưởng đặt duy nhất target ở hạng 1. Do chỉ có một target, Recall@20 bằng hit rate trong protocol này.

| Hạng target | Recall@20 | NDCG@20 |
| --- | ---: | ---: |
| 1 | 1 | 1 |
| 3 | 1 | 0,5000 |
| 20 | 1 | 0,2277 |
| 21 hoặc không có | 0 | 0 |

Lấy tổng điểm từng session chia số session. Danh sách dự đoán rỗng là một miss. Tổng hợp nhiều batch bằng tổng điểm và tổng số session, vì batch cuối có thể ngắn hơn. Một test set rỗng không có mẫu số hợp lệ. Session sai schema, target ngoài catalog, membership trùng là vấn đề artifact cần kiểm tra. Chọn K = 20 vì đầu ra demo và protocol cùng là 20 gợi ý. Recall cho biết có trúng hay không; NDCG đo thêm trúng sớm đến mức nào.

### 4.3. Phân biệt leakage và phạm vi tổng quát

| Câu hỏi | Điều có thể khẳng định từ quy trình |
| --- | --- |
| Target cuối có bị lộ trong prefix? | Protocol giữ target riêng và runner neural đối chiếu nhãn cuối sau masking. |
| Test có cập nhật mô hình không? | Final test dùng model đã học train 1–6 với cấu hình đã chốt theo protocol. |
| Pipeline có train-only không? | Workflow lấy vocabulary và thống kê từ toàn tuần của từng subset trước split, nên có dùng thông tin phân bố holdout ở preprocessing. |
| Có đánh giá strict event-time replay không? | Việc gán partition theo thời điểm bắt đầu và giữ nguyên phiên cho phép session vượt biên thời gian. |
| Có chứng minh khả năng dự đoán cho user mới không? | Split theo session cho phép cùng user xuất hiện ở nhiều tập. |
| Có đánh giá item ngoài vocabulary không? | Catalog cố định từ vocabulary tuần. Đánh giá cold-start item thực sự cần protocol riêng. |

Muốn đo sát triển khai online, một hướng là chốt preprocessing và catalog theo dữ liệu đã có đến từng mốc, tái hiện event theo thời gian, quy định thời điểm item mới được đưa vào catalog và giữ test tương lai riêng. Đó là thiết kế để kiểm chứng tiếp. [Audit leakage và phạm vi so sánh](tables/tv2-20261124/instructor_feedback_analysis.md)

## 5. Hạ tầng và cách đo hiệu năng

### 5.1. Các lớp triển khai

| Thành phần | Vai trò trong nhóm |
| --- | --- |
| AWS VM Ubuntu | Môi trường benchmark chính thức. Máy 8 vCPU, khoảng 31 GiB RAM, GPU Tesla T4 có 15.360 MiB VRAM. |
| Docker và NVIDIA Container Toolkit | Đóng gói runtime và cấp quyền truy cập GPU cho container. Host cung cấp driver. |
| NVIDIA Merlin `merlin-pytorch:23.12` | Image chứa stack tương thích gồm Python, cuDF, NVTabular, PyTorch và Transformers4Rec. Digest pin đúng phiên bản image đã chạy. |
| cuDF và NVTabular | Xử lý dữ liệu dạng bảng trên GPU và xây workflow feature/sequence. DuckDB CPU được dùng cho công việc audit/sampling và nhánh first-seen tháng của nhóm. |
| PyTorch và Transformers4Rec | Tính toán tensor, huấn luyện GRU/XLNet, embedding, masking và prediction head. PyArrow đọc artifact Parquet cho runner. |

Docker giúp tái lập phiên bản thư viện. Driver và toolkit vẫn là hai lớp. `nvidia-smi` báo khả năng CUDA của driver, trong khi toolkit thực tế trong container là CUDA 12.1.105 ở môi trường pin. Partition theo ngày phục vụ cập nhật, quản lý dữ liệu và đo theo giai đoạn. Phạm vi benchmark là một VM, một GPU. Distributed speedup, autoscaling và so sánh chi phí cloud/local cần những phép đo khác. [Môi trường và phiên bản chính thức](../environment/README.md)

### 5.2. Đọc đúng tên phép đo

| Phép đo | Phạm vi |
| --- | --- |
| Raw read | Wall time đọc dữ liệu event đầu vào. Tách riêng ở E2/E5. E4 có timed read riêng và phép đo toàn preprocessing đã bao gồm lần đọc của pipeline. |
| Train | Thời gian học có đọc chuỗi train. Popularity dùng thời gian đọc và đếm. Daily validation tách khỏi train time. |
| Final evaluation wall | Đọc và chuẩn bị tập eval, chuyển device, chấm điểm, top-20, chuyển ID, tính metric và ghi predictions. Neural chạy cả logic masking/label/loss của testing forward. |
| Model process wall | Thời gian chạy tiến trình model do collector ghi. Phạm vi rộng hơn train và final eval, có các bước như audit, khởi tạo, daily validation, checkpoint. |
| Throughput | Khối lượng công việc chia thời gian cùng phạm vi. Với final eval, dùng `số session / eval seconds`. Số `1000 × eval seconds / số session` là thời gian bình quân theo session của cả lượt eval. |
| RSS | RAM resident quan sát của cây tiến trình qua lấy mẫu. Cộng giữa tiến trình có thể tính hai lần trang nhớ chia sẻ. Lấy mẫu có thể bỏ lỡ đỉnh ngắn. |
| GPU memory | Bộ nhớ GPU quan sát được theo PID, bộ nhớ PyTorch allocated và reserved, và tổng GPU used có phạm vi khác nhau. Dữ liệu thiếu có giá trị không khả dụng. |

Thời gian đánh giá có I/O nên cần nói rõ khi cô hỏi latency phục vụ một request. Bộ số hiện tại đo một lần cho mỗi cấu hình. E4 đọc với OS cache đã ấm sau xác minh cặp file. Các số memory lấy mẫu phù hợp để mô tả lần chạy; kết luận chênh lệch RAM/VRAM cần đo lặp và kiểm soát collector. Chưa có chi phí theo hóa đơn hoặc benchmark thay GPU. [Protocol đo evaluation](../docs/modeling/inference_timing.md) · [Collector](../benchmark/collect.py) · [Giới hạn thực nghiệm](tables/tv2-20261124/analysis.md)

## 6. Thực nghiệm E1–E5

### 6.1. E1 — Mô hình nào xếp hạng tốt hơn trên cùng test set?

Subset 10%, 1.337 session test partition 7, cùng catalog 63.398 item. Recall/NDCG trong bảng ở thang 0–1.

| Model | Recall@20 | NDCG@20 | Session trúng | Train (s) | Final eval (s) | Model process wall (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Popularity | 0,08676 | 0,03477 | 116 | 6,55 | 0,076 | 9,34 |
| GRU | 0,08826 | 0,03804 | 118 | 28,13 | 0,703 | 50,72 |
| XLNet | 0,12491 | 0,05133 | 167 | 30,65 | 0,858 | 45,87 |

XLNet đạt Recall@20 cao hơn Popularity **3,81 điểm phần trăm**, tương đương khoảng **43,97% tăng tương đối**. Nói theo số phiên là 167 so với 116, chênh 51 hit. GRU chỉ thêm hai hit so với Popularity trên tập này, nhưng NDCG cao hơn. Popularity có train, eval và process wall thấp nhất. XLNet train/final eval lâu hơn GRU, còn process wall quan sát được lại thấp hơn GRU. Khi xếp hạng tốc độ cần nêu rõ cột đang dùng. Mỗi cấu hình mới có một run nên chưa ước lượng được độ biến thiên. [Bảng E1 và run ID](../metrics/releases/tv2-20261124/E1.csv)

### 6.2. E2 — Tăng dữ liệu làm chi phí thay đổi thế nào?

Giữ GRU, train batch 256, eval batch 32, 3 epoch, learning rate 0.00071 và seed 1. Tăng ngưỡng lấy mẫu session. Mỗi subset có workflow, catalog, membership và tập test riêng. Raw event, user, catalog và chuỗi hợp lệ xem bảng §2.2.

| Subset | Test session | Raw read (s) | Preprocessing (s) | Train (s) | Final eval (s) | Recall@20 | NDCG@20 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10% | 1.337 | 0,173 | 30,45 | 27,59 | 0,702 | 0,08826 | 0,03804 |
| 25% | 3.266 | 0,367 | 34,09 | 89,23 | 2,244 | 0,15738 | 0,07157 |
| 50% | 6.427 | 0,735 | 37,86 | 203,11 | 5,128 | 0,27478 | 0,12148 |
| 100% | 13.052 | 1,360 | 45,41 | 432,58 | 11,888 | 0,38990 | 0,18038 |

Training tăng từ 27,59 lên 432,58 giây. Catalog tăng, số chuỗi tăng và số bước cập nhật thay đổi cùng quy mô; không gán toàn bộ mức tăng cho một nguyên nhân riêng. Recall tăng đồng thời theo các kịch bản. Để kiểm tra **riêng** tác động của lượng train, cần cố định holdout, catalog và mapping, chỉ lấy các tập train lồng nhau rồi đo lặp theo thiết kế xác định trước. Cột preprocessing ở đây đã tách raw read và chi phí first-seen dùng chung. [Bảng E2 và số đo memory](../metrics/releases/tv2-20261124/E2.csv)

### 6.3. E3 — Batch size ảnh hưởng runtime và chất lượng thế nào?

Giữ GRU, 10%, cùng validation partition 7 có 1.324 session, eval batch 32 và các cấu hình còn lại. Biến thay đổi là **train batch size 32 hoặc 128** trên cùng GPU.

| Train batch | Train (s) | Model process wall (s) | Final eval (s) | Recall@20 | NDCG@20 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 32 | 51,66 | 65,94 | 0,716 | 0,19637 | 0,09062 |
| 128 | 30,59 | 44,77 | 0,708 | 0,12991 | 0,05908 |

Batch 128 có process wall nhanh hơn khoảng **1,47 lần**, còn batch 32 cho Recall/NDCG validation cao hơn. Với `N` chuỗi trong một partition và `E` epoch, số optimizer update là `ceil(N/B) × E`. Batch lớn giảm số update dù mô hình đi qua cùng số lượt dữ liệu. Đây là một cơ chế hợp lý cần kiểm tra nếu muốn giải thích chênh lệch metric; run hiện tại chưa tách riêng ảnh hưởng số update, gradient noise và lịch learning rate. Vì eval batch giữ nguyên, hai final eval gần nhau. [Bảng E3 và số đo memory](../metrics/releases/tv2-20261124/E3.csv)

### 6.4. E4 — Định dạng nào tiết kiệm dung lượng và thời gian đọc?

CSV lưu theo dòng dạng văn bản, cần tách trường và parse giá trị. Parquet lưu theo cột, hỗ trợ schema, encoding và nén. Cùng kiểu giá trị trong một cột thường dễ nén hơn. Nếu chỉ đọc vài cột, reader Parquet còn có thể bỏ qua các cột không cần. Đồ án đối chiếu cùng 882.808 event và 9 cột string, kiểm tra fingerprint có xét cả số lần lặp của các dòng. Cả hai dùng cùng entrypoint cuDF và first-seen. [Đặc tả Parquet](https://parquet.apache.org/docs/overview/)

| Định dạng | Byte | Timed read (s) | Full preprocessing có đọc (s) |
| --- | ---: | ---: | ---: |
| CSV | 134.004.153 | 0,454 | 34,988 |
| Parquet | 25.382.745 | 0,109 | 33,571 |

Parquet nhỏ hơn khoảng **5,28 lần**, đọc nhanh hơn khoảng **4,19 lần**, nhưng toàn preprocessing giảm khoảng **4,05%**. Cleanup, fit, groupby, split và ghi output vẫn tiêu tốn thời gian. Phép đo đọc có cache ấm, chi phí chuyển CSV → Parquet và xác minh cặp file ở ngoài timed read. Full preprocessing đã có lần đọc của pipeline. [Bảng E4 và số đo memory](../metrics/releases/tv2-20261124/E4.csv)

### 6.5. E5 — Bước nào nghẽn khi quy mô tăng?

Tái sử dụng log E2 của GRU. `T = raw read + preprocessing đã tách read và first-seen + train có sequence I/O + final eval có I/O`. `Giây/triệu event = T × 1.000.000 / số raw event thực tế`. Chi phí first-seen tháng khoảng 1,516 giây là artifact chung, cộng một lần nếu kịch bản cần tính cả bước tạo lookup. `T` là tổng các stage đã chọn, nên audit, daily validation, khởi tạo và checkpoint không được hiểu là đã tính vào tổng này.

| Subset | Raw event | Tổng stage (s) | Giây/triệu event | Bước chiếm thời gian lớn nhất |
| --- | ---: | ---: | ---: | --- |
| 10% | 882.808 | 58,91 | 66,74 | Preprocessing |
| 25% | 2.213.138 | 125,93 | 56,90 | Train |
| 50% | 4.421.037 | 246,83 | 55,83 | Train |
| 100% | 8.829.314 | 491,24 | 55,64 | Train |

Từ 10% lên 100%, event tăng khoảng 10 lần, tổng stage tăng khoảng 8,34 lần. Preprocessing chiếm 51,68% tổng stage ở 10%; train chiếm 88,06% ở 100%. Mức giây/triệu event giảm phù hợp với khả năng chi phí cố định được chia trên nhiều event hơn. Bốn điểm đo chỉ cho phép mô tả xu hướng trong miền đã chạy. Tối ưu file đọc có tác động giới hạn khi train chiếm gần 9/10 tổng thời gian. [Bảng E5](../metrics/releases/tv2-20261124/E5.csv) · [Biểu đồ theo raw event](figures/tv2-20261124/scalability/scalability.png)

## 7. Demo và truy vết kết quả

### 7.1. Kể đúng demo đang làm gì

Demo React/Vite cho chọn model và session, hiển thị prefix, danh sách tối đa 20 sản phẩm, ground truth riêng và hit/miss. Target vẫn hiện khi ngoài danh sách. App có thể nạp JSON xuất từ predictions đã tính và tra encoded ID về ID gốc qua đúng catalog. Dữ liệu kèm app trong checkout là **toy Popularity**; GRU/XLNet hiện được đánh dấu unavailable ở demo này, dù đã có benchmark E1 trong gói chính thức. Khi bảo vệ, gọi đúng tên artifact đang mở. Các mẫu `rank1`, `rank20`, `miss` giải thích metric bằng dự đoán minh họa. [README demo](../app/README.md) · [Hợp đồng output](../app/output_contract.md)

### 7.2. Đi từ số trên slide về đúng lần chạy

```text
Con số trên slide → CSV E1–E5 trong release TV2 → run_id và config hiệu lực
→ run.json / model metrics / predictions → split, catalog, manifest và runtime
```

Từ repo root, lệnh dưới kiểm tra checksum và tính nhất quán CSV/JSON của release. Nó kiểm tra bộ artifact số liệu đã lưu. Muốn train lại cần môi trường và dữ liệu/Parquet đúng manifest. [Gói release TV2](../metrics/releases/tv2-20261124/README.md)

```bash
python -c "from scripts.package_metrics import verify; print(verify())"
```

Ở checkout hiện tại, lệnh báo lệch checksum của `environment/README.md`. Checksum trong manifest trùng bản README tại commit `d629e15`. Cả năm CSV E1–E5 khớp dữ liệu tương ứng trong `metrics.json`, và checksum các tệp bảng của release đều khớp.

TV1 nắm dataset và manifest. TV2 nắm protocol, model, metric và experiment. TV3 nắm VM, runtime, collector và log. TV4 nắm demo, output contract, figures, nguồn và AI-use statement. TV5 nắm bảng kết quả, giới hạn, khả năng tái lập và phần trình bày. Khi được hỏi về đóng góp cá nhân, mỗi người lấy một quyết định thực tế, giải thích lý do và chỉ đúng bằng chứng mình kiểm tra được. [Phân công](../docs/team_tasks.md) · [AI-use statement](../docs/ai-use-statement.md)

## 8. Ngân hàng câu hỏi vấn đáp

Các câu ★ có mẫu trả lời tiếng Anh. Khi tập, trả lời trong 20–35 giây theo thứ tự **kết luận, bằng chứng, phạm vi áp dụng**. Các câu còn lại dùng để hỏi nối. Mỗi thành viên nên giải thích được toàn bộ câu ★ và tự tra lại số của phần mình phụ trách.

### 8.1. Bài toán và đóng góp của nhóm

**Q01 ★. Nhóm giải bài toán gì? / What problem does your project solve?**

Mỗi phiên đã có một chuỗi sản phẩm. Nhóm xếp hạng 20 sản phẩm có khả năng được tương tác tiếp theo, dùng item cuối của phiên làm nhãn offline.

*We rank up to twenty products that a shopper might interact with next, using the ordered product interactions in the current session. For offline evaluation, we hold out the last product as the target.*

**Q02. Vì sao chọn session-based recommendation?**

Ý định mua sắm có thể thay đổi theo phiên, kể cả với cùng user. Chuỗi trong phiên chứa tín hiệu ngắn hạn, và cách này dùng được khi thiếu lịch sử dài hạn. Phiên rỗng vẫn cần một chiến lược fallback riêng.

**Q03 ★. Khía cạnh Big Data của đồ án nằm ở đâu? / What makes this a Big Data project?**

Nêu 8,83 triệu event hợp lệ trong tuần, lấy mẫu nguyên phiên, ETL theo partition, benchmark bốn mức và bottleneck đổi theo quy mô.

*We work with 8.83 million eligible events in one week. We test four session sampling levels and measure the costs of reading, preprocessing, training, and evaluation. The dominant stage shifts from preprocessing to training as the data grows.*

**Q04. Nhóm tự làm gì khi NVIDIA đã có notebook?**

Nhóm xây quy tắc sampling và manifest, tích hợp dữ liệu thực nghiệm, thêm baseline Popularity, chốt test cuối, triển khai catalog và metric chung, rồi đo và phân tích E1–E5. Chỉ ra [notebook tham chiếu](../docs/references.md) và [metrics release của nhóm](../metrics/releases/tv2-20261124/README.md).

**Q05. Độ chính xác ở đây phản ánh mua hàng hay click?**

Nhãn là sản phẩm tiếp theo trong chuỗi đã làm sạch. Dữ liệu sau cleanup thiên mạnh về view. Chưa có breakdown theo event type của target hoặc đo conversion.

### 8.2. Dữ liệu, đặc trưng và chia tập

**Q06 ★. Vì sao lấy mẫu theo session? / Why did you sample sessions instead of rows?**

Lấy từng dòng có thể làm đứt quan hệ trước–sau. Hash trên session ID gốc giữ các event hợp lệ cùng nhau và tạo tập con lồng nhau.

*Row sampling can break a session and change the next-item targets. We hash the original session ID and keep all eligible events from each selected session within the week. The same hash gives us nested subsets.*

**Q07. Vì sao 10% session mà có hơn một nửa số item?**

Sản phẩm xuất hiện lặp qua nhiều phiên. Khả năng được chọn ít nhất một lần cao hơn ở item xuất hiện rộng. Đo được 63.398 trên 118.333 item. Tập rare item vẫn có thể thiếu nhiều.

**Q08 ★. Subset có đại diện không? / How representative are your subsets?**

Nêu đối tượng so sánh là tuần 100%, hai phân bố đã kiểm tra là event mix và độ dài, cùng giới hạn ở long tail/user/time.

*The cleaned subsets have similar event-type and session-length distributions compared with the full week. For example, the median session length is two in every subset. This supports representativeness on the dimensions we checked. Long-tail items and different periods still need separate evaluation.*

**Q09. Vì sao 100% vẫn chỉ có 8,83 triệu event? Có chọn tỷ lệ theo user không?**

Mẫu số là toàn bộ event hợp lệ trong tuần đầu. Đơn vị chọn là session ID, nên user có nhiều phiên có cơ hội xuất hiện cao hơn. Dataset tháng dùng riêng cho artifact first-seen.

**Q10. Dùng seed 42 và 1 ở đâu? Chỉ cần seed là tái lập được chưa?**

42 là seed stable hash. 1 là seed chia trên GPU và seed config model báo cáo. Để tái lập cần cùng dữ liệu, cửa sổ, phiên bản, thứ tự session, rule, code và membership. Checksum giúp xác nhận đúng artifact.

**Q11 ★. Vì sao view tăng gần 100% sau cleanup? / Why did the share of views rise after cleanup?**

Lặp theo product có thể gộp các loại event trên cùng một item. Nêu 96,21% raw và 99,98% cleaned ở 100%, cùng giới hạn chưa audit từng event.

*Our cleanup collapses consecutive interactions with the same product. A view, a cart action, and a purchase for one product can become a single retained interaction. Views account for about 99.98 percent of cleaned events, so the results mainly reflect browsing behavior.*

**Q12. Nếu timestamp bằng nhau thì thứ tự đúng là gì?**

Nhóm dùng sắp xếp của pipeline cuDF/NVTabular đã pin, không bổ sung khóa phụ theo dòng CSV. Timestamp trùng có thể cho thứ tự khác ở runtime khác. Báo rõ giới hạn khi cần so DuckDB và cuDF.

**Q13. Vì sao loại session còn một item, giữ 20 item cuối và pad phải?**

Để đánh giá cần ít nhất một item lịch sử và một target. Giữ đoạn gần target và giới hạn chiều tensor. Padding phải giữ kích thước batch nhất quán, được mask khi tạo nhãn và lọc khi xếp hạng. Giới hạn là độ bao phủ cold session và mất phần lịch sử xa.

**Q14. First-seen tháng có nghĩa ngày sản phẩm ra mắt không? Có dùng làm input model không?**

Đó là timestamp nhỏ nhất quan sát được sau làm sạch tháng. Workflow dùng để tạo recency. GRU/XLNet công bố nhận product ID; muốn biết recency giúp bao nhiêu cần một thí nghiệm thêm feature.

**Q15 ★. Vì sao day_index khác ngày UTC? / How did you assign sessions to days?**

Tính khoảng chênh 24 giờ từ timestamp đầu nhỏ nhất trong workflow. Gán theo đầu phiên và giữ nguyên phiên.

*We assign each session to a partition based on its first timestamp and the minimum session start time in the workflow. The partition boundaries are relative to that minimum, so they can differ from UTC calendar boundaries.*

**Q16 ★. Nhóm có data leakage không? / Is there any data leakage?**

Tách chuyện nhãn bị lộ, việc học tham số và việc fit preprocessing. Holdout ảnh hưởng vocabulary/thống kê preprocessing. Split theo phiên và mask target kiểm soát lộ nhãn trực tiếp.

*Test sessions do not update the model weights, and the evaluation target is held out from the prediction context. Our preprocessing does use the whole week before the split to fit the vocabulary and feature statistics. This is an offline evaluation with that limitation.*

**Q17. Tại sao chia khoảng 80/10/10 mà vẫn test partition cuối?**

80/10/10 mô tả chia ngẫu nhiên bên trong mỗi partition. Final test mô tả chọn phần test của partition cuối. Hai quy tắc có mục đích khác nhau. Với D=7, model học train 1–6 và final test trên test 7.

**Q18. Cùng user xuất hiện cả train và test có sai không?**

Mục tiêu hiện tại là đánh giá session, giữ một session thuộc đúng một split. User có thể xuất hiện ở nhiều split. Muốn phát biểu về toàn bộ user mới cần thiết kế user-disjoint.

### 8.3. Mô hình và metric

**Q19. Popularity đếm lượt view, unique user hay lượt item? Có đếm target không?**

Đếm tất cả interaction thực trong chuỗi train sau cleanup/truncation, bao gồm item cuối của chuỗi train. Không dùng validation/test. Sản phẩm trong catalog có count 0 nếu train chưa gặp, hòa điểm theo encoded ID.

**Q20 ★. GRU và XLNet khác gì? / How do GRU and XLNet differ in your project?**

GRU cập nhật hidden state lần lượt và học dự đoán vị trí tới; XLNet kết hợp vị trí bằng attention và học phục hồi item bị che khi train. Đánh giá chung dự đoán item cuối.

*The GRU reads items in order and updates a hidden state. It learns to predict the next item from the available history. Our XLNet block uses attention and learns to recover masked items during training. Both predict the held-out last item during evaluation.*

**Q21. XLNet gốc dùng permutation, sao nhóm nói MLM?**

Bài báo gốc đề xuất permutation language modeling trong NLP. Nhóm dùng kiến trúc XLNet qua Transformers4Rec, với masking `mlm` ghi trong code của đồ án. Mô tả đúng cả hai lớp.

**Q22. Nếu runner nhận luôn cả sequence chứa target thì làm sao tránh lộ nhãn?**

Target nằm trong tensor đầu vào thô để thư viện tạo nhãn. Với causal, trạng thái của prefix chấm item tiếp theo. Với MLM evaluation, vị trí cuối được che. Runner kiểm tra label với item cuối không padding. Không cắt tay rồi đưa qua cùng cơ chế lần nữa.

**Q23. ID là số nguyên, tại sao vẫn cần embedding?**

Giá trị nguyên chỉ là khóa categorical. Embedding là vector học được để biểu diễn item và cung cấp input khả dụng cho mô hình. Một mã cao hơn không nói item đắt hơn hay tương tự hơn.

**Q24. Tại sao dùng cross-entropy trong train nhưng báo Recall/NDCG khi test?**

Cross-entropy có gradient để huấn luyện tối ưu xác suất target. Recall/NDCG phản ánh xuất hiện và vị trí của nhãn trong danh sách giao cho người dùng. Top-K có bước xếp hạng rời rạc.

**Q25 ★. Recall@20 và NDCG@20 khác gì? / What do Recall@20 and NDCG@20 measure?**

Dùng ví dụ hạng 3 và hạng 20 cùng là một hit nhưng có NDCG khác nhau.

*Recall at twenty tells us whether the target appears in the top twenty. NDCG also rewards higher ranks. A target at rank three gives a Recall of one and an NDCG of one half for that session.*

**Q26. Tại sao không dùng accuracy top-1 hoặc F1 làm metric chính?**

Đầu ra là danh sách 20 item nên cần biết target có nằm trong danh sách và đứng ở đâu. Với một target, Recall@20 có thể diễn giải như tỷ lệ hit top-20. Top-1 có thể bổ sung nếu muốn đo gợi ý đầu tiên.

**Q27. Item đã xem có bị lọc khỏi gợi ý không? Item chưa thấy train có phải OOV?**

Seen items được phép vì target có thể là item quay lại. Item chưa thấy trong train vẫn có thể nằm trong vocabulary fit từ tuần. OOV có nghĩa là ngoài vocabulary đó.

**Q28. Một batch 32 có 16 hit, batch cuối 8 có 8 hit. Recall chung bằng bao nhiêu?**

`(16 + 8) / (32 + 8) = 0,60`. Trung bình 0,50 và 1,00 cho 0,75 vì gán cùng trọng số cho hai batch khác kích thước.

### 8.4. E1–E5 và khả năng bảo vệ kết luận

**Q29 ★. Mô hình nào tốt nhất? / Which model performed best?**

Giới hạn kết luận trong E1 và nêu đánh đổi độ chính xác/chi phí.

*On the same 1,337 test sessions, XLNet achieved the highest Recall at twenty, 12.49 percent, and the highest NDCG, 0.0513. Popularity had the lowest training and evaluation times. Each configuration was measured in one run.*

**Q30. “43,97% hơn Popularity” có nghĩa tăng 43,97 điểm phần trăm không?**

Chênh tuyệt đối là khoảng 3,81 điểm phần trăm. Lấy chênh chia Recall của Popularity cho khoảng 43,97% tăng tương đối. Nói thêm 167 hit so với 116 trên cùng 1.337 session.

**Q31. Vì sao GRU chỉ thêm hai hit? Liệu GRU vô ích?**

E1 đo một cấu hình trên 10%. Có tăng nhẹ Recall và NDCG. Mức chênh nhỏ cần xem predicted ranks, phân bố item phổ biến và kết quả nhiều seed trước khi gán nguyên nhân hoặc khái quát.

**Q32 ★. E2 có chứng minh thêm train data làm model chính xác hơn không? / Does E2 isolate the impact of training set size?**

Train, test và catalog đều thay đổi. Muốn cô lập, khóa holdout/mapping/catalog rồi thay train size.

*Recall rises across the four E2 scenarios, but the test sessions and catalog also change. E2 primarily measures how the pipeline costs scale. To isolate the training-size effect, we would keep the holdout and catalog fixed and vary only the training sessions.*

**Q33 ★. Vì sao batch 128 nhanh hơn nhưng metric thấp hơn? / Why did the larger batch run faster but score lower?**

Batch 128 giảm số bước optimizer trong cùng epoch và có thể đổi động lực tối ưu. Số liệu là quan sát trên cùng validation.

*Batch 128 finished the model process about 1.47 times faster, while batch 32 scored higher on the same validation set. Fixed epochs with a larger batch mean fewer optimizer updates. We would need more controlled runs to isolate the cause of the accuracy difference.*

**Q34. Có được lấy Recall E3 19,64% so XLNet E1 12,49% để chọn GRU không?**

E3 dùng 1.324 validation session, so train batch. E1 dùng 1.337 test session, so mô hình. Hai số thuộc hai tập và hai mục tiêu so sánh.

**Q35 ★. Vì sao Parquet đọc hơn 4 lần mà toàn preprocessing chỉ giảm khoảng 4%? / Why was the pipeline speedup much smaller than the read speedup?**

Đọc chỉ là một phần. Các stage phụ thuộc ETL vẫn chạy.

*Parquet reduced the timed read from about 0.45 to 0.11 seconds. The full preprocessing pipeline also performs cleanup, workflow fitting, grouping, splitting, and writing, so it fell only from about 35.0 to 33.6 seconds. This was a warm-cache measurement.*

**Q36. E4 kiểm tra hai file tương đương bằng cách nào?**

Cùng 882.808 event và 9 cột string, fingerprint xét cả multiplicity. Chạy cùng entrypoint cuDF với cùng lookup. So sánh định dạng trên cùng nội dung. Conversion/verification nằm ngoài timed read.

**Q37 ★. Bottleneck thay đổi thế nào khi tăng dữ liệu? / How does the bottleneck change with scale?**

Preprocessing chiếm khoảng 52% ở 10%, train khoảng 88% ở 100%, tính trên tổng stage E5.

*At ten percent, preprocessing accounts for about 52 percent of the measured stage time. At full weekly scale, training accounts for about 88 percent. E5 reuses the E2 runs and reports the same stage boundaries at each scale.*

**Q38. Giây/triệu event giảm có chứng minh độ phức tạp dưới tuyến tính không?**

Đó là quan sát ở bốn mức trên một máy. Chi phí cố định có thể tạo xu hướng này, còn catalog và dữ liệu đầu vào cũng đổi. Không đủ căn cứ ngoại suy sang quy mô vượt miền đã chạy.

### 8.5. Triển khai, giới hạn và demo

**Q39. Dùng Docker, CUDA, GPU, cuDF và NVTabular để làm gì?**

Docker pin stack. Container Toolkit cho container truy cập GPU qua driver host. CUDA là nền tảng tính toán GPU. cuDF đọc/xử lý bảng, NVTabular xây feature và sequence. PyTorch/Transformers4Rec chạy neural model.

**Q40. Tại sao benchmark trên cloud mà chưa kết luận cloud nhanh hơn máy cá nhân?**

Nhóm có run trên VM T4 với runtime đã pin. Muốn so cloud/local cần cùng workload, cấu hình, cách đo và phân tích chi phí. Phạm vi hiện có cho phép mô tả hành vi pipeline trên hệ đã đo.

**Q41 ★. Số inference time có phải latency một request? / Is your inference time a request-latency measurement?**

Đó là thời gian xử lý đủ tập eval bao gồm đọc, chuẩn bị, dự đoán, metric và ghi output.

*We report the wall time of the full evaluation split, including input and output, scoring, ranking, and metric calculation. The per-session value is an average over that run. A serving-latency experiment would time individual requests separately.*

**Q42. Vì sao không kết luận batch nào tiết kiệm RAM/VRAM hơn?**

RSS là peak quan sát của cây tiến trình, có thể bỏ lỡ đỉnh và tính trùng shared pages. GPU memory lấy mẫu theo PID khác bộ nhớ tensor allocated. Cần đo lặp cùng phạm vi rồi mới so chênh lệch.

**Q43. Nếu giáo viên hỏi kết quả có ý nghĩa thống kê không?**

Hiện có một run/cấu hình. Với E1, dùng predictions cùng session để so cặp và ước lượng chênh Recall/NDCG, có thể bootstrap theo đơn vị phù hợp nếu các session phụ thuộc theo user/ngày. Lặp nhiều seed để kiểm tra biến thiên huấn luyện. Các phân tích đó chưa thuộc bảng số hiện tại.

**Q44. Nếu cô yêu cầu một cải tiến có giá trị nhất?**

Chọn theo câu hỏi: giữ test/catalog cố định nếu muốn đo train-size effect; thiết kế replay theo thời gian nếu muốn mô phỏng online; phân tích target theo loại event nếu muốn hiểu hiệu quả ngoài browsing. Nêu rõ phần phải chạy lại và metric sẽ đo.

**Q45 ★. Demo dự đoán trực tiếp hay hiển thị kết quả đã tính? / How does the demo get its recommendations?**

Bản trong repo đọc predictions xuất sẵn, hiển thị toy Popularity, so prefix/top-20/target. Benchmark bảng E1 là artifact thực nghiệm riêng.

*The checked-in demo reads exported toy Popularity predictions. It shows the session prefix, the ranked products, and the actual next item. Our real-data results for Popularity, GRU, and XLNet are recorded separately in the benchmark release.*

**Q46. Nếu cô chỉ một số trên slide và yêu cầu truy vết?**

Chỉ CSV E1–E5, đọc run ID, mở config hiệu lực và nguồn log, xác nhận split, catalog, đơn vị và phạm vi đo. Với E5, theo run ID quay về đúng log E2.

**Q47. Nếu chỉ có một phiên rỗng hoặc sản phẩm hoàn toàn mới thì sao?**

Phiên rỗng không tạo được prefix cho model chuỗi theo protocol hiện tại. Có thể thiết kế fallback Popularity cho phiên rỗng. Sản phẩm hoàn toàn mới cần mapping/OOV và cách đưa vào candidate catalog phù hợp. Đó là tình huống triển khai cần đánh giá riêng.

**Q48. Đâu là giới hạn quan trọng nhất?**

Chọn giới hạn theo kết luận đang bảo vệ. Với accuracy là fit preprocessing trước split, dữ liệu nghiêng về browsing và một run mỗi cấu hình. Với hiệu năng là phạm vi một VM/GPU và các phép đo wall/RSS trong điều kiện cache/sampling đã khai báo. Với E2, catalog và test thay cùng quy mô.

## 9. Bài tập tính tay và diễn tập

### 9.1. Tự làm trước khi xem đáp án

| Bài | Đề | Đáp án |
| --- | --- | --- |
| T1 | Session `A,A,B,A` sau dedup và tách target còn gì? | Chuỗi `A,B,A`, prefix `A,B`, target A. A hợp lệ trong gợi ý. |
| T2 | Recent sequence có 25 item thực khác nhau, target ở vị trí cuối. Prefix sau truncation dài mấy? | Giữ item thứ 6 đến 25. Prefix 19 item, target là item thứ 25. |
| T3 | Ba target lần lượt ở hạng 1, hạng 20, ngoài top-20. Tính hai metric. | Recall `2/3 ≈ 0,6667`. NDCG `(1 + 1/log₂21 + 0)/3 ≈ 0,4092`. |
| T4 | E1 XLNet có 167 hit trên 1.337 session. Tính Recall và chênh so 116 hit của Popularity. | `167/1337 ≈ 12,49%`. Chênh `51/1337 ≈ 3,81` điểm phần trăm. Tăng tương đối `51/116 ≈ 43,97%`. |
| T5 | E5 100% có 491,2386 s và 8.829.314 event. Tính giây/triệu event. | `491,2386 × 1.000.000 / 8.829.314 ≈ 55,64`. |
| T6 | Một train partition có 1.024 session, 3 epoch. Batch 32 và 128 cập nhật bao nhiêu lần? | `32 × 3 = 96` và `8 × 3 = 24` update. |
| T7 | CSV 0,454 s, Parquet 0,109 s. Cả pipeline tương ứng 34,988 s và 33,571 s. Tính hai mức cải thiện. | Đọc nhanh hơn khoảng 4,2 lần. Toàn preprocessing giảm `(34,988−33,571)/34,988 ≈ 4,05%`. |
| T8 | Final eval xử lý 1.337 session trong 0,858 s. Tính throughput. | Khoảng 1.558 session/s. Thời gian bình quân khoảng 0,642 ms/session theo phạm vi full eval. |

### 9.2. Diễn tập cả nhóm trong 30 phút

1. **5 phút đầu.** Mỗi người kể pipeline từ raw event đến top-20 trong một phút. Người nghe bắt lỗi ở đơn vị đếm, target, catalog và ngày test.
2. **10 phút tiếp.** TV1 bốc câu về sampling và leakage. TV2 bốc về objective và metric. TV3 bốc về timing và memory. TV4 trình bày demo và chỉ chỗ lấy prediction. TV5 so sánh E1–E5 và kiểm tra câu kết luận nào vượt bằng chứng.
3. **10 phút tiếp.** Đổi vai. Mỗi người bốc hai câu ★ ngoài phần mình, trả lời tiếng Anh trong tối đa 35 giây, rồi giải một bài T1–T8.
4. **5 phút cuối.** Giả lập Q&A. Hỏi lần lượt về tính đại diện, leakage, batch size, pipeline bottleneck và con số trên slide. Người trả lời nói tên tập/scope trước khi dùng số so sánh.

### 9.3. Bản nói tiếng Anh trong khoảng một phút

> Our project ranks the next product in an e-commerce session. We use the first week of October 2019, with about 8.83 million eligible events. We sample complete sessions within that window and build product sequences of up to twenty items, including the evaluation target. In E1, all three models use the same test sessions and candidate catalog. XLNet achieves the highest Recall at twenty, at 12.49 percent, and Popularity has the lowest runtime. In the scaling experiments, the dominant cost shifts from preprocessing to training. Parquet reduces storage and read time, while the overall preprocessing improvement is smaller. These results describe our offline runs on one GPU, with preprocessing fitted before the split.

### 9.4. Tài liệu mở khi cần kiểm tra

- Dataset, notebook làm sạch và ETL. [Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) · [Notebook NVIDIA 01](https://nvidia-merlin.github.io/Transformers4Rec/stable/examples/tutorial/01-preprocess.html) · [Notebook NVIDIA 02](https://nvidia-merlin.github.io/Transformers4Rec/stable/examples/tutorial/02-ETL-with-NVTabular.html)
- Mô hình, masking, lịch train/test và phép tính metric. [Notebook NVIDIA 03](https://nvidia-merlin.github.io/Transformers4Rec/stable/examples/tutorial/03-Session-based-recsys.html) · [Protocol của nhóm](../docs/modeling/model_protocol.md)
- Số liệu, thiết kế thí nghiệm và phân tích theo góp ý giảng viên. [TV2 release](../metrics/releases/tv2-20261124/README.md) · [Ma trận thực nghiệm](../docs/experiment_matrix.md) · [Phân tích theo góp ý](tables/tv2-20261124/instructor_feedback_analysis.md)
