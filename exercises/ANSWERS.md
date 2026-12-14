# Bài làm Ngày 27 · FinOps

Họ tên: Trieu Hai Dang Trinh
Mã sinh viên: 2A202603874

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. B rẻ hơn khoảng 20.0 lần mỗi call ($0.0005 so với $0.0100), nhưng đắt hơn 3.92 lần mỗi resolved ticket ($0.6486 so với $0.1652). Human escalation $1.50 là thành phần lớn nhất của B.
2. Giải phương trình tổng chi phí: 3cA + 8(1.50+x) = 4cB + 30(1.50+x), suy ra x ≈ $0.0124/ticket (dùng chi phí call chưa làm tròn).
3. Các chỉ số per-call/per-token bỏ qua số lần retry, tool, escalation và tỷ lệ giải quyết; cần đo trên toàn bộ ticket và mẫu số resolved.

## Bài 2 · Visibility & attribution

1. Tenant tốn nhất là acme ($0.1320); `(untagged)` là $0.0270, nên cần cảnh báo độ tin cậy attribution.
2. Gateway nên validate user/feature/model bắt buộc, tự gắn từ authenticated context và chỉ reject thiếu sau khi có fallback hợp lệ; theo dõi quarantine thay vì chặn mọi request.
3. Bắt đầu bằng showback để kiểm chứng dữ liệu và hành vi; chargeback sớm có rủi ro tranh chấp do tag sai.

## Bài 3 · Routing & cascade theo Pareto

1. Chọn threshold 0.6: resolution 90.5%, $0.00199/resolved, tiết kiệm khoảng 75.7% so với Sonnet-only $0.00819.
2. Khi human_cost_usd=$1.5, threshold tối ưu có thể tăng vì escalation thất bại đắt; phải đo lại sweep cùng baseline.
3. Threshold cao làm escalation gần 100%; từ đó trả cả Haiku và Sonnet, nên cascade có thể vượt large-only.
4. Cần replay traffic đại diện, confidence calibration, drift/segment analysis, latency, safety, human capacity và canary/rollback.

## Bài 4 · Prompt caching

1. Break-even là 20.8% (TTL 5m) và 51.3% (TTL 1h); TTL 1h chỉ đáng trả thêm khi độ bền prefix đủ lớn.
2. Order ID thay đổi ở đầu nên mỗi prefix gần như miss, nhưng miss vẫn chịu write premium.
3. Với hit 80%, output cost là $0.0100/$0.01004, khoảng 49.8%; tiếp theo tối ưu output tokens/model.
4. Không thực hiện: không cài llama.cpp và không có runtime/model phù hợp trong môi trường.

## Bài 5 · Semantic-cache trap

1. Ở threshold 0.85, false-hit rate 87.5% (7/8); false hit có thể trả nhầm thông tin đơn hàng/khuyến mại.
2. 0.95 loại bỏ false hit nhưng đồng thời loại cả true hit; kết quả đo là 0 hit.
3. Guard không phát hiện khác biệt không chứa entity như có/không, ngày viết bằng chữ, hay điều kiện ngữ nghĩa.
4. Không đo Gemini; embedding thật thường làm paraphrase cao hơn và có thể làm near-miss khó phân biệt hơn nếu không guard.

## Bài 6 · Log sampling

1. Đo được 5.9x (50,000 xuống 8,538), thấp hơn 10–100x vì giữ toàn bộ trace WARN/ERROR/chậm/đắt và tỷ lệ INFO/DEBUG.
2. Một bucket chung giữ hoặc bỏ toàn trace nhất quán, bảo toàn context và tránh trace bị rời mảnh.
3. Tail sampling mới biết latency/cost/error sau khi trace xảy ra; head sampling có thể bỏ các outlier chưa biết.
4. Giữ 10–20% INFO theo bucket, tăng sampling theo endpoint/incident và đặt ngân sách; vẫn giữ 100% anomaly.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất nhưng fail eval min và regression; scale-to-zero rẻ hơn nhưng fail latency/TTFT. Candidate cascade 0.6 là PASS.
2. Dùng warm pool/minimum replicas hoặc pre-warm trước giờ cao điểm để giảm TTFT mà vẫn scale phần lớn capacity về zero.
3. Không có savings nghĩa là không đạt mục tiêu thay đổi, dù chất lượng không giảm; gate bảo vệ chi phí triển khai và tính kỷ luật.
4. Chạy trong CI/release gate trước đổi router/config; override chỉ thuộc owner có phê duyệt FinOps/SRE và ghi audit.
