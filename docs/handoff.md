# Handoff

## TV2 — Review phân tích và phát hành metrics package — 24/11/2026

- Review theo hai trục (chuẩn repo/spec task) phát hiện hai lỗi xuất số liệu: `raw_week_users` lấy nhầm user sau cleanup và GPU thiếu phép đo được xuất thành 0. Đã sửa raw counts theo `raw_subset_counts.csv`, thêm `cleaned_week_users`; GPU thiếu có null/`unavailable`, legacy observed flag giữ giá trị và ghi scope. Không sửa raw evidence, metric accuracy hoặc timing.
- Phân tích E1–E5 đủ bảng, curve, bottleneck, limitations từ raw logs/run_id và tái tạo được. [Gói metrics chính thức](../metrics/releases/tv2-20261124/README.md) có CSV/JSON khớp nhau, effective configs, workflow/mapping/catalog versions, runtime/source/checksum, dictionary và registry các run được chọn. Command: `python -m scripts.analyze_results`; kiểm tra gói bằng `from scripts.package_metrics import verify; print(verify())`.
- Task phân tích: triển khai và review kỹ thuật đạt, được tích hợp theo yêu cầu user. Task giao metrics cho TV4: **TRUE**; người dùng xác nhận TV4 đã kiểm tra ngày 24/11/2026. TV5 dùng cùng gói, còn chờ xác nhận theo AGENTS §11. Không giả lập receipt, không gửi tin nhắn thay user. TV4/TV5 dùng cùng package, số liệu bổ sung cần TV2 xác nhận.
- Nhánh TV2 được merge main và xóa theo yêu cầu sau khi kiểm tra đạt; commit implementation/package: `f965644ecd43b51c7238995c8d2bec968c22cfe2`. Xác nhận TV4: đã kiểm tra theo thông báo của người dùng ngày 24/11/2026; TV5: chưa có.

## TV2 — Đúc kết sau thực nghiệm — 24/11/2026

- Thêm mục “Những đúc kết sau khi chạy thực nghiệm” ở đầu [tài liệu phân tích](../reports/tables/tv2-20261124/analysis.md): tác động cleanup/event mix, coverage session, độ đa dạng subset, bottleneck theo quy mô, tradeoff batch, format và phạm vi kết luận accuracy.
- Làm rõ 912.061/1.877.365 session (48,58%) có một interaction **sau cleanup**, gồm cả session vốn một event và session bị rút còn một; chưa phân tách hai nhóm, không gọi đây là số session bị cleanup xóa. Có ví dụ A/A→A→A/A→A→B và ý nghĩa đối với prefix/target.
- Nội dung được sinh cùng báo cáo bằng `python -m scripts.analyze_results`, giữ run_id/protocol/số liệu đã kiểm tra và các caveat về raw-vs-clean, test/catalog thay đổi, một seed và RSS. Không chạy experiment mới hoặc merge main trong cập nhật này.

## TV2 — Bổ sung phân tích theo góp ý giảng viên — 24/11/2026

- Bổ sung vào [báo cáo E1–E5](../reports/tables/tv2-20261124/analysis.md) và [phụ lục riêng](../reports/tables/tv2-20261124/instructor_feedback_analysis.md): population/mẫu số sampling, raw–clean–sequence counts, phân bố event/độ dài, vocabulary coverage, actual saved/used split counts, selection/truncation bias, leakage và hiệu lực so sánh, stage shares và khuyến nghị triển khai.
- Số liệu mới tính từ manifest cuDF đúng run và raw audit, không dùng profile DuckDB cũ. Kiểm tra tổng histogram/session/event, sequence eligibility, event-type totals và split counts khớp nguồn. Lưu CSV `sampling_population`, `subset_distribution`, `preprocessing_retention`, `event_mix_before_after`, `split_population`, `stage_shares`; checksum/validation tại `metrics/tv2-analysis-20261124/supplement_validation.json`. `python -m scripts.analyze_results` tái tạo cả báo cáo gốc và phần bổ sung.
- Phát hiện cần trình bày: raw tuần view 96,2071%, sau cleanup 100% là 99,9778%; dedup theo product có thể rút view/cart/purchase liên tiếp cùng item. Đây là cơ chế giải thích có căn cứ code, chưa audit event-level và không phải tỷ lệ event_type của final test target. 48,58% session chỉ còn một interaction bị loại khỏi model; khoảng cách TV độ dài giữa subset và mức 100% nhỏ nhưng không chứng minh mọi khía cạnh đại diện.
- Giữ nguyên protocol/kết quả hiện hành. E2/E5 dùng để kết luận chi phí/scaling; accuracy giữa subset chỉ mô tả vì test/catalog thay đổi. Đề xuất train-size experiment giữ validation/test/catalog/mapping cố định được ghi rõ **chưa chạy**, không tự thêm run hoặc thay số. Không có bảo đảm điểm số; mục tiêu là tăng tính đầy đủ và khả năng bảo vệ kết luận từ bằng chứng.

## TV2 — Phân tích E1–E5 từ raw logs — 24/11/2026

- Đã truy cập VM và lấy bản sao byte-exact **62 raw JSON/metadata/output E5** có SHA-256; nguồn tại `Big-Data/metrics/raw/` và `Big-Data-e4/metrics/raw/e4-full-010-*`. Không dùng summary TV3 làm đầu vào tính toán. Manifest: `metrics/tv2-analysis-20261124/source_manifest.json`.
- Tính lại Recall@20/NDCG@20 từ predictions trực tiếp trên VM cho **9 model runs**, kiểm tra session duy nhất, 20 ID không trùng/không token 0/1/2; khớp metrics đến sai số <1e-12. Kết quả và SHA-256 predictions: `metrics/tv2-analysis-20261124/prediction_checks.json`. Kiểm tra E1 cùng membership/catalog/split; E3 cùng artifacts/code và config chỉ khác batch/run_id/output; E4 chọn full 882.808 event, cùng fingerprint; E5 tái tính từ bốn raw E2 logs.
- Output: [phân tích và bảng kết quả](../reports/tables/tv2-20261124/analysis.md), CSV E1–E5 cùng thư mục; [scaling curve SVG](../reports/figures/tv2-20261124/scalability/scalability.svg), PNG và CSV/summary E5 cùng thư mục. Lệnh tái tạo: `python -m scripts.analyze_results`; validation/checksum nằm tại `metrics/tv2-analysis-20261124/analysis_validation.json`. Không retrain hoặc sửa raw logs.
- Kết luận: XLNet cao nhất về Recall/NDCG E1; E2 accuracy tăng theo subset nhưng test/catalog cũng thay đổi; E3 batch 128 giảm runtime, accuracy thấp hơn batch 32; E4 Parquet nhỏ/đọc nhanh hơn nhưng chênh full preprocessing ít hơn; E5 bottleneck preprocessing ở 10%, train ở 25–100%. Chỉ một lần chạy/seed; không báo std/CI hoặc kết luận tiết kiệm RAM từ RSS sampler hiện tại.
- Task phân tích ngày 24/11 đã có bảng, scaling curve, bottleneck và limitations từ raw logs. **Sẵn sàng review**; nghiệm thu người nhận và bàn giao metrics package TV4/TV5 chưa được tự xác nhận. Commit triển khai/phân tích: `f9ea397af5320317733e9744cd0d030b33e496df`.

## TV2 — Xác nhận đóng hai task TV3 — 24/11/2026

- Thúy (TV2) xác nhận trong chat và yêu cầu cập nhật main: **Rerun các run lỗi có nguyên nhân sửa được = TRUE**; **Bàn giao toàn bộ raw logs cho TV2 = TRUE**. Đây là quyết định nghiệm thu của người dùng, thay trạng thái chờ xác nhận hai task này ở các mục trước.
- Căn cứ hiện có trên main: summary E1–E5, E4 full 10% rerun, E2/E5 đã đối chiếu timing, environment snapshot và đường dẫn raw logs trên VM. Giữ nguyên log lỗi/run cũ; E4 smoke không thay kết quả full rerun.
- Lần cập nhật này chỉ ghi nhận xác nhận của TV2; chưa truy cập VM hoặc kiểm tra lại từng raw log. Khi TV3 bật VM, TV2 đối chiếu raw logs theo run_id/config/artifact trước khi lập bảng chính thức, scaling curve, bottleneck và limitations. Giữ giới hạn RSS đã ghi bên dưới; không dùng summary thay raw log làm nguồn tính toán chính thức.
- **Task TV2 “Phân tích kết quả E1 đến E5” (24/11) = FALSE**; chờ VM khả dụng để bắt đầu đối chiếu và phân tích. Đóng task bàn giao không đồng nghĩa metrics package hoặc kết luận phân tích đã được duyệt.

## TV3 — Bổ sung log môi trường — 24/11/2026

