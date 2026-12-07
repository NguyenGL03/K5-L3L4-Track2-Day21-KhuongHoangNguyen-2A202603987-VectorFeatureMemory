# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Khương Hoàng Nguyên · MSSV: 2A202603987 · Mã học viên (`--team`): 2A202603987

Máy đo dùng Intel Core i7-11800H (8 lõi vật lý, 16 luồng), 23,8 GiB RAM Windows nhận diện, Windows 11 Home Single Language 64-bit và `compose.yaml`.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Xác thực, tra cứu nghiệp vụ và quyết định | ≥ 75 (phần ngân sách còn lại) | Dành tối đa 25 ms p99 cho tra vector để tổng luồng không vượt 100 ms; phải đo lại từng thành phần trong tích hợp. |
| Tra vector | ≤ 25 (p99) | Hạn mức kỹ thuật của đề bài; dành phần ngân sách còn lại cho các bước khác. |

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình che khuất các yêu cầu chậm ở đuôi; p99 giới hạn độ trễ mà 99% yêu cầu đạt được, phù hợp hơn với luồng phê duyệt có ngân sách cứng. Cần xem thêm p99.9 và phân bố theo thời điểm khi triển khai.

**A2.** Exact search trên PaySim có p50 **16,550 ms** và p99 **31,809 ms**. [fraud.csv, `index=none`](../results/fraud.csv)

Với đúng đường exact đã đo trên 70.119 hàng, p99 31,809 ms đã vượt hạn mức 25 ms, nên đường này chưa đạt SLO ngay ở cỡ dữ liệu thử. Kết quả không chứng minh exact luôn không dùng được: có thể tối ưu phần cứng/lọc hoặc đổi thiết kế. Chỉ nên kết luận ANN hay exact theo benchmark cùng tải, cùng dữ liệu và yêu cầu chất lượng; mốc bắt buộc phải được xác định bằng điểm exact vượt SLO, hiện đã xảy ra ở phép đo này. [fraud.csv, dòng 2](../results/fraud.csv)

**A3.** QPS tăng tới 1.268 ở 4 client, giảm còn 936 ở 8 rồi dao động; p99 vượt 25 ms từ 8 client và tăng tới 277,37 ms ở 64. Đây là vùng bão hòa/đầu gối xấp xỉ 4–8 client, không phải một điểm gãy chính xác vì phép đo closed-loop có nhiễu. `L=X*R` lần lượt xấp xỉ 1, 2, 3,99, 8, 16,01, 32,06, 64,45, gần `conc`; phép kiểm Little phù hợp với số liệu. Để phục vụ 2.000 TPS, phép chia theo điểm 4 client là `ceil(2000/1268)=2` replica. Đây là ước lượng lý tưởng; cần dự phòng, đo open-loop và xác nhận p99 khi có ghi/xoá trước khi chọn capacity. [ramp.csv](../results/ramp.csv)

Số đo tăng tải dùng `pg-hnsw`, `ef_search=40`. [ramp.csv](../results/ramp.csv) · [ramp.png](../results/ramp.png)