- Tích hợp năm log gốc từ commit `e1c4ab0`: NVIDIA-SMI, import trong container, unittest, Docker info và NVIDIA Container Toolkit. [Hồ sơ môi trường](../environment/README.md#bản-ghi-runtime-chính-thức) liên kết tới từng file.
- Log unittest ngày 21/11 ghi 28 test đạt và 1 test bỏ qua vì nhánh tham chiếu NVIDIA đã pin không có trong checkout lúc chạy.

## TV3 — Quyết định tích hợp kết quả — 23/11/2026

- Chấp nhận tích hợp nhánh TV3 tại `c4e9138` với giới hạn đo RAM. `peak_process_tree_rss_bytes` là RSS lớn nhất quan sát được qua lấy mẫu cây tiến trình. Collector gọi `nvidia-smi` đồng bộ trong vòng lấy mẫu, nên khoảng cách giữa hai mẫu có thể vượt 50 ms và bỏ sót đỉnh RAM ngắn.
- Có thể dùng Recall@20, NDCG@20 và các số thời gian train/inference hiện có. Ghi rõ giới hạn khi trình bày RSS. Nếu cần kết luận về chênh lệch RAM giữa các subset E2, các batch E3 hoặc các định dạng E4 dựa trên số RSS của collector, tách lấy mẫu RSS khỏi truy vấn GPU rồi đo lại các run liên quan.
- Tích hợp code và summary đã push. Cập nhật 24/11: TV2 đã xác nhận đóng task rerun và bàn giao theo quyết định ở đầu file; đối chiếu raw log trên VM tiếp tục trong bước phân tích E1–E5.

## TV3 — Docker import and collector timing verification — 22/11/2026

- Verified the running VM container `big-data-recsys:smoke` on Tesla T4 imports successfully: Python `3.10.12`, cuDF `23.04.00`, CuPy `12.0.0b3`, NVTabular `23.08.00`, PyTorch runtime `2.1.0a0+4136153`, CUDA `12.1`, Transformers4Rec `23.12.00`, Transformers `4.27.1`, and `torch.cuda.is_available=True`.
- The container has a PyTorch metadata mismatch: runtime import reports `2.1.0a0+4136153`, while `pip freeze` reports `torch==2.1.2`. Runtime/import evidence is authoritative for the Docker measurement; `environment/README.md` and `environment/logs/02-import-test.log` record both values.
- Updated `benchmark/collect.py` so elapsed process wall time is captured by an independent child-wait thread and is not extended by an `nvidia-smi` query. GPU process and total-GPU measurements now have explicit `*_status` fields and missing-measurement reasons instead of reporting only zero bytes.
- Added collector regression coverage for the missing-GPU status fields. Targeted collector test passes.
- Collector sampling fix: RSS is sampled from a live parent/child process snapshot immediately, periodically and once after wait completion; the old loop no longer depends on recreating stale `psutil.Process` state. Empty `nvidia-smi` output is now explicitly missing measurement rather than a zero-byte observed GPU sample. Regression tests cover both cases.
- VM repository before changes had unrelated untracked artifacts under `metrics/` and `reports/e5/`; those files were not modified or committed.

## TV3 — E5 real E2 scalability aggregation — 22/11/2026

- E5 completed with status `complete` after recomputing `benchmark.scalability` directly from the original successful E2 `run.json` and `artifacts/metrics.json`; no separate model run was created.
- The reconciled source fields are `train_with_input_scan_seconds` and `inference_seconds`. Composed stages exclude shared first-seen: 10% `58.91448123800001s`, 25% `125.93237066599977s`, 50% `246.83202246900055s`, 100% `491.2386068550031s`.
- Including shared first-seen `1.5164737080049235s` once: `60.43095494600493s`, `127.4488443740047s`, `248.34849617700547s`, `492.75508056300805s`.
- Bottleneck: 10% preprocessing; 25/50/100% training including sequence I/O. One run per subset; no variance or confidence interval.
- Reconciled VM output: `reports/e5-reconciled-20261122/{scalability.csv,scalability.svg,summary.json}`. Limitation: composed stage timing is not one observed end-to-end process wall time.

## TV3 — E4 official real-data CSV/Parquet 10% pair — 22/11/2026

- Full 10% E4 rerun passed for both formats with 882,808 events; this replaces the 19,692-row smoke pair as the official full-subset pair.
- CSV: 134,004,153 bytes, SHA-256 `6eba94ee6b9869a66d90d5ca2256ac1f983853e4c63358995e12fea8cf7a1b42`, read `0.45413743600011003s`, peak read RSS `247,054,336 bytes`, TV1 preprocessing `34.987556843999755s`, preprocessing RSS `2,383,167,488 bytes`, preprocessing GPU memory `979,369,984 bytes`.
- Parquet: 25,382,745 bytes, SHA-256 `e19911ea4c012b602748e83a0fca7607c06750de302edfafb1991dfee0184a26`, read `0.1085011539998959s`, peak read RSS `230,273,024 bytes`, TV1 preprocessing `33.57124894300023s`, preprocessing RSS `2,314,313,728 bytes`, preprocessing GPU memory `807,403,520 bytes`.
- Both pair verification and timed reads used nine string fields and the multiplicity-sensitive fingerprint; verification sum and squared sum matched exactly across formats.
- Both preprocessing runs used the same TV1 `preprocess_weekly.py` entrypoint, subset `10`, and shared first-seen artifact SHA-256 `5923002be2c73b90d7cf4261967b416a8684d1d9d884a64da1c3d9d15baba8a7`. OS cache was warm after pair verification; no privileged cache drop. Pair conversion and verification were outside timed read.
- Full pair logs/artifacts: `metrics/raw/e4-full-010-csv/` and `metrics/raw/e4-full-010-parquet/`. The earlier 19,692-row pair remains a smoke result only.

## TV3 — E3 official real-data 10% batch resource comparison — 22/11/2026

- GRU E3 passed for both TV2 resource configs on subset 10%, validation split, 1,324 sessions, seed 1, epochs 3 and sequence length 20.
- Machine: Tesla T4 15,360 MiB, NVIDIA driver `570.172.08`, 8 vCPU, 31 GiB RAM, Ubuntu 22.04.5 LTS kernel `6.8.0-1036-aws`, Docker `28.4.0`, container `big-data-recsys:smoke`, CUDA `12.1`.
- Batch 32: run `e3-gru-010-b32`, actual config train batch `32`, eval batch `32`, epochs `3`, seed `1`, learning rate `0.00071`, subset `10`, split `validation`, train-through `6`, device `cuda`, no checkpoint replay. Recall@20 `0.19637462235649547`, NDCG@20 `0.09061635825363464`, process elapsed `65.94311637600003s`, full-evaluation wall `0.7155545870000424s`, throughput `1850.3130635369982 sessions/s`, `0.54044908383689 ms/session`, peak process RSS `1,492,623,360 bytes`, peak GPU memory `2,388,656,128 bytes`, exactly 1,324 predictions and 20 unique IDs per prediction.
- Batch 128: run `e3-gru-010-b128`, actual config train batch `128`, eval batch `32`, epochs `3`, seed `1`, learning rate `0.00071`, subset `10`, split `validation`, train-through `6`, device `cuda`, no checkpoint replay. Recall@20 `0.1299093655589124`, NDCG@20 `0.05908318361917487`, process elapsed `44.7698482299993s`, full-evaluation wall `0.7083099780002158s`, throughput `1869.2381035462367 sessions/s`, `0.5349773247735768 ms/session`, peak process RSS `1,487,417,344 bytes`, peak GPU memory `4,167,041,024 bytes`, exactly 1,324 predictions and 20 unique IDs per prediction.
- Warm-up policy: none; cache policy: no cache flush and inherited OS cache state. The only changed TV2 resource variable was train batch size.
- Logs/artifacts: `metrics/raw/e3-gru-010-b32/` and `metrics/raw/e3-gru-010-b128/`.

## TV3 — E2 official real-data 10/25/50/100% — 22/11/2026

- GRU E2 passed for all four subsets using TV2 batch 256/eval 32/epochs 3/seed 1 and `full_evaluation_wall_v1`. Warm-up policy: `none`; cache policy: `no cache flush; inherited OS cache state`.
- Machine: Tesla T4 15,360 MiB, NVIDIA driver `570.172.08`, 8 vCPU, 31 GiB RAM, Ubuntu 22.04.5 LTS kernel `6.8.0-1036-aws`, Docker `28.4.0`, container `big-data-recsys:smoke`.
- 10%: 882,808 events, 96,433 session coverage across partitions, 1,337 final-test sessions, vocabulary 63,398, Recall@20 `0.08825729244577413`, NDCG@20 `0.03804320278602695`, read `0.172556934s`, preprocessing `30.449049161s`, source training `27.590925735000383s`, source final evaluation `0.7019494080004733s`, process wall `41.77022658900023s`, peak process RSS `1,492,635,648 bytes`, peak GPU memory `7,977,566,208 bytes`.
- 25%: 2,213,138 events, 241,715 session coverage across partitions, 3,266 final-test sessions, vocabulary 87,247, Recall@20 `0.15737905695039803`, NDCG@20 `0.07156953474506007`, read `0.366867471s`, preprocessing `34.093408106s`, source training `89.22829858099885s`, source final evaluation `2.243796507999832s`, process wall `118.18261974399957s`, peak process RSS `1,548,365,824 bytes`, peak GPU memory `14,327,742,464 bytes`.
- 50%: 4,421,037 events, 482,239 session coverage across partitions, 6,427 final-test sessions, vocabulary 103,940, Recall@20 `0.27477827913489966`, NDCG@20 `0.12148368074443924`, read `0.735025497s`, preprocessing `37.860843321s`, source training `203.10789924799974s`, source final evaluation `5.128254403000028s`, process wall `258.71616461900066s`, peak process RSS `1,587,884,032 bytes`, peak GPU memory `13,755,219,968 bytes`.
- 100%: 8,829,314 events, 965,304 session coverage across partitions, 13,052 final-test sessions, vocabulary 118,333, Recall@20 `0.38990193073858420`, NDCG@20 `0.1803755829750735`, read `1.359735334s`, preprocessing `45.411392957s`, source training `432.5792361840022s`, source final evaluation `11.88824238000052s`, process wall `546.3950088989995s`, peak process RSS `1,635,422,208 bytes`, peak GPU memory `14,904,459,264 bytes`.
- The previously recorded 55.181/178.457/406.216/865.158 training figures were not present in the source `run.json`/`metrics.json` pair and have been replaced by the source fields above. Source training values are below process wall time for every subset.
- Shared first-seen month cost is `1.5164737080049235s` per subset and must not be counted repeatedly. TV2 end-to-end stage for each subset is shared first-seen cost plus TV1 subset read plus TV1 preprocessing plus GRU training/evaluation, with no standalone read double-counted inside preprocessing elapsed.
- JSON summary `metrics/e2-tv3-run-summary.json` is synchronized with these source training and inference fields and now includes subset session/user/item counts plus partition coverage counts: 10% `187563/163847/63398` and `96433`; 25% `469728/356271/87247` and `241715`; 50% `938071/601608/103940` and `482239`; 100% `1877365/957543/118333` and `965304`.
- All four runs passed, valid JSONL had exactly 20 unique IDs per prediction, and logs/artifacts are in `metrics/raw/e2-gru-{010,025,050,100}/`.

## TV3 — E1 official real-data 10% — 22/11/2026

- VM: `bigdata-ec2`, branch `feature/tv3-environment-benchmark`, runtime run commit `0fada5fa4e0102381cb29826c343162926e6ddf3`. Data TV1 10% official: split manifest `859142ba5d298d31d59fbbdb3a08a0e67537fc475ccc6f88a977aecea1bbf117`, catalog `04422f11b06f2003e454a57414948dd51aaa8e0bb3b04ff60d15a65c298a5fa6`, schema `2dbae5364c9955ec90e7b0c098e28f78a0565677d1887c7ed53b3a45ee45c6c8`.
- Protocol: `full_evaluation_wall_v1`, K=20, 10% subset, final day 7 test partition, training days 1-6, batch TV2 256/eval 32/epochs 3/seed 1. The TV2 matrix was frozen before test evaluation; the test partition was not used for config or checkpoint selection.
- Popularity PASS: run `e1-popularity-010`, Recall@20 `0.08676140613313388`, NDCG@20 `0.03476648339460129`, 1337 sessions. Log `metrics/raw/e1-popularity-010/`.
- GRU PASS: run `e1-gru-010`, Recall@20 `0.08825729244577413`, NDCG@20 `0.03804320278602695`, 1337 sessions. Checkpoint keys loaded and verified. Log `metrics/raw/e1-gru-010/`.
- XLNet PASS: run `e1-xlnet-010`, Recall@20 `0.12490650710545999`, NDCG@20 `0.05133183399511177`, 1337 sessions. Checkpoint keys loaded and verified. Log `metrics/raw/e1-xlnet-010/`.
- Post-run validation: 1337 JSONL predictions per run, exactly 20 unique top-20 IDs per row, all top-20/catalog IDs outside technical IDs 0/1/2, targets outside technical IDs, and all run exit codes 0.
- Runtime: Docker `big-data-recsys:smoke`, Tesla T4 15360 MiB, Ubuntu 22.04.5, NVIDIA driver `570.172.08`; no warm-up or cache flush.

## TV3 — Preflight và trạng thái E1 — 22/11/2026

- Trạng thái git local: branch `feature/tv3-environment-benchmark`,
  commit `c14fbe410788ef6371637b1abf0754f8e1c33cfe`, remote tip cũng
  trỏ tới cùng commit sau `git fetch origin --prune`, working tree sạch.
- Remote được xác nhận: `https://github.com/tlmthuy/Big-Data.git`.
- SSH alias `bigdata-ec2` không reachable tại `3.212.44.151:22`;
  `Test-NetConnection` thất bại và `ssh` timeout. Chưa thể kết nối VM,
  xác nhận runtime/artifact TV1 mới nhất trên VM, hay chạy model thật.
- Không tạo run chính thức E1, không ghi smoke log vào kết quả chính thức,
  không commit dữ liệu/chạy model khi không xác minh TV1/TV2.
- Phần còn lại của E1 theo [dòng TV3 trong team_tasks](team_tasks.md):
  chạy riêng Popularity, GRU, XLNet bằng script/config TV2, cùng subset,
  split, catalog, `K=20`, protocol `full_evaluation_wall_v1`, seed/config
  TV2 đã đóng băng, và chỉ dùng artifact TV1 đã chấp nhận. Không dùng
  test partition để chọn config/checkpoint.
- Popularity/GRU/XLNet không kết luận PASS/FAIL cho full E1 trong phiên này.
  Kết quả smoke/cohort hiện có chỉ là bằng chứng lịch sử và không thay thế
  run chính thức.
- Bước cần mở lại: khởi động/mở SSH cho VM hoặc cung cấp HostName/IP mới,
  sau đó checkout fetch branch TV3 mới nhất, xác nhận TV1 data/manifest
  và branch TV2, rồi chạy lần lượt từng model qua collector.

## Trạng thái hiện hành

### TV3 — Benchmark collector runtime/memory — 22/11/2026

- Bổ sung `benchmark/collect.py` để thu run trong một process riêng,
  preserve exit code/stdout/stderr và ghi `run.json`.
- Collector ghi `run_id`, `started_at`, `finished_at`, `elapsed_seconds`
  bằng giây, `exit_code`, `status`, `output_path`, stdout/stderr.
- CPU memory: peak RSS của process tree trong bytes.
  `rss_scope` ghi rõ cộng RSS parent/child và shared pages có thể được
  đếm trùng.
- GPU memory: GPU process memory lấy bằng `nvidia-smi` `used_memory`
  match PID parent/child; tổng GPU visible được lưu riêng. Cả hai đều
  quy đổi sang bytes.
- Phạm vi đo: toàn thời gian child process và sampling process-tree RSS;
  không gồm ghi `run.json`. Không warm-up, không flush cache.
- GPU smoke thành công trong Docker T4:
  run_id `tv3-collector-smoke-20261122`, exit `0`,
  elapsed `5.627924586999143` giây,
  peak process-tree RSS `545,116,160` bytes,
  peak GPU process memory `188,743,680` bytes,
  peak tổng GPU visible `191,889,408` bytes.
- `torch.cuda.is_available=true`; child allocated `67,108,864` bytes
  và reserved `67,108,864` bytes.
- Unit test collector/experiment: 31 test đạt, 6 skip theo runtime tùy chọn.
- Smoke log: `metrics/tv3-collector-smoke-20261122/run-output/`.

### TV3 — Smoke test model trên dữ liệu thật — 22/11/2026

- Artifacts TV1 subset 10 và cohort smoke TV2 đã được đọc lại trong Docker
  `big-data-recsys:smoke`, cuDF 23.04.00, PyTorch GPU T4.
- Cohort: 256 session train partition 1 và 64 session validation partition 2.
  Catalog có 63,398 item thực; mã kỹ thuật padding/null/OOV là 0/1/2.
- GRU đã train/eval thành công trên partition 1→2:
  checkpoint có `model`, `optimizer`, `state_dict`, `trained_days`,
  `training_config` và `training_source_sha256`; 64 predictions;
  Top-20 đủ 20; target không dùng mã kỹ thuật; Top-20 nằm trong catalog;
  không chứa padding/null/OOV.
- XLNet đã train/eval thành công trên cùng cohort:
  checkpoint và prediction structure tương đương GRU; 64 predictions;
  Top-20 đủ 20; target không dùng mã kỹ thuật; Top-20 nằm trong catalog;
  không chứa padding/null/OOV.
- Config chạy: batch train 256, eval batch 32, epochs 3, seed 1;
  GRU learning rate `0.00071`; XLNet learning rate `0.000666`.
- Recall@20 và NDCG@20 của cả hai neural runs trên cohort nhỏ đều `0.0`.
  Đây là real-data smoke và không phải kết quả E1 chính thức.
- Evidence run hiện có tại
  `metrics/local/tv2-real-smoke-20261121/runs/real-smoke-gru-cohort-v1/`
  và `metrics/local/tv2-real-smoke-20261121/runs/real-smoke-xlnet-cohort-v1/`
  trên VM. Validation độc lập được lưu tại
  `metrics/tv3-model-smoke-20261122-validation.txt`.
- Task TV3 "Smoke test model" đạt vì ít nhất GRU và XLNet đều chạy được.
  Không coi đây là benchmark chính thức E1/E2/E3/E5.

### TV3 — Smoke đọc Parquet processed — 22/11/2026

- VM `bigdata-ec2` truy cập được qua SSH; repo/chờ chạy ở commit
  `fc389554d998ec1bca578199a7f8fb75673b72e4`, nhánh
  `feature/tv2-model-evaluation` trước khi tạo nhánh TV3.
- Chạy trong Docker `big-data-recsys:smoke`, cuDF `23.04.00`, Tesla T4.
- Đọc thật `/workspace/data/clean/e2-weekly/10/workflow/processed_nvt/part_0.parquet`.
  Kết quả PASS: 96,433 row; có 12 cột; cột `product_id-list` xuất hiện.
- Schema `schema.pbtxt` khớp SHA-256
  `2dbae5364c9955ec90e7b0c098e28f78a0565677d1887c7ed53b3a45ee45c6c8`, và cột
  `product_id-list` có trong schema.
- Catalog subset 10 chứa 63,398 item; encoded ID từ 3 đến 63400.
  Technical IDs đã loại khỏi catalog: padding `0`, null `1`, OOV `2`.
- Mapping `product_mapping.parquet` đọc được: 63,398 row, cột
  `product_id` và `encoded_id`; SHA-256
  `961f9c06619d334eee73ddbc3b7609d7bd91da5214a491625f81192654d8b8ec`.
- Split manifest xác nhận `no_overlap_and_complete_coverage=true`,
  `input_sessions=96433`; checksum split manifest
  `859142ba5d298d31d59fbbdb3a08a0e67537fc475ccc6f88a977aecea1bbf117`.
- Kết quả và script smoke trên VM:
  `metrics/tv3-parquet-smoke-20261122/stdout.txt`,
  `metrics/tv3-parquet-smoke-20261122/smoke.py`.
- Task TV3 "Smoke test đọc Parquet" đạt done gate. Không dùng kết quả này
  làm benchmark E1–E5; đây chỉ xác nhận container đọc được processed sample,
  schema và mapping/catalog bàn giao TV1.

### TV2 — Real-data smoke và kiểm tra E2/E3/E4/E5 — 22/11/2026

- VM `bigdata-ec2` đã truy cập bằng SSH; runtime chính thức là Ubuntu
  22.04.5, Tesla T4 15,360 MiB, Docker 28.4.0, NVIDIA Container Toolkit
  1.20.2 và image `big-data-recsys:smoke` từ Merlin `23.12`.
- Repo VM ở commit `ebd5f97b88515e4809d27ed4dd0275582751744e`, đúng nhánh
  `feature/tv2-model-evaluation`, working tree sạch trước các run.
- Cohort thật subset 10% được giữ nguyên: 256 session train partition 1,
  64 session validation partition 2, seed 42. Artifact membership, split
  và fingerprint nguồn tại
  `metrics/local/tv2-real-smoke-20261121/cohort/cohort.json`.
- **Popularity** PASS qua collector: 64 session, predictions và Top-20 có đủ
  64 dòng, Recall@20 `0.046875`, NDCG@20 `0.013629089384393436`,
  inference wall protocol `full_evaluation_wall_v1`.
- **GRU** PASS: train/eval partition 1→2, 64 predictions Top-20,
  Recall@20 `0.0`, NDCG@20 `0.0`; checkpoint hợp lệ và có đầy đủ
  `model`, `optimizer`, `state_dict`, `trained_days`, `training_config`.
- **XLNet** PASS: cùng cohort, catalog, partition và protocol, 64 predictions
  Top-20, Recall@20 `0.0`, NDCG@20 `0.0`; checkpoint hợp lệ và có đầy đủ
  state cần kiểm tra.
- Kết quả neural 0.0 là kết quả smoke cohort nhỏ, không phải kết quả E1
  chính thức. Popularity/GRU/XLNet không dùng test và không fit lại mapping,
  vocabulary, schema hoặc catalog; mỗi run ghi commit `ebd5f97`.
- **E3**: batch train chỉ đổi 32/128 trên cùng cohort GRU. Cả hai run đều
  PASS, không phát sinh OOM; 64/64 predictions và Top-20. Đây là smoke
  resource, không phải benchmark E3 đầy đủ.
- **E2**: đã đối chiếu binding/artifact/version/telemetry cho cả bốn subset
  10/25/50/100 trong run config; chưa chạy benchmark preprocessing/train đầy
  đủ bốn subset.
- **E4**: chạy riêng cặp raw CSV/Parquet có cùng 19,692 event bằng cùng
  entrypoint TV1 `pipeline/preprocess_weekly.py`, cùng first-seen và logic.
  Cả hai PASS; CSV 2,631,808 byte/read `0.012153715s`, Parquet 618,046
  byte/read `0.003978104s`; preprocessing hai phía đều khoảng 31.1–31.8 giây.
  Fingerprint multiset và số event khớp. Đây là smoke cặp nhỏ, không phải
  benchmark E4 đầy đủ.
- **E5**: chưa tạo chạy model riêng; regression suite đạt 31 test PASS,
  1 test SKIP vì thiếu nhánh reference NVIDIA cho test pinned.
  Test aggregation E5 PASS trong suite. Chưa có tập run E2 thực đủ để tạo
  scalability/E5 chính thức.
- Artifact smoke trên VM tại
  `metrics/local/tv2-real-smoke-20261121/runs/`; checkpoint không commit.
  Các log, run JSON và metrics nhỏ chỉ lưu local trên VM theo quy tắc artifact.
- Phần còn lại: benchmark E1/E2/E3 đầy đủ, batch official freeze, E5 metrics
  package chính thức và bàn giao TV4/TV5. Không merge nhánh feature vào main.

### TV2 — Đồng bộ main và bắt đầu preflight dữ liệu thật — 21/11/2026

- Merge main `6d449da` vào `feature/tv2-model-evaluation`, commit đồng bộ `b9d7c4f`. Giải conflict theo bản config/timing mới trên main; loại phần auto-merge ghi đè `inference_seconds` Popularity về ranking một lần. **29/29 test đạt**, checksum manifest TV2 khớp.
- Dùng bộ cuDF tuần chính thức tại `/home/ubuntu/tv1-weekly-20261121/data/clean/e2-weekly/<subset>/` theo `data/manifests/e2_preprocessing_verified.json`; sessions/schema/catalog/workflow/telemetry phải cùng run. Không quay về bộ DuckDB tháng/workflows cũ; first-seen chung giữ checksum đã chốt.
- Đã thử SSH alias `bigdata-ec2` hai lần; cả hai timeout cổng 22. Chưa truy cập được artifact/runtime VM, **chưa chạy smoke model trên dữ liệu thật**; không coi manifest TV1 là kết quả TV2 đã chạy lại. [Status và log preflight](../metrics/tv2-real-smoke-20261121/status.json).
- Bước tiếp theo sau khi VM/SSH truy cập được: kiểm tra artifact/checksum/membership/counts, runtime model; chạy validation smoke bằng dữ liệu thật cho Popularity/GRU/XLNet, giữ test ngoài bước thử; bind config/E2 telemetry và command E4 theo cùng bộ dữ liệu đã chọn. Cần xác nhận VM đang bật, IP SSH hiện tại hoặc mở truy cập SSH đúng máy chạy.

### TV1 — Tích hợp workflow/sequence/split/bốn subset — 21/11/2026

- Người dùng chấp nhận bộ cuDF `data/clean/e2-weekly/<subset>/` làm dữ liệu
  thực nghiệm chính thức; first-seen tháng DuckDB tiếp tục dùng chung.
  Quyết định và đường dẫn artifact ghi trong AGENTS.md, weekly_workflow.md
  và `data/manifests/e2_preprocessing_verified.json`. Bộ cũ giữ đối chiếu.
- Commit nguồn: `3c5efa1` workflow/mapping; `debb6da` sequence;
  `fc5a64c` split; `5bfb520` bốn subset/E2/E4; `e70fc2f` kiểm chứng sequence;
  `48771d4` converter telemetry và đề xuất nguồn (nay đã được chấp nhận).
- Review ba task đầu đạt; log sequence-recheck trong Git PASS bốn subset.
  Converter xuất đủ trường TV2, kiểm checksum first-seen, log và từ chối ghi
  đè; đã kiểm thử toy hợp lệ/sai checksum/ghi đè. Cú pháp và manifest counts,
  lineage/timing sums đạt; không rerun GPU hoặc benchmark model trong merge này.
- Kiểm tra tích hợp: `python -m unittest discover -s evaluation/tests -q`
  đạt 29/29 test; `git diff --cached --check` sạch.
- Lệnh preprocessing/verify/export telemetry tại `docs/weekly_workflow.md`.
  Không yêu cầu receipt hoặc xác nhận đã đọc file; thành viên tự tra manifest.
  Theo yêu cầu người dùng, merge TV1 vào main và xóa nhánh TV1 cũ.

### TV5 — Cập nhật report/slide outline (sau mail cô 20/11 và dữ liệu cuDF 21/11) — 21/11/2026

- Output: `reports/report_outline.md` — cấu trúc 6 chương theo đề xuất của nhóm, thêm 6.3 Reproducibility; mỗi mục ghi Write/Show/Dig into; bảng đối chiếu mail cô; số dataset theo bộ cuDF raw tuần đã chốt (`data/manifests/e2_preprocessing_verified.json`); trạng thái từng thành viên và các điểm cần TV1/TV2/TV3. `reports/slides/slide_outline.md` cập nhật cột chương. Report viết trên Google Docs (link trong sheet).
- Cần TV2 quyết: giữ cố định validation/test cho E2; có dùng khoảng tin cậy bootstrap không. Cần TV1: counts split của bộ cuDF chính thức.
- Bảng E1–E5 đổi tên `reports/tables/table09–13_*.csv` → `table5_1…table5_5_*.csv` theo số bảng của outline; bảng E2 thêm cột events sau cleanup, sequence, category, brand, thời gian prepare/workflow/split và nguồn `data/manifests/e2_preprocessing_verified.json`.
- Branch: `feature/tv5-report-results`; commit output: `ad41acc`. Chưa đánh dấu Done.

### TV5 — Kiểm tra format đầu ra cho report (mốc 21/11) — 20/11/2026

- Output: `reports/tables/format_check.md` — đối chiếu từng nhu cầu của report (accuracy/protocol, cấu hình model, thời gian/throughput/memory, data size, E4, E5, môi trường, prediction cho demo) với field thực tế trong `metrics.json`, `run.json`, `predictions.jsonl`, `summary.json`; đánh dấu có sẵn / chỉ suy ra được / thiếu.
- Nguồn kiểm tra: code TV2 trên `main` @ `86bc1c8` và toy record `metrics/tv2-config-collector-smoke/` (chỉ đọc tên field, không dùng giá trị), contract TV4 `app/output_contract.md` @ `5b2df90` trên nhánh TV4.
- Phát hiện mới: `split_counts` đã có sessions/items theo (day, split); sequence length, masking, d_model/layers chỉ là hằng số trong `models/session_models.py`, không ghi theo run; throughput train chưa có field; chưa có bản ghi E4 mẫu nào.
- Gửi TV2: 12 câu có ưu tiên A/B/C và người phụ trách (§3), thay cho 11 câu cũ; thêm câu E4 `preprocessing_argv` (TV1/TV2/TV3) và snapshot môi trường thật (TV3). Ô trả lời ở §5 của file.
- Sửa sau review ngày 20/11: tách công thức E5 (composed seconds vs seconds per million events); thêm cột truy nguồn `row_type`, `source_run`, `source_metrics`, `source_log`, `source_counts` vào 5 CSV và quy tắc cột suy ra; bytes CSV raw lấy từ `raw_subset_manifest.json`; sửa trạng thái planned/effective cho sequence length, phạm vi `split_counts`, nguồn CUDA memory; outline không khẳng định độ phủ subset trước khi có bảng III.E.
- Branch: `feature/tv5-report-results`; commit output: `ad41acc`. Chờ TV2 (và TV1/TV3/TV4 theo từng câu) trả lời; chưa đánh dấu Done.

### TV5 — Report/slide outline và cấu trúc bảng E1–E5 (mốc 19/11 và 20/11) — 20/11/2026

- Output: `reports/README.md` (khung thư mục và quy tắc số liệu), `reports/report_outline.md` (outline tiếng Anh theo khung report mẫu của môn, I–VI, nguồn từng mục, ngân sách trang, lịch viết), `reports/slides/slide_outline.md` (18 slide, 15:00 + Q&A 5:00, backup, chuẩn bị Q&A), `reports/tables/README.md` (run_id, metric, đơn vị, field nguồn, phạm vi đo E1–E5, mẫu caption), `reports/tables/table09–13_*.csv` (bảng trống, đã điền sẵn run_id và đường dẫn nguồn).
- Cách kiểm tra: đối chiếu outline với PDF report mẫu và `docs/course_requirements.txt` (bảng coverage cuối outline); field trong bảng lấy từ `configs/experiments.json`, `benchmark/collect.py`, `benchmark/format_io.py`, `benchmark/scalability.py`, `evaluation/run_neural.py`, `evaluation/run_popularity.py` và toy record `metrics/tv2-config-collector-smoke/` (chỉ để đọc tên field). Số liệu dataset đã điền trong outline đối chiếu với `data/raw_audit.csv`, `data/manifests/raw_audit_manifest.json`, `data/manifests/raw_subset_counts.csv`, các manifest cleanup/first-seen.
- Chưa có số liệu benchmark; không dùng số toy hoặc tutorial. Bảng E1–E5 để trống tới khi có metrics package TV2.
- Cần TV2 xác nhận: 11 điểm tại `reports/tables/README.md` mục 5, gồm nguồn counts E2, định nghĩa throughput E3, cost, uncertainty E5, và mâu thuẫn trong `benchmark/scalability.py` (`limitations` ghi inference compute-only trong khi stage cộng `final_evaluation_including_io`).
- Branch: `feature/tv5-report-results`; commit output: `f762ca6`; bản cập nhật: `ad41acc`. Người nhận chưa xác nhận; chưa đánh dấu Done.

### TV2 — Config/collector và inference timing cho mốc 21/11 — kiểm tra 20/11/2026

- Theo phạm vi user xác nhận: tích hợp config/collector, kiểm tra bằng toy; **chưa xác minh trên dữ liệu thật**. Bộ công cụ dùng để chạy benchmark E1–E5 và toy logs dùng tham khảo vận hành/format; chưa dùng số toy làm kết luận eCommerce/scalability.
- Tích hợp `configs/{experiments,site.example,pipeline_metrics.example}.json`, `scripts/runs/run_experiments.py`, `benchmark/{collect,format_io,scalability}.py`, kèm `prepare_toy_site.py`. Matrix 11 run giữ lựa chọn đã chốt: E1=10%, E2/E5=GRU, E3=batch 32/128, E4=CSV/Parquet raw 10%. [Runbook TV3](modeling/experiment_runbook.md), [manifest](../configs/tv2_handoff.json).
- Chốt `full_evaluation_wall_v1`: cả ba model báo wall toàn evaluation làm `inference_seconds`, có ms/session và session/s; sort một lần Popularity và compute neural chỉ là diagnostic. [Phạm vi đo](modeling/inference_timing.md). Regression clock test tái hiện lệch cũ và đạt sau sửa; giữ nguyên log smoke lịch sử. E5 từ chối timing thiếu/khác protocol và không gộp toy logs vào dữ liệu thật.
- **29/29 test PASS**, gồm collector pass/fail, config invariants, toy/real guard, E4 multiset/command binding, E5 tổng hợp log/kiểm tra provenance. **5 run GPU/runtime toy qua collector PASS**: E1 ba model, E3 hai batch. [Command/summary/raw log bản sao](../metrics/tv2-config-collector-smoke/README.md), [test result + checksum](../metrics/tv2-config-collector-smoke/checks.json). Đây không phải full E2/E4 preprocessing run; chưa chạy model trên dữ liệu TV1.
- Bắt đầu benchmark thật sau khi có sequence/split/schema/catalog/version/manifest, TV2 kiểm tra đầu vào và TV3 có runtime chính thức. E2 cần telemetry đo preprocessing; E4 full cần shared CSV/Parquet preprocessing command từ TV1. Code/config không còn chờ để bàn giao; số liệu thật vẫn chưa có.
- Commit tích hợp config/collector và timing: `3bfbd31950b69fcff7b214eddc35b6f87397f599`.

### TV2 — Tích hợp riêng GRU/XLNet vào main — 20/11/2026

- Theo yêu cầu của Thúy, chỉ đưa hai task script GRU/XLNet cùng dependency, test, hướng dẫn và bằng chứng GPU lên main. Matrix/config/runner experiment E1–E5 tiếp tục ở nhánh `feature/tv2-model-evaluation`; giữ nguyên dữ liệu/tài liệu TV1 và demo TV4 trên main.
- Nguồn code: `ea717d91b28f252e845aeb1bf97c3cda6baa7ec0`; bằng chứng GPU/verifier: `b2cbb39` trên nhánh TV2. Các file model/runner giữ nguyên byte so với source đã chạy GPU; test neural được tách khỏi test experiment để main chạy độc lập. Loader hỗ trợ lọc partition; fingerprint chung kiểm tra artifact thiếu/rỗng và băm toàn bộ file trong thư mục.
- Output: `models/session_models.py`, `evaluation/run_neural.py`, `evaluation/tests/test_neural.py`, `scripts/runs/verify_neural_smoke.py`, schema toy, requirements local smoke. [Hướng dẫn](modeling/neural_runbook.md), [manifest TV2](../configs/tv2_handoff.json), [metrics/predictions/verification GPU](../metrics/tv2-model-smoke/README.md).
- GPU smoke WSL RTX 3050: GRU/XLNet train/eval và last-item label, target hiding, batch independence đều PASS; môi trường khoảng 4,04 GB trong ngân sách 7 GB. Đây là dữ liệu toy; chưa có benchmark E1–E5, nghiệm thu artifact sequence/split thật hoặc runtime chính thức TV3. Kiểm tra sau tích hợp: `python -m unittest discover -s evaluation/tests -v` → **19/19 PASS**, checksum manifest và link tài liệu đạt; code model/runner khớp byte với source đã smoke GPU.
- User đã yêu cầu tích hợp sau khi xem trạng thái/bằng chứng smoke. TV3 vẫn cần chạy kiểm tra trên runtime của mình trước benchmark. Commit tích hợp hai task: `835a09eb023bfa9451d906b95f5b35f1454e20cf`.

### TV1 — Timestamp, cleanup và first-seen tháng — review 20/11/2026

- Commit sửa tài liệu sau review: `c4391e3`; đã đồng bộ `origin/main` vào
  nhánh TV1 không conflict, giữ cập nhật phân công năm thành viên.
- Commit triển khai đã push trên `feature/tv1-data`: timestamp `064eb4e`,
  cleanup `c0d8afa`, first-seen `1afd27c`. Nguồn: NVIDIA Transformers4Rec
  `f0ca2b5343dd1e40b5d2422b942f014b224f5c20`, notebook 01 cell 12, 14, 25,
  28–29 (chỉ số từ 0), Apache-2.0; LICENSE giữ tại
  `docs/vendor/nvidia-transformers4rec/upstream/LICENSE`.
- Điều chỉnh: triển khai ba bước bằng DuckDB CPU, giữ session ID gốc;
  cleanup dùng `lag(product_id)` theo session/timestamp và thứ tự timestamp
  trùng của DuckDB. Quyết định công cụ được người dùng chấp nhận trong chat,
  đã ghi tại `AGENTS.md`; model train/inference vẫn dùng NVIDIA runtime.
- Timestamp: bàn giao code `pipeline/event_timestamp.py` và
  `data/manifests/event_timestamp.json`; cột `event_time_ts` là BIGINT giây
  Unix UTC trong Parquet cleanup. 42.448.764 dòng trước/sau, 0 lỗi parse.
  Người dùng đã yêu cầu ghi nhận bàn giao timestamp sau review code/manifest;
  không yêu cầu xác nhận người nhận đã đọc file thật.
- Cleanup: `pipeline/preprocess_raw_events.py`,
  `data/manifests/timestamp_session_cleanup.json`; bỏ 2 dòng session null,
  11.715.474 event lặp, còn 30.733.288 event tháng. Chênh tổng 13 dòng so
  với output lưu sẵn NVIDIA. Ghi nhận nguyên nhân theo TV1 được người dùng
  chuyển lại ngày 20/11: chênh lệch do thứ tự timestamp trùng. Nguồn là giải
  thích của TV1; chưa có log đối chiếu từng event/session trong repo.
- First-seen: `pipeline/build_monthly_first_seen.py`,
  `data/manifests/monthly_first_seen.json`; 166.794 product, không null,
  chi phí tạo artifact chung 1,516 giây. Đã thu hẹp mô tả kiểm tra về đúng
  counts/khóa/null/bounds trong script; chưa có kiểm tra minimum độc lập từng
  product. Không thay code tính MIN hay kết quả manifest đã ghi.
- Command chạy lại và artifact path/checksum: xem `docs/event_timestamp.md`,
  `docs/timestamp_session_cleanup.md`, `docs/monthly_first_seen.md` và ba
  manifest tương ứng. Danh sách hai artifact cụ thể, schema/counts/checksum,
  đã ghi tại `docs/tv1_data_handoff.md` và
  `data/manifests/tv1_data_handoff.json` để TV2/TV3 tự tra cứu; không yêu cầu
  receipt, log ký nhận hoặc xác nhận đã đọc file.
- Review local: cú pháp ba script và JSON manifest hợp lệ; số dòng cleanup
  nhất quán và checksum liên kết cleanup → first-seen khớp trong manifest;
  `git diff --check` đạt. Không chạy lại CSV/Parquet thật hoặc GPU trong lần
  review này; không phát sinh số benchmark mới.
- Kiểm tra manifest bàn giao và liên kết hướng dẫn sau cập nhật: log
  `data/manifests/tv1_handoff_review.log`; đây là review metadata local,
  không phải kết quả chạy dữ liệu thật của TV2/TV3.
- Commit cập nhật nguyên nhân và manifest bàn giao: `ec26bee`; sau đó theo
  yêu cầu người dùng ngày 20/11/2026, bỏ receipt/gate xác nhận người nhận.
  Ba task được chấp nhận qua review code/docs/manifest, tích hợp vào main
  và xóa nhánh TV1 cũ. Manifest đủ thông tin để thành viên tự tra cứu.
  Không còn yêu cầu đối chiếu cuDF bắt buộc cho bản DuckDB đã chốt; chưa có
  benchmark model hoặc sequence/split cuối trong ba task này.

Năm task TV2 ngày 20/11 đã tích hợp vào main; lịch test cuối đã chốt trong [model_protocol.md](modeling/model_protocol.md). Kiểm chứng dữ liệu thật từ TV1 là task riêng ngày 21/11, trước E1. TV3 nhận script và trạng thái sẵn sàng qua [manifest TV2](../configs/tv2_handoff.json) và [hướng dẫn môi trường](../environment/README.md). Chưa có GPU runtime hoặc gói GRU/XLNet/E1–E4 được xác minh.

## Cập nhật phân công 5 thành viên — 20/11/2026

- Theo ảnh phân công người dùng cung cấp: TV4 phụ trách Demo & hỗ trợ report; TV5 phụ trách Report & Results. Vai trò TV1–TV3 và protocol giữ nguyên.
- Đã đồng bộ `AGENTS.md`, `README.md`, `docs/team_tasks.md`, `docs/experiment_matrix.md` và mục bàn giao này. Lịch TV4/TV5 gồm đủ các mốc trong ảnh; đường dẫn quy về cấu trúc repo: `app/`, `reports/`, `reports/figures/`, `reports/tables/`, `reports/slides/`.
- TV2 gửi metrics package chính thức cho TV4/TV5; TV4 giao figures/caption/references/license/AI statement cho TV5; TV5 đối chiếu logs với TV2 và hoàn thiện nội dung report/slides. Nhánh TV4 giữ `feature/tv4-demo-documentation`; nhánh phụ trách TV5 là `feature/tv5-report-results`.
- Kiểm tra: `git diff --check`; rà tham chiếu TV4/TV5 và số thành viên; đối chiếu đủ 10 dòng deadline trong ảnh cho mỗi vai trò; kiểm tra liên kết Markdown local của các file đã sửa. Đây là cập nhật kế hoạch, chưa tạo demo/report/slides hoặc kết quả experiment.
- Branch tích hợp: `main`; commit cập nhật phân công: `4bc361c`. Kiểm tra phạm vi bằng `git show 4bc361c --stat`. Người nhận TV4/TV5 chờ xác nhận; chưa đánh dấu Done theo quy tắc dự án.

## Bàn giao demo React/Vite — 20/11/2026

**Cập nhật sau review:** Người dùng duyệt tích hợp phần đã làm, giữ UI ở
trạng thái bản nháp. Các mô tả behavior bên dưới là mục tiêu; lỗi ID gốc,
catalog thiếu item, ẩn context khi chọn model chưa có output và xử lý data
rỗng được theo dõi tại [app/TODO.md](../app/TODO.md), không chặn lần tích hợp
này. Chưa nghiệm thu UI hoàn chỉnh hoặc inference thật. Report/slide outline
thuộc TV5 theo phân công cập nhật trên main.

- Commit implementation: `e90b0eb`; commit TODO và phạm vi duyệt bản nháp: `bcc0150` trên `tv4-demo`.
- Người dùng duyệt tích hợp ngày 20/11/2026; giữ tên nhánh thực tế `tv4-demo` cho lần bàn giao này. Kiểm tra độc lập `npm ci` và `npm run build` PASS; `git diff --check` sạch. Chưa kiểm tra tương tác trên trình duyệt; UI tiếp tục theo checklist, không đánh dấu UI hoàn chỉnh.
- Files created/updated:
  - `app/package.json`, `app/package-lock.json`, `app/index.html`
  - `app/src/main.jsx`, `app/src/styles.css`
  - `app/public/demo-data.json`
  - `app/README.md`, `README.md`, `.gitignore`
- Behavior:
  - History là prefix sau khi tách target; actual next item luôn hiển thị riêng kể cả khi ngoài Top-20.
  - Đổi model giữ session, subset, split và catalog; không lọc item đã xuất hiện trong history.
  - Product ID hiển thị dưới dạng ID gốc. GRU/XLNet không tạo ranking giả; UI báo chưa có prediction output.
  - Data bundled là toy TV2 từ `metrics/tv2-toy-day1/predictions.jsonl`, không phải kết quả dataset thật hoặc E1.
- Cách kiểm tra:

```bash
cd app
npm install
npm run dev
npm run build
```

Kết quả kiểm tra đã có: `npm install` PASS, `npm run build` PASS, Vite production bundle được tạo trong `app/dist/` và thư mục này bị ignore. Các output thật cho GRU/XLNet hoặc FastAPI inference vẫn pending cho TV2/TV3; demo không tự thay thế bằng prediction giả.

## Nhật ký bàn giao lịch sử

Các mục dưới giữ nguyên trạng thái tại thời điểm bàn giao. Những câu “chưa chốt lịch test” hoặc “CLI từ chối test” đã được quyết định mới phía trên thay thế; không dùng chúng làm hướng dẫn chạy hiện tại.

## Đồng bộ repo và đầu mối TV3 — 19/11/2026

- Thêm `configs/tv2_handoff.json`: command argv, input/output/expected metrics toy, checksum code/fixture chuẩn hóa LF, trạng thái pending cho data thật, GPU, GRU/XLNet và E1–E5. TV3 bắt đầu từ `environment/README.md`; Dockerfile yêu cầu image Merlin ứng viên cụ thể, chưa khẳng định đã có runtime GPU được pin.
- Giữ Python 3.10 cho môi trường CPU/toy; thay `hashlib.file_digest` bằng hash đọc chunk để bỏ phụ thuộc API Python 3.11. Runtime GPU không bị tự nâng Python. Đồng bộ runbook, README, preprocessing review, experiment matrix và team tasks; tách nhận dữ liệu thật ngày 21/11 khỏi chốt protocol. Giữ nhật ký cũ có nhãn lịch sử.
- Lệnh toy mới ghi vào `metrics/local/` (Git ignore), không trùng output lịch sử. Bỏ `.gitkeep` ở sáu thư mục đã có file; giữ snapshot/LICENSE, manifest và bằng chứng cũ.
- Kiểm tra: 13/13 unittest PASS, manifest checksum/command/expected metrics, cú pháp Python 3.10 và liên kết Markdown local đạt; log `metrics/tv2-environment-sync-tests.txt`. Thực thi local Python 3.13.12; chưa tạo Conda Python 3.10 hoặc build/chạy GPU Docker. Commit code/docs/manifest: `f5df636` trên main; người nhận TV3 chưa nghiệm thu môi trường GPU.

## Tích hợp năm task TV2 vào main — 19/11/2026

- Đã review và merge `feature/tv2-model-evaluation` tại `8b6a392` vào `main`, không conflict. Merge commit: `af280b91765a6e586dfdd20e69b9bab50e8d4e8c`.
- Phạm vi đạt review: chốt split/lịch test, catalog/K=20, Recall@20, NDCG@20 và baseline Popularity. File bàn giao theo từng task tại `docs/modeling/tv2_runbook.md`. Giữ các module nhỏ, không thêm model/dependency; test và output toy được giữ để tái kiểm tra.
- Kiểm tra: 13/13 unittest PASS (gồm Parquet, cumulative train-only, metric tính tay, lịch test cuối và test rỗng), `git diff --check` sạch. Log tại `metrics/tv2-final-test-tests.txt`. Nhánh TV2 đã push; commit này ghi bàn giao trên main.
- Kiểm chứng membership/counts/catalog thật sau TV1 bàn giao là task riêng ngày 21/11 trước E1; chưa có benchmark dataset/GPU hoặc xác nhận người nhận cho dữ liệu thật.

## TV2 — Chốt lịch test cuối sau review — 19/11/2026

- Thúy đã thống nhất: giữ daily train t/validation t+1 theo NVIDIA; sau khi cố định cấu hình bằng validation, test partition D bằng checkpoint sau train 1…D−1. D là day_index cuối thực tế của từng subset, xác minh từ membership đầy đủ; không train D hoặc chọn cấu hình/checkpoint bằng test. Quyết định này thay trạng thái chờ lịch test trong các bàn giao cũ bên dưới.
- Cập nhật protocol, runbook, mô tả bài toán và so sánh model. CLI Popularity cho phép test D với train-through D−1, từ chối test partition khác và báo lỗi khi test D rỗng. Thêm regression test lịch test cuối; nguồn daily training vẫn là notebook 03 NVIDIA tại pin f0ca2b5343dd1e40b5d2422b942f014b224f5c20, Apache-2.0; lịch test cuối là bổ sung của nhóm.
- Task 3 chốt protocol đã đủ nội dung theo bảng task cập nhật. Kiểm chứng cleaned sequence Parquet, catalog/vocabulary tuần, membership split và counts/runtime manifest thật được tách sang task tiếp nhận dữ liệu TV1 ngày 21/11, trước E1. Raw audit/membership sampling/raw subset không thay thế membership train/validation/test sau preprocessing. Chưa chạy GPU/dataset thật hoặc nghiệm thu dữ liệu.
- Kiểm tra cập nhật: `python -m unittest discover -s evaluation/tests -v` → 13/13 PASS; log tại `metrics/tv2-final-test-tests.txt`. Kiểm tra test D, chặn test trước D và test D rỗng; kết quả là toy, không phải benchmark thật. File bàn giao năm task ngày 20/11 được gom tại đầu `docs/modeling/tv2_runbook.md`; code giữ các module nhỏ hiện có.

## TV2 — Protocol, Recall/NDCG và Popularity — 19/11/2026

- Đã `git pull --ff-only origin main`: main tại `56efb2c` đã mới nhất; tạo nhánh phụ trách `feature/tv2-model-evaluation`. Commit code/protocol/test: `04cb5135079707ce4dbdcc09146e7f274b9c3bc7`. Commit bằng chứng/handoff theo sau trên cùng nhánh.
- Output: `docs/modeling/model_protocol.md`, `docs/modeling/tv2_runbook.md`, `evaluation/{data,ranking,run_popularity}.py`, `models/popularity.py`, fixtures/tests trong `evaluation/tests/`; kết quả nhỏ `metrics/tv2-toy-day1/`, test log `metrics/tv2-tests.txt`.
- Protocol split bám notebook 02 và `_save_time_based_splits_gpu`: công thức day_index nguồn sau Groupby, sort user_session, CuPy seed 1 đặt lại trong mỗi partition, ngưỡng ngẫu nhiên khoảng 80/10/10. Audit đọc membership thật và đếm session/item từng split, không thay thuật toán GPU bằng CPU. Candidate catalog từ vocabulary tuần fit trước split, K=20; technical IDs khai báo từ runtime và bị loại. Popularity chỉ đếm retained interactions train 1…t, một lần mỗi partition; điểm 0 cho catalog chưa thấy, tie encoded ID tăng dần.
- Đã giải thích cho TV2: notebook 03 train t, validation t+1 trên cùng model; vòng nguồn không chạy test dù notebook 02 có tạo test split. **TV2 chưa chọn lịch test cuối**; không coi đề xuất rolling test là đã được duyệt. CLI hiện chỉ chạy validation, từ chối test.
- Nguồn đối chiếu: NVIDIA `f0ca2b5343dd1e40b5d2422b942f014b224f5c20`, Apache-2.0; notebook 02/03, `transformers4rec/utils/data_utils.py`, `transformers4rec/torch/ranking_metric.py`, `tests/unit/torch/test_ranking_metrics.py`, `tests/unit/utils/test_data_utils.py`. Tree nhánh reference kiểm tra đúng `0cd72aa1d3abd17cd65d46b9c1314b4ea26db9a6`. Không sửa/copy nguyên code upstream; metric viết độc lập theo công thức single-target trên ranked IDs; Popularity/adapter do nhóm viết. LICENSE nguồn giữ nguyên trong snapshot.
- Lệnh thật: `python -m unittest discover -s evaluation/tests -v` → **11/11 PASS**, gồm Parquet layout, cumulative update, không đếm holdout/future train, padding, catalog, membership trùng, target hạng 1/20/21 và trung bình theo session. Python 3.13.12, PyArrow 23.0.1, Windows; không phải runtime GPU đã pin của nhóm.
- Toy run thật tại commit code trên: `python -m evaluation.run_popularity --sessions evaluation/tests/fixtures/sessions.jsonl --catalog evaluation/tests/fixtures/catalog.json --train-through 1 --subset toy --run-id tv2-toy-day1 --output metrics/tv2-toy-day1`. Recall@20 = 0.6666666666666666; NDCG@20 = 0.40922341623231767; 3 validation session. Có prediction output, counts, SHA-256 input/catalog/code và commit. Đây là dữ liệu tổng hợp, **không phải kết quả dataset hoặc E1**. `git diff --check` đạt.
- Còn thiếu: Parquet sequence, mapping/catalog tuần, GPU split membership/counts/runtime manifest thật từ TV1; lịch test TV2; run trên artifact thật và nghiệm thu người nhận. Không đánh dấu cả năm task Done chính thức. TV2/TV3 xem runbook để chạy; người nhận chưa xác nhận.

## Toàn bộ repo NVIDIA trên nhánh reference — 19/11/2026

- Theo yêu cầu của Thúy: nhánh `reference/nvidia-transformers4rec` chứa nguyên cây repo NVIDIA để đọc khi dựng code đồ án. Commit nhập nguồn: `e2859fd819c88875b7d7030478512b776d34f43e`; đã push origin, giữ parent lịch sử cũ `cf4b6043fbc881ab6f25a0fc6aa6e630c8bc97fd` bằng fast-forward, không force-push.
- Nguồn: https://github.com/NVIDIA-Merlin/Transformers4Rec.git tại `f0ca2b5343dd1e40b5d2422b942f014b224f5c20`. Toàn bộ 240 file Git quản lý và LICENSE Apache-2.0 giữ nguyên; tree `0cd72aa1d3abd17cd65d46b9c1314b4ea26db9a6`. Đây là bản đầy đủ file tại commit đã pin, không phải bản sao toàn bộ lịch sử Git upstream, dữ liệu ngoài Git hoặc runtime đã cài.
- Commit hướng dẫn trên `main`: `ed993c0`. `AGENTS.md`, `README.md`, `docs/references.md` hướng dẫn đọc nhánh bằng `git show` hoặc worktree rồi viết code ở nhánh thành viên. Snapshot rút gọn và manifest cũ trên main được giữ để truy vết các đánh giá trước.
- Worktree reference đã được tạo bằng công cụ Codex `create_worktree`, tên `nvidia-reference`, detached tại commit nhập nguồn. Vị trí tùy máy; tìm bằng `git worktree list`. Khi sandbox chỉ cho đọc checkout đồ án, dùng `git show` theo references.
- Kiểm tra thật: `git diff --quiet reference/nvidia-transformers4rec f0ca2b5343dd1e40b5d2422b942f014b224f5c20` trả 0; cả hai tree hash bằng nhau; đếm 240 file; 16/16 SHA-256 của manifest rút gọn khớp file trong worktree đầy đủ; `git status --short` worktree rỗng; `git diff --check` đạt.
- Chưa chạy preprocessing, model hoặc GPU benchmark trong task này. Người nhận chưa xác nhận kiểm tra; chưa đánh dấu Done chính thức theo AGENTS.md.

Không ghi secret hoặc credential vào file này. Cập nhật sau mỗi bàn giao có output thật.

## Nguồn NVIDIA và protocol — 19/11/2026

- Branch: `reference/nvidia-transformers4rec`.
- Commit chứa snapshot và hướng dẫn: `2a431b9`.
- Commit NVIDIA: `f0ca2b5343dd1e40b5d2422b942f014b224f5c20`.
- Artifact: `docs/vendor/nvidia-transformers4rec/`, `docs/references.md`, `docs/modeling/model_protocol.md`.
- Cách kiểm tra: đối chiếu SHA-256 của từng file upstream với manifest.json; đọc LICENSE, protocol và hướng dẫn. Script nhập nguồn: `python scripts/fetch_nvidia_reference.py --help`.
- Output thật: đã tải 16 file upstream (856298 bytes); tất cả SHA-256 khớp manifest; kiểm tra cú pháp script và `git diff --check` đạt.
- Chưa chạy: GPU runtime, train/inference hoặc benchmark. Chưa chốt các điểm dữ liệu còn mở với TV1.
- Người nhận: TV1/TV3 và các thành viên triển khai; trạng thái kiểm tra của người nhận: chờ xác nhận. Chưa đánh dấu Done theo quy tắc dự án.

## Hai task đọc model và định nghĩa bài toán — 19/11/2026

- Branch: `reference/nvidia-transformers4rec`; commit tài liệu: `1e0e2ec`.
- Files: `docs/modeling/model_comparison.md`, `docs/modeling/next_item_problem.md`.
- Đầu ra: bảng ba model, cấu hình tham khảo có nguồn, ví dụ prefix/target/Top-20 và hướng dẫn đọc Notebook 03.
- Kiểm tra: đối chiếu cell cấu hình trong notebook snapshot f0ca2b5; tất cả link local trong hai file tồn tại. Chạy `git show 1e0e2ec --stat` để xem phạm vi bàn giao.
- Giới hạn: tài liệu khái niệm đã soạn; chưa có run model. Các điểm TV1 cần xác nhận giữ nguyên trong protocol và note cá nhân local.
- Người nhận/kiểm tra: Thúy đọc và giải thích lại, TV1 đối chiếu format; chờ xác nhận, chưa đánh dấu Done.

## Dọn repo — 19/11/2026

- Giữ nguyên các thư mục chức năng đã thống nhất; chuyển snapshot nguồn từ root vào `docs/vendor/` và tài liệu model vào `docs/modeling/`.
- Đóng gói nguyên bản 8 tài liệu bối cảnh cũ vào `docs/archive/context-history.zip`; chỉ dùng để tra lịch sử. Yêu cầu môn học giữ ở `docs/course_requirements.txt`; runbook giữ ở `docs/team_tasks.md` và bỏ cột lịch cũ, dùng lịch AGENTS.md.
- Gộp hướng dẫn đối chiếu NVIDIA vào `docs/references.md`; README là mục lục tài liệu hiện hành. Các đường dẫn bàn giao ở mục trước đã cập nhật theo vị trí mới; commit cũ vẫn là lịch sử tạo nội dung.
- Kiểm tra: ZIP đọc được và khớp byte với 8 bản gốc trước khi dọn; 16 checksum upstream giữ nguyên; link Markdown local tồn tại; script nhập nguồn đúng cú pháp. Chưa có benchmark mới.
- Note cá nhân giữ local và vẫn bị .gitignore loại khỏi commit.

## Đồng bộ split và daily fine-tuning — 19/11/2026

- Branch: `main`; commit thay đổi: `14e4341`.
- Đã fetch và merge origin/main; local đã cập nhật, không có conflict.
- Theo quyết định người dùng: đồng bộ next_item_problem, model_protocol, AGENTS, references và team_tasks sang khoảng 80/10/10 session trong từng ngày; daily fine-tuning train ngày t, validation ngày t+1.
- Kiểm tra: `git diff --check`; tìm quy tắc split cũ trong các tài liệu hiện hành đã sửa; đối chiếu notebook 02/03 trong snapshot. Không sửa upstream.
- Chưa chạy model/benchmark. Session vượt cutoff, lịch test cuối và mapping qua ngày còn cần TV1/TV2 xác nhận. Người nhận chưa xác nhận; chưa đánh dấu Done.

## TV1 task 2 — Đọc preprocessing NVIDIA — 19/11/2026

- Branch: `feature/tv1-data`; commit tài liệu: `6c70594`.
- Output: `docs/preprocessing_review.md`; README đã có link tra cứu.
- Nội dung: sơ đồ raw CSV → Parquet, danh sách bước đúng thứ tự, cell tham chiếu, schema 10 cột đầu ra, ví dụ xử lý lặp và các phần nhóm bổ sung theo protocol hiện hành.
- Kiểm tra: đọc trực tiếp code cell notebook 01; SHA-256 khớp manifest nguồn f0ca2b5343dd1e40b5d2422b942f014b224f5c20; `git diff --check` đạt. Lệnh tái kiểm tra có trong tài liệu.
- Đây là đầu ra thật của task đọc hiểu, không phải log thực thi preprocessing. Tạo Parquet thuộc task sau; không dùng số liệu tutorial như kết quả nhóm.
- Người nhận: TV1/TV2/TV3; chờ xác nhận đã kiểm tra tài liệu, chưa đánh dấu Done chính thức theo AGENTS.md.

## Chốt năm điểm preprocessing theo tutorial — 19/11/2026

- Theo quyết định mới nhất của Thúy: dùng đúng source sort không thêm khóa phụ CSV, giữ 20 item cuối, giữ session qua ngày và day_index theo công thức nguồn, fit workflow/mapping trên tuần của từng subset trước split, tính first-seen trên tháng trước lọc tuần.
- Mục này thay thế các trạng thái chờ chốt session/mapping và quy định train-only trong các bàn giao trước; các mục cũ giữ để tra lịch sử. Lịch test cuối cùng vẫn chờ TV2 xác nhận.
- Đã đồng bộ AGENTS, README, preprocessing_review, model_protocol, next_item_problem, model_comparison, references, team_tasks, experiment_matrix và data/README. Catalog chung dùng product ID thực từ vocabulary tuần; token kỹ thuật không được gợi ý. Popularity là baseline nhóm, chỉ đếm train; model baseline vẫn chỉ dùng product ID.
- Nguồn: snapshot NVIDIA f0ca2b5343dd1e40b5d2422b942f014b224f5c20, notebook 01/02/03, data_utils.py và prediction_task.py; chi tiết code cell trong preprocessing_review.md. Upstream được giữ nguyên.
- Kiểm tra: đối chiếu code cell và checksum manifest; kiểm tra link Markdown local, quy định cũ trong tài liệu hiện hành và git diff --check. Chưa chạy preprocessing, GPU model hoặc benchmark. Chưa có xác nhận nghiệm thu của người nhận.
- Trạng thái Git: cập nhật tài liệu trong working tree, chưa commit/push ở lần bàn giao này; chưa đánh dấu Done chính thức.

## TV1 raw audit trước sampling — 19/11/2026

- Branch: `feature/tv1-data`; commit kết quả và script: `98a60e7`.
- Output: `data/raw_audit.csv`, `data/manifests/raw_audit_manifest.json`; hướng dẫn tại `docs/raw_audit.md`.
- Command: `.venv/bin/python pipeline/raw_audit.py --input /Users/nguyenbaochau/Downloads/2019-Oct.csv`.
- Output thật: 42.448.764 event toàn tháng; 8.829.315 event tuần đầu. Counts distinct, missing 9 cột, event type và ngày trong CSV. Runtime khoảng 148,95 giây; peak process RSS 997.081.088 bytes trên macOS.
- Kiểm tra: tổng event type/ngày bằng tổng dòng; bounds missing/distinct; tuần không vượt tháng; input size/mtime giữ nguyên; SHA-256 input và script trong manifest; `git diff --check` đạt.
- Không commit CSV nguồn, không làm sạch/sampling hoặc tạo sequence. Người nhận TV1/TV2/TV3 chưa xác nhận; chưa đánh dấu Done chính thức.

## TV1 — Chọn session bằng seed cố định — 19/11/2026

- Branch: `feature/tv1-data`; commit kết quả: `277abcf`.
- Script: `pipeline/sample_sessions.py`; command: `.venv/bin/python pipeline/sample_sessions.py --input /Users/nguyenbaochau/Downloads/2019-Oct.csv --seed 42`.
- Manifest: `data/manifests/session_sampling_manifest.json`; tài liệu: `docs/session_sampling.md`.
- Output thật tại `data/subset/session_ids/`: 187.563 / 469.728 / 938.071 / 1.877.365 session cho 10/25/50/100%. Danh sách CSV lớn giữ local theo quy tắc artifact; manifest ghi đường dẫn, seed, hash rule, counts và checksum để tái tạo.
- Kiểm tra PASS: ID không null/trùng, đúng hash threshold, tập lồng nhau, 100% bằng population; bốn checksum output khớp manifest, checksum input khớp raw audit; `git diff --check` đạt.
- Chưa xuất raw event subset hay chạy preprocessing. Người nhận chưa xác nhận; chưa đánh dấu Done chính thức theo AGENTS.md.

## TV1 — Xuất raw subset theo session — 19/11/2026

- Branch: `feature/tv1-data`; commit script/output nhỏ: `45554ea`.
- Đã fetch và merge origin/main cùng origin/feature/tv1-data: không có thay đổi mới hoặc conflict tại lần bàn giao này.
- Command: `.venv/bin/python pipeline/export_raw_subsets.py`.
- Output: raw CSV local tại `data/subset/raw_week/`; manifest `data/manifests/raw_subset_manifest.json`, bảng `data/manifests/raw_subset_counts.csv`, hướng dẫn `docs/raw_subsets.md`.
- Counts event/session/user/item: 10% = 882808/187563/163847/63398; 25% = 2213138/469728/356271/87247; 50% = 4421037/938071/601608/103940; 100% = 8829314/1877365/957543/118333.
- Kiểm tra PASS: input/membership checksums; header 9 cột; counts nguồn/output; số event chính xác theo từng session; không có session ngoài membership; bốn output checksums khớp manifest; `git diff --check` đạt. 100% ít hơn raw-week audit một dòng thiếu session.
- Dữ liệu giữ event lặp và session một event; chưa phải cleaned sequence. Không commit raw CSV lớn. Người nhận chưa xác nhận kiểm tra; chưa đánh dấu Done chính thức.

## Xác nhận của người nhận — Raw subset TV1

Phương án bàn giao là tái tạo từ CSV nguồn cùng SHA-256. Xem [lệnh tái tạo và cách đối chiếu](raw_subsets.md#người-nhận-tái-tạo-và-xác-nhận).

- Tái tạo nội bộ: xuất đủ bốn CSV với đường dẫn counts riêng. SHA-256 raw và danh sách membership khớp bản gốc. Bảng counts khớp từng byte, số event từng session khớp nguồn và tổng kiểm tra băm theo dòng không phụ thuộc thứ tự khớp bản gốc. SHA-256 toàn file CSV khác giữa hai lần xuất.
- Trạng thái: chờ người nhận kiểm tra độc lập.
- Người nhận và ngày kiểm tra:
- SHA-256 raw và bốn danh sách session:
- SHA-256 và counts của bốn CSV:
- Kết quả đối chiếu membership và số event từng session:
- Xác nhận Done:

## Tích hợp ba task raw TV1 vào main — 19/11/2026

- Theo yêu cầu của Thúy, merge `origin/feature/tv1-data` tại `f7fce3e51043397f8d93208bc1e036dcc71b2629` vào `main`, không conflict. Merge commit: `d5086ee20c2840d367241a4f682547ccaea6f17e`.
- Phạm vi: raw audit, danh sách session stable hash và raw subset tuần đầu; giữ nguyên các manifest lịch sử và counts TV1 đã commit. Không có raw CSV lớn được thêm vào Git.
- Review code: ba task đạt; RSS được chuẩn hóa cho Linux/macOS, export có `--counts` và chống ghi đè/trùng đường dẫn. Đã kiểm tra counts/manifest/checksum nguồn ở các lần review trước.
- Kiểm tra fix trên dữ liệu nhỏ: 200 session, 501 event hợp lệ; cả bốn subset giữ đúng multiset của chín field, gồm event lặp/session một event. Counts cũ được giữ nguyên khi dùng đường dẫn riêng; đích tồn tại hoặc trùng nhau bị từ chối. Đổi đơn vị RSS kiểm tra bằng giá trị mô phỏng Linux/macOS, không phải đo bộ nhớ thật trên Ubuntu.
- Cập nhật README, data/README và team_tasks để phân biệt membership, raw event subset và sequence; liên kết hướng dẫn tái tạo và trạng thái nghiệm thu.
- Chưa chạy lại toàn bộ raw hoặc truy cập bốn CSV thật trên máy TV1. Hướng dẫn tái tạo và kiểm tra nội bộ của TV1 đã có; xác nhận độc lập của người nhận vẫn để trống. Merge/review code không thay thế bước này; ba task chưa Done chính thức.
- Kiểm tra lại tài liệu: `git diff --check`, cú pháp ba script và các liên kết Markdown local trong tài liệu vừa sửa; trạng thái đồng bộ main kiểm tra qua Git sau khi push.

## TV4 — Review model output contract — 20/11/2026

- Tài liệu [output contract](../app/output_contract.md), commit `dd22733`, nhánh `feature/tv4-demo-documentation`. Đối chiếu main `b40cd76`, code TV2 `7277b65` và cây nguồn NVIDIA đã pin.
- Kiểm tra từ root: chạy khối `Read-only toy verification` trong tài liệu, `python3 -m unittest discover -s evaluation/tests -v` và `git diff --check`. Xác minh 31 link Markdown local trong tài liệu. Toy có 3 dòng với target hạng 1, hạng 20 và miss. Mapping khớp catalog 23 item, còn fixture UI lưu 21 item dưới dạng chuỗi encoded ID. Unittest đạt 12, skip 1 vì thiếu pyarrow.
- Trạng thái: chờ TV2 duyệt format bàn giao, score/rank, mapping/session key và run package dùng cho demo. Hai log runtime trên nhánh TV2 báo thiếu Transformers4Rec. Chưa nghiệm thu với artifact thật và chưa đánh dấu Done.

### TV4 — Tái tạo fixture demo bằng prediction toy

- Commit `1ff916b` trên `feature/tv4-demo-documentation`. [README demo](../app/README.md#prediction-data) ghi lệnh chạy Popularity và export sang JSON React. [Contract](../app/output_contract.md) có ví dụ một dòng prediction toy và đề xuất target rank `null` khi miss.
- Chạy lại CLI Popularity và exporter cho file khớp từng byte với fixture đã commit. Verify trả về 3 session, target hạng 1, hạng 20 và miss, catalog nguồn/demo đều có 23 ID gốc. Build Vite đạt, unittest đạt 12 và skip 1 do thiếu pyarrow. TV2 vẫn cần duyệt contract production.

## Duyệt task đọc output contract TV4 — 21/11/2026

- Người dùng đã review và yêu cầu merge phần đề xuất contract của TV4 tại `5b2df90c099bdafcba9389dab0b09102fef1c28e` vào main. Task đọc hiểu/lập danh sách field và dependency được chấp nhận; không coi đây là nghiệm thu UI hoàn chỉnh hoặc contract production đã được TV2 duyệt.
- File đích: [app/output_contract.md](../app/output_contract.md); các việc chờ bàn giao tại [Dependencies](../app/output_contract.md#dependencies). Bản này chia session predictions và run results E1–E5, ghi rõ cấu hình dự kiến/thực tế, batch/tài nguyên, nguồn metric và người phụ trách dependency.
- Tích hợp cùng exporter toy, fixture ID gốc đủ 23 item, README và cập nhật TODO đã review. Không thay model, metric hoặc benchmark protocol. Các việc UI còn lại tiếp tục theo app/TODO.md; score/artifact thật và metrics package chờ đầu mối tương ứng trong Dependencies.
- Kiểm tra trước merge: hai ví dụ JSON hợp lệ, 23 link local tồn tại, verification toy đạt (target hạng 1/20/miss; catalog 23 item), export từ run toy mới khớp fixture về nội dung, git diff --check sạch. Nhánh TV4 được xóa sau khi main push thành công theo yêu cầu người dùng; commit merge tra bằng lịch sử Git của mục này.

## TV4 — Duyệt và tích hợp prediction mẫu — 24/11/2026

- Người dùng xác nhận TV2 đã duyệt format và yêu cầu tích hợp vào main. Task tạo file prediction mẫu được chấp nhận; đây không phải nghiệm thu benchmark hoặc UI cuối.
- Commit tích hợp: `c41f191`. Nguồn TV4: `callmeshinny/demo-big-data` tại `643634af898ea4a9d7145ea918a01009880491d4`.
- Đầu ra: `app/samples/demo-data.json`, `app/samples/sample-predictions.csv`, `app/samples/README.md`; adapter `app/export_prediction_samples.py`. Giữ nguyên hai artifact nguồn; đổi tên adapter và hướng dẫn module cho repo nhóm. Không nhập UI hoặc report từ repo standalone.
- Kiểm tra: 4 test adapter/sample từ repo nguồn PASS khi trỏ tới module và samples đã tích hợp; CSV khớp JSON, target/rank và catalog. 6 run/8 session mẫu đã đối chiếu với prediction nguồn: prefix, target và ranking ID gốc khớp; catalog 23 sản phẩm, 20 recommendation/session. `git diff --check` sạch.
- Lệnh kiểm tra tại root: `python -B -m app.export_prediction_samples --run metrics/tv2-toy-day1=evaluation/tests/fixtures/catalog.json --output metrics/local/tv4-sample-integration-check.json` đã chạy PASS, xuất 3 session toy và CSV. Đảm bảo metrics/local tồn tại; lệnh ghi đè file output nếu chạy lại.
- UI main vẫn dùng fixture legacy riêng; mẫu multi-run nằm ở app/samples để không thay schema UI ngoài scope. Score null do nguồn chưa xuất. Truy vết riêng mapping/vocabulary null khi nguồn không cung cấp; catalog có ánh xạ ID và SHA-256. Không tự tạo score hoặc kết quả benchmark.