| Client (`conc`) | QPS | Trung bình (ms) | p99 (ms) | `L=X*R` |
|---:|---:|---:|---:|---:|
| 1 | 251.9 | 3.97 | 14.65 | 1.00 |
| 2 | 790.0 | 2.53 | 5.11 | 2.00 |
| 4 | 1268.0 | 3.15 | 7.75 | 3.99 |
| 8 | 936.0 | 8.55 | 30.37 | 8.00 |
| 16 | 1625.7 | 9.85 | 27.91 | 16.01 |
| 32 | 1526.8 | 21.00 | 69.66 | 32.06 |
| 64 | 1216.3 | 52.99 | 277.37 | 64.45 |

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| Engine | `--opt` | Build (s) | Dung lượng (MiB) | RAM (MiB) | Điểm đo `--set` | Recall@10 | QPS | p99 (ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | Mặc định | 95.1 | 371.1 | 891.9 | `ef_search=20` | 0.9084 | 2922.6 | 6.09 |
| `pg-vchordrq` | Mặc định | 11.8 | 394.4 | 879.0 | `probes=10` | 0.9033 | 1733.8 | 12.50 |
| `qd-int8` | Mặc định | 9.1 | 1049.0 | 543.2 | `ef=32` | 0.9016 | 2649.0 | 5.17 |

Các hàng trên dùng 8 client. Dung lượng PostgreSQL lấy theo kích thước index, còn dung lượng Qdrant theo kích thước bộ sưu tập trên đĩa. [sweep.csv](../results/sweep.csv) · [pareto.png](../results/pareto.png)

VectorChord build trong 11,8 s so với 95,1 s của HNSW, nhanh khoảng 8,1 lần ở cấu hình sweep này; index 394,4 MiB lại lớn hơn HNSW 371,1 MiB khoảng 6,3%, và điểm đo có QPS thấp hơn (1.733,8 so với 2.922,6) cùng p99 cao hơn. Đây là hai điểm cấu hình khác nhau, không phải so sánh cùng recall/độ chính xác. `halfvec` dùng 16 bit/giá trị thay cho 32 bit của `float4`, nên phần dữ liệu vector thô lý thuyết xấp xỉ một nửa; report này không có benchmark halfvec riêng để xác nhận mức giảm index/RAM hay QPS. Ít byte hơn có thể giảm băng thông bộ nhớ và I/O, nhưng kết quả phụ thuộc rescoring, overhead index và tải.

**B2.** Ba lượt lặp `pg-hnsw`, `ef_search=40`, 8 client ghi **778,8**, **1.969,6** và **1.971,4 QPS**. Cả ba có recall@10 **0,9538**. [sweep.csv, các lượt lặp lúc 15:25:59, 15:26:14 và 15:26:28](../results/sweep.csv)

Không thể suy ra ngưỡng khác biệt tối thiểu đáng tin chỉ từ ba lượt. QPS trải từ 778,8 đến 1.971,4 (biên độ khoảng 2,53 lần) trong khi recall giữ nguyên 0,9538; vì vậy chênh lệch nhỏ hơn độ phân tán này chưa đủ bằng chứng. Cần thêm lượt lặp có kiểm soát, báo median/khoảng tin cậy và so sánh cấu hình xen kẽ để giảm ảnh hưởng tải nền. [sweep.csv, các lượt lặp](../results/sweep.csv)

**B3.** Bảng PaySim (`results/fraud.csv`):

| Index | Tham số | Lượt | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|---:|
| Exact | `index=none` | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 31.809 |
| HNSW | `m=16`, `ef_search=5` | 1 | 0.4759 | 0.5006 | 0.8643 | 0.9659 | 1.602 |
| HNSW | `m=16`, `ef_search=5` | 2 | 0.4892 | 0.5007 | 0.8833 | 0.9676 | 1.807 |
| HNSW | `m=4`, `ef_search=5` | 1 | 0.4247 | 0.5003 | 0.8449 | 0.9532 | 1.554 |
| HNSW | `m=4`, `ef_search=5` | 2 | 0.4320 | 0.5004 | 0.8632 | 0.9625 | 1.132 |
| IVFFlat | `lists=265`, `probes=1` | 1 | 0.8793 | 0.9995 | 0.8895 | 0.9784 | 1.330 |
| IVFFlat | `lists=265`, `probes=32` | 1 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 8.308 |

Các dòng trên lấy từ [fraud.csv](../results/fraud.csv), theo thứ tự dòng 2, 3, 12, 8, 17, 21 và 25. Tệp cũng có các mức `ef_search` và `probes` còn lại.

- **B3a.** HNSW `m=16, ef_search=5` và `m=4, ef_search=5` chỉ trả khoảng 5/10 hàng (fill ≈0,50), vì quá trình tìm kiếm và lọc ứng viên không đủ để lấp top-10; truy vấn có thể trả thiếu mà không phát sinh exception. Theo dõi `returned_k/fill`, tỷ lệ truy vấn thiếu k, recall/catch trên mẫu gán nhãn và p99; không coi truy vấn thành công là đủ. [fraud.csv, dòng 3, 8, 12, 17](../results/fraud.csv)
- **B3b.** Lấy trung bình hai lượt có `ef_search=5`: m=16 recall 0,4826 so với exact 1, tức giảm 51,75 điểm phần trăm; catch giảm từ 0,8915 xuống 0,8738, tức 1,77 điểm. Với m=4, recall trung bình 0,4284 (giảm 57,17 điểm), catch trung bình 0,8541 (giảm 3,75 điểm). ANN làm mất các láng giềng gần nhất; fill chỉ khoảng 0,5 và phần hàng xóm được tìm thấy có thể giữ tín hiệu fraud nên recall giảm mạnh hơn catch. Đây là hai lượt mỗi cấu hình, nên chênh lệch catch còn nhiễu và cần lặp thêm. [fraud.csv, dòng 2, 3, 8, 12, 17](../results/fraud.csv)
- **B3c.** Exact cho kết quả chuẩn nhưng p99 31,809 ms đã quá 25 ms trên 70.119 hàng. IVFFlat `probes=1` cho recall 0,8793, catch 0,8895, p99 1,330 ms; tăng probes lên 32 đạt recall/catch như exact nhưng p99 tăng lên 8,308 ms. Ở 100 triệu hàng, exact phải so sánh với nhiều vector hơn và có thể vượt ngân sách đáng kể; ngoại suy tuyến tính từ 70.119 hàng sẽ không đáng tin do cache, song song hoá, RAM/I/O và phân phối dữ liệu. Cần benchmark ở quy mô đại diện và chọn điểm Pareto theo p99 lẫn catch, không chỉ recall. [fraud.csv, dòng 2, 21, 25](../results/fraud.csv)
- **B3d.** PaySim có drift rõ: `fraud_rate_by_week` tăng mạnh ở các tuần cuối so với đầu kỳ ([paysim-stats.json](../data/paysim/paysim-stats.json)). Drift làm thay đổi base rate và quan hệ giữa giao dịch hiện tại với bộ nhớ láng giềng cũ; cần đo catch/AUC theo cửa sổ thời gian, cập nhật dữ liệu/đánh giá thường xuyên. SLO độ tươi 2 s chỉ đảm bảo bản ghi mới được tra thấy nhanh, không đảm bảo mô hình hoặc phân phối dữ liệu còn phù hợp.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C. Mỗi ô ghi **fill / recall@10 / p99 (ms)**. Cả 21 tổ hợp đều ghi `foreign_rows=0`. [branch.csv](../results/branch.csv)

| Chế độ | Chi nhánh 1 (9.78%) | Chi nhánh 18 (1.04%) | Chi nhánh 95 (0.20%) |
|---|---:|---:|---:|
| `post-filter` | 0.382 / 0.3640 / 3.006 | 0.045 / 0.0440 / 3.609 | 1.000 / 1.0000 / 1.434 |
| `iterative-strict` | 1.000 / 0.9203 / 5.242 | 1.000 / 0.9047 / 24.088 | 1.000 / 1.0000 / 1.358 |
| `iterative-relaxed` | 1.000 / 0.9260 / 6.511 | 1.000 / 0.9383 / 11.744 | 1.000 / 1.0000 / 1.772 |
| `exact-btree` | 1.000 / 1.0000 / 15.570 | 1.000 / 1.0000 / 4.348 | 1.000 / 1.0000 / 1.480 |
| `rls` | 0.382 / 0.3640 / 6.763 | 0.045 / 0.0440 / 4.628 | 1.000 / 1.0000 / 15.168 |
| `rls-iterative` | 1.000 / 0.9203 / 5.653 | 1.000 / 0.9047 / 14.986 | 1.000 / 1.0000 / 21.121 |
| `qdrant` | 1.000 / 0.9933 / 11.342 | 1.000 / 1.0000 / 4.431 | 1.000 / 1.0000 / 8.801 |

Kế hoạch PostgreSQL trong `branch.csv` dùng `btree bitmap + sort` ở cả ba chi nhánh cho `exact-btree` và cho mọi chế độ PostgreSQL tại chi nhánh 95. Các dòng PostgreSQL còn lại dùng `HNSW index scan`. Qdrant dùng filtered HNSW ở chi nhánh 1 và payload-index scan (exact) ở chi nhánh 18 và 95. [branch.csv, cột `plan`](../results/branch.csv)

- **C1.** Với `ef=40`, phép ước lượng thô số ứng viên thuộc chi nhánh là `40×share`: khoảng 3,91 ở chi nhánh 1 (9,78%), 0,416 ở chi nhánh 18 (1,04%) và 0,08 ở chi nhánh 95 (0,20%). So với k=10, fill kỳ vọng xấp xỉ 0,39, 0,042 và <0,01; đo post-filter lần lượt 0,382, 0,045 và 1,00. Chi nhánh 95 được planner chuyển sang exact `btree bitmap + sort`, nên heuristic HNSW không áp dụng. `foreign_rows=0` chỉ chứng minh không thấy dữ liệu ngoài phạm vi trong phép thử; vẫn có thể trả thiếu/0 hàng, nhầm ngữ cảnh hoặc chưa thử đúng người dùng. Phải kiểm tra cả fill, positive control, fail-closed và danh tính/chi nhánh mong đợi. [branch.csv](../results/branch.csv)
- **C2.** Ở chi nhánh nhỏ nhất (0,20%), PostgreSQL chọn `btree bitmap + sort`; mọi chế độ PG ở đó dùng đường exact. `exact-btree` tại chi nhánh 10% cho recall/fill 1, p99 15,570 ms. Quy tắc vận hành nên dựa trên benchmark và plan thực tế: exact có thể tốt khi tập sau lọc nhỏ, HNSW/iterative scan khi tập lớn; đặt ngưỡng theo p99 và recall chứ không chỉ phần trăm chi nhánh. [branch.csv](../results/branch.csv)
- **C3.** Tại chi nhánh 18, strict và relaxed đều fill 1; relaxed có recall 0,9383 và p99 11,744 ms so với strict 0,9047 và 24,088 ms trong lượt này. Strict giữ thứ tự gần nhất trong lúc iterative scan; relaxed có thể trả kết quả theo thứ tự gần đúng do sắp xếp nội bộ/điều kiện lọc. Bọc truy vấn bằng sort ngoài theo khoảng cách để bảo đảm thứ tự đầu ra; đo lại nhiều lượt vì đây là một lần chạy mỗi chế độ. [branch.csv](../results/branch.csv)
- **C4.** Kết quả `leak` (`results/leak-*.json`):

  Bộ thử có 8 dòng, mỗi dòng có `pass=true` theo kết quả mong đợi của phép thử. Các dòng mô phỏng cấu hình rò rỉ có `foreign_rows > 0`, đúng với mục đích kiểm tra. [leak-20261207-165133.json](../results/leak-20261207-165133.json)

| Phép thử | Dòng thấy được | Dòng ngoài chi nhánh | Kết quả |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | An toàn |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed |
| Pool giữ `SET` cấp session | 17605 | 17605 | Tái hiện rò chéo |
| View `security_invoker=false` | 180000 | 178136 | Tái hiện bỏ qua RLS |
| View `security_invoker=true` | 1864 | 0 | Được RLS bảo vệ |
| Hàm `SECURITY DEFINER` | 10 | 8 | Tái hiện rò qua top-k |
| Hàm `SECURITY INVOKER` | 2 | 0 | Được RLS bảo vệ |
| Role `etl_job` có `BYPASSRLS` | 180000 | 178136 | Bỏ qua RLS theo quyền role |

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| Pool session giữ ngữ cảnh tenant | 17605 | 17605 | Rò chéo; dùng `SET LOCAL` trong transaction, reset/rollback connection và kiểm thử tái sử dụng connection giữa hai tenant. |
| View chạy bằng quyền owner | 180000 | 178136 | Dùng `security_invoker=true`/owner không có quyền bypass; kiểm tra truy vấn view dưới role ứng dụng thường. |
| Hàm `SECURITY DEFINER` | 10 | 8 | Dùng `SECURITY INVOKER` nếu không cần elevated privilege; test gọi hàm top-k bằng role analyst, xác nhận `foreign_rows=0` và search_path an toàn. |
| Role `BYPASSRLS` | 180000 | 178136 | Hạn chế role này cho ETL riêng, không cấp cho ứng dụng; CI/audit kiểm tra membership, grants và `rolbypassrls`, đồng thời xác nhận role ứng dụng không thể `SET ROLE` sang role đó. |

  Các phép thử rò cố ý có `pass=true` nghĩa là lab xác nhận đúng kết quả mong đợi của ca mô phỏng, không phải các ca đó an toàn. Kết quả nhấn mạnh phải test cả request đổi tenant trên cùng pool, view, hàm và quyền role.
- **C5.** Qdrant không áp dụng PostgreSQL RLS thay cho ứng dụng: backend phải lấy `branch_id` từ danh tính đã xác thực, gắn filter trong mọi truy vấn, từ chối khi thiếu ngữ cảnh và không cho client tự chọn branch tuỳ ý. Payload index giúp lọc nhanh, nhưng là cơ chế truy vấn chứ không phải ranh giới phân quyền. Chi phí là thêm trách nhiệm ở gateway/backend, kiểm thử mọi endpoint, audit, và rủi ro lộ dữ liệu nếu một đường gọi quên filter. Kết quả lab cho thấy payload-index exact ở branch 18/95; Qdrant filtered HNSW ở branch 1. [branch.csv](../results/branch.csv)

## Phần D: cuộc đua giờ cao điểm

Dòng `2A202603987` tốt nhất trên máy đo dùng `qd-turbo`, build mặc định, `ef=48`. Lượt này đạt **2.371,5 QPS**, p99 **14,76 ms**, recall@10 **0,9419**, **0 ghost**, **0 lỗi** và `slo_met=True`. Điểm đua trên máy đo là **2.371,5**. [leaderboard.csv](../results/leaderboard.csv) · [Kết quả lượt race](../results/race-2A202603987-qd-turbo-20261207-162517.json) · [race-config.json](race-config.json)

Lượt này có `insert_lag_p99_s` **0,105 s**, `erasure_lag_p99_s` **0,092 s** và `write_ratio` **0,996** (99,6%). Lab ghi nhận **2.995/3.000** lượt chèn và **239/240** lượt xoá khách hàng. [Kết quả lượt race, mục `writes`](../results/race-2A202603987-qd-turbo-20261207-162517.json)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. A3 tăng tải: QPS giảm/dao động và p99 vượt 25 ms từ 8 client; chọn công suất chỉ từ điểm trước đầu gối, có dự phòng và xác nhận bằng open-loop.
2. B3: IVFFlat `probes=1` đạt recall 0,8793, catch 0,8895 và p99 1,330 ms; `probes=32` đạt catch 0,8915 như exact nhưng p99 tăng lên 8,308 ms. Nút `probes` đổi trade-off chất lượng/độ trễ.
3. C1: post-filter ở branch 18 chỉ fill 0,045 dù `foreign_rows=0`; cô lập đúng không đồng nghĩa trả đủ top-k. Iterative scan lấp đủ k nhưng p99 strict tới 24,088 ms.
4. C4: pool giữ `SET` làm lộ 17.605/17.605 dòng ngoài branch; view owner và `SECURITY DEFINER` cũng lộ. RLS cần kèm transaction-scoped context, view/function chạy quyền invoker và kiểm soát/audit role bypass.
5. C1/C2: hậu lọc ANN làm fill giảm ở branch lớn (branch 18 chỉ 0,045), còn tập nhỏ có thể dùng exact B-tree với fill/recall 1 và p99 1,480 ms ở branch 95. Vì vậy routing cần xét cardinality sau filter, chất lượng và p99; không thể chọn một index duy nhất chỉ theo QPS tổng. [branch.csv](../results/branch.csv)

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn đề xuất cho thử nghiệm production có kiểm soát: pgvector trong PostgreSQL hiện hữu làm nguồn dữ liệu chuẩn, vì lab đã kiểm tra được RLS và các đường lách trong cùng hệ thống. Giữ Qdrant làm phương án benchmark/đối chứng; chỉ tách sang đó khi backend filter, quyền truy cập, backup và quy trình xoá đã được duyệt và kiểm thử.

1. **Số đo:** race Qdrant `qd-turbo, ef=48`: p99 14,76 ms, 2.371,5 QPS tại recall 0,9419; catch@1% không được đo trên Cohere/race. Trên PaySim, điểm HNSW `m=16, ef_search=40` có catch 0,8842 (fraud.csv dòng 6), nhưng không cùng cấu hình/benchmark nên chỉ là tham chiếu. Ở chi nhánh gần 1% (branch 18), iterative-relaxed fill 1, post-filter fill 0,045. [race JSON](../results/race-2A202603987-qd-turbo-20261207-162517.json) · [fraud.csv](../results/fraud.csv) · [branch.csv](../results/branch.csv)
2. **Cô lập chi nhánh:** PostgreSQL dùng role ứng dụng NOBYPASSRLS, `ENABLE` + `FORCE ROW LEVEL SECURITY`, policy theo branch lấy từ ngữ cảnh tin cậy và `SET LOCAL` trong transaction. Leak lab tái hiện pool session, view owner, `SECURITY DEFINER` và role `BYPASSRLS`; các biến thể invoker/fail-closed cho kết quả 0 dòng ngoài branch. Còn rủi ro cấu hình grants, superuser, đường ETL và lỗi ở API/pool; cần CI regression, audit quyền và kiểm tra positive control.
3. **Dữ liệu nhạy cảm và quyền xoá:** Theo tóm tắt [LEGAL_NOTES](../docs/LEGAL_NOTES.md), NĐ 356 Điều 4 khoản 1 điểm k và khoản 2 nêu dữ liệu giao dịch/tài chính ngân hàng là nhạy cảm và cần phân quyền, quy trình, bảo mật; Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3, khoản 5 và NĐ 356 Điều 5 khoản 4 là các điểm cần đối chiếu bản chính thức. Lab đo erasure lag p99 0,092 s, nhỏ hơn nhiều mốc xử lý 20 ngày, nhưng mốc pháp lý là thời hạn quy trình chứ không thay tiêu chí xoá an toàn. Dùng lineage `customer_id` để xoá mọi vector và bản ghi liên quan, kiểm tra 0 ghost. PostgreSQL VACUUM thu hồi/tái sử dụng không gian của tuple đã xoá; Qdrant optimizer hợp nhất segment. Cả hai thao tác không tự chứng minh dữ liệu đã bị xoá an toàn khỏi mọi bản sao/backup. Không kết luận thay ngân hàng khi nào áp dụng ngoại lệ lưu giữ: pháp chế phải xác định căn cứ; nếu phải giữ hồ sơ, cần tách/cách ly theo quyết định đó và không tiếp tục phục vụ vector nếu chưa có căn cứ xử lý được phê duyệt.
4. **Vận hành theo TT 09/2020:** Chưa tự kết luận cấp độ hoặc phân loại vector; chủ hệ thống/pháp chế/an toàn thông tin cần phân loại theo Điều 5 và Điều 4, rồi xác định yêu cầu mã hoá lưu trữ theo Điều 8 khoản 3. Theo các yêu cầu tóm tắt trong LEGAL_NOTES, cần quy trình backup/restore và thử khôi phục (Điều 22), log tập trung có thời hạn và đồng bộ thời gian (Điều 26), tài khoản dịch vụ có người chịu trách nhiệm, least privilege và kiểm soát tài khoản quản trị (Điều 28, 30). Nếu thêm Qdrant, phải đánh giá/phê duyệt thành phần mới, tách môi trường, cấp quyền riêng, mã hoá/backup/log/khôi phục, kiểm thử an toàn và cập nhật rollback; hiệu lực hiện hành của thông tư cần được xác minh vì ghi chú chưa rà soát sửa đổi sau 2020.
5. **Rollback:** triển khai index mới song song hoặc giữ snapshot/cấu hình index cũ; chạy kiểm tra recall/catch, p99 và tenant isolation trước khi chuyển traffic. Nếu catch giảm, chuyển truy vấn về index/cấu hình cũ, dừng rollout và rebuild nền. Thời gian rollback chưa được đo trong lab; đặt mục tiêu vận hành sau khi diễn tập trên môi trường staging, không suy ra từ race 70–90 giây.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng; Cohere 100K chỉ proxy độ khó; closed-loop làm nhẹ đuôi do coordinated omission; 100K vector nằm trong RAM; sweep/ramp chạy trên máy cá nhân, không đại diện HA, mạng hay contention production; cấu hình fraud, branch và race dùng tập dữ liệu khác nhau nên không gộp trực tiếp các metric.

## Ghi chú dùng AI

Dùng OpenAI Codex để thiết lập CP0, chạy và gỡ lỗi các phép đo lab, thử cấu hình bằng `churn`, đối chiếu lượt `race` với leaderboard, chép số đo từ tệp kết quả và chạy `labkit`.

Các số A–D trong bản nháp đã được đối chiếu với CSV/JSON tương ứng; người học cần rà soát diễn giải, xác nhận lựa chọn kiến trúc và hoàn tất các quyết định phân loại/lưu giữ với đầu mối có thẩm quyền trước khi nộp.
