# StreamPulse | YouTube Growth Intelligence

**End-to-End Data Engineering · Analytics Engineering · Business Intelligence**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?logo=googlecloud&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-103B63) ![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)

StreamPulse là hệ thống ELT trên Google Cloud nhằm theo dõi sự tăng trưởng của kênh YouTube và các chương trình được chọn, từ thu thập API, lưu lịch sử snapshot, xây dựng kho dữ liệu đến phân tích tương tác bằng Power BI.

**Case study:** Vie Channel — Ca Sĩ Mặt Nạ (`@VieChannelOfficial`, `casimatna`).  
**Trạng thái:** Pipeline và dashboard MVP đã triển khai; đối soát KPI cơ bản đã thực hiện, kiểm thử toàn diện đang tiếp tục.

## 1. Project highlights

| Chỉ số tại 02/12/2026 | Kết quả |
|---|---:|
| Tổng lượt xem toàn kênh | **4,194,142,877** |
| Người đăng ký theo API | 11,500,000 |
| Tăng ròng lượt xem toàn kênh trong 7 ngày | **10,227,240 (+0.24%)** |
| Video được theo dõi | 265 |
| Lượt xem nhóm video theo dõi | 72,504,761 |
| Likes / Comments | 461,362 / 45,541 |
| Engagement rate | 0.70% |

![Executive Overview](docs/evidence/executive_overview.webp)

> Số liệu là snapshot ngày 02/12/2026, không phải dữ liệu live. Phạm vi toàn kênh khác với phạm vi video được chọn.

## 2. Business problem & objectives

YouTube Data API cung cấp các bộ đếm tích lũy tại thời điểm truy vấn, không cung cấp trực tiếp chuỗi snapshot lịch sử cần thiết cho bài toán này. StreamPulse lưu dữ liệu định kỳ để trả lời:

- Kênh đang tăng trưởng hay suy giảm? Tốc độ tăng trưởng 7/30 ngày ra sao?
- Video nào đóng góp nhiều nhất vào mức tăng lượt xem?
- Tương tác có biến động theo chu kỳ không?
- Các KPI trên dashboard có khớp với dữ liệu trong warehouse không?

## 3. End-to-end architecture

```mermaid
flowchart TD
    A[Google Compute Engine] --> B[Cron / Bash]
    B --> C[Python ingestion]
    Y[YouTube Data API] --> C
    C --> D[Local JSON + run metadata]
    D --> E[BigQuery RAW - JSON payload]
    E --> F[BRONZE - SQL extraction and typing]
    F --> G[STAGING - deduplication]
    G --> H[SILVER - dimensions and daily facts]
    H --> I[Power BI semantic model - DAX]
    I --> J[Interactive analytics reports]
    H --> K[SQL reconciliation]
    J --> L[Compare KPI evidence]
    K --> L
```

| Thành phần | Công nghệ | Trách nhiệm |
|---|---|---|
| Source | YouTube Data API v3 | Channel, uploads playlist, video statistics |
| Ingestion | Python, requests | Pagination, lọc chương trình, thu thập thống kê |
| Orchestration | GCE, Cron, Bash | Chạy định kỳ, quản lý môi trường và dependencies |
| Storage | JSON, BigQuery | Lưu payload và lịch sử phân tích |
| Transformation | BigQuery SQL | Parse, cast, deduplicate, MERGE |
| Semantic layer | Power BI, DAX | Snapshot measures, growth, ranking |
| Quality assurance | SQL + screenshot evidence | Đối soát KPI và kiểm tra grain |

## 4. Ingestion & ELT lifecycle

1. Nhận `--channel` và `--show`, truy vấn thông tin kênh và uploads playlist ID.
2. Duyệt playlist theo `nextPageToken`, tối đa 50 mục mỗi trang.
3. Lưu JSON và load vào RAW bằng `WRITE_APPEND`; file JSON local được ghi đè ở lần chạy tiếp theo.
4. Bronze bóc tách payload thành cột có kiểu dữ liệu; SQL lọc video theo tên hoặc hashtag, không phân biệt hoa thường.
5. Thu thập thống kê từng video được chọn, load RAW và chuyển đổi Bronze.
6. Staging dùng `ROW_NUMBER()` để chọn bản ghi mới nhất theo grain.
7. Silver dùng `MERGE` để thêm snapshot mới hoặc cập nhật bản ghi cùng khóa khi `collected_at` mới hơn.
8. Power BI đọc Silver, tính KPI và xu hướng theo ngày.

Mỗi lần chạy có `run_id`, timestamp UTC và log thời gian thực thi. `snapshot_date` được quy đổi theo `Asia/Ho_Chi_Minh` trong SQL staging. Dữ liệu RAW trên BigQuery được append, nhưng chưa có cơ chế immutable storage được kiểm chứng.

## 5. Data warehouse & dimensional modeling

| Bảng Silver | Grain / business key | Vai trò |
|---|---|---|
| `dim_channels` | `channel_id` | Metadata kênh hiện tại |
| `dim_videos` | `video_id` | Metadata video hiện tại |
| `fact_channel_stats` | `channel_id, snapshot_date` | Views, subscribers, video count |
| `fact_video_stats` | `video_id, snapshot_date` | Views, likes, comments, favorites |

```mermaid
erDiagram
    DIM_CHANNELS ||--o{ FACT_CHANNEL_STATS : channel_id
    DIM_CHANNELS ||--o{ FACT_VIDEO_STATS : channel_id
    DIM_VIDEOS ||--o{ FACT_VIDEO_STATS : video_id
    CALENDAR ||--o{ FACT_CHANNEL_STATS : snapshot_date
    CALENDAR ||--o{ FACT_VIDEO_STATS : snapshot_date
```

Calendar là bảng thời gian của semantic model. Hai fact được partition theo `snapshot_date` và cluster theo ID tương ứng. Dimension cập nhật metadata mới nhất (Type 1), không lưu toàn bộ lịch sử thay đổi thuộc tính.

### Incremental processing & idempotency

Khóa MERGE của video là `(video_id, snapshot_date)`. Ngày mới INSERT; cùng ngày UPDATE nếu timestamp mới hơn. Thiết kế nhằm tránh nhân đôi snapshot khi chạy lại, với điều kiện staging và target giữ đúng grain. Đây không phải cam kết exactly-once cho toàn bộ pipeline: RAW/Bronze append và các bước SQL chưa được bao trong một transaction xuyên suốt.

## 6. Analytics semantic layer

| Metric | Định nghĩa |
|---|---|
| Snapshot views | Tổng bộ đếm tại một ngày, không cộng qua nhiều ngày |
| Channel 7-day growth | Views tại ngày d trừ views tại d−7 |
| Comparable video growth | Tổng chênh lệch trên các video có giá trị ở cả hai mốc |
| Comparable growth rate | Comparable growth / tổng views baseline cùng cohort |
| Portfolio growth | Tổng views snapshot cuối trừ tổng views snapshot đầu, kể cả thay đổi thành phần |
| 7-day moving average | Trung bình 7 daily growth hợp lệ |
| Growth acceleration | Daily growth hôm nay trừ daily growth hôm qua |
| Engagement rate | (Likes + comments) / views; không phải tỷ lệ người dùng duy nhất |

Baseline thiếu trả BLANK/NULL, không ép thành 0. Tăng trưởng âm được giữ lại. Subscriber count phản ánh độ phân giải công bố của API, không phải số đếm chính xác đến từng người.

## 7. Power BI dashboards & business insights

### 7.1 Executive Overview

![Executive Overview](docs/evidence/executive_overview.webp)

Trong 7 ngày từ 25/11 đến 02/12, toàn kênh tăng ròng **10,227,240** lượt xem, tương đương **0.24444%**. Biểu đồ cho thấy hai đợt giảm mạnh đầu tháng 11; cần kiểm tra lịch sử nguồn trước khi kết luận nguyên nhân. Đường subscriber đi ngang không chứng minh không có subscriber mới do giới hạn độ phân giải API.

### 7.2 Growth Intelligence

![Growth Intelligence](docs/evidence/growth_intelligence.webp)

Dashboard hiển thị comparable growth 7 ngày **3,111,551 (4.68%)** và 30 ngày **7,612,160 (17.26%)**. Hai kết quả này chưa được SQL xác nhận độc lập. Portfolio views tăng từ 66,551,437 lên 72,504,761 trong 7 ngày (**+5,953,324; +8.95%**) đồng thời số video tăng từ 237 lên 265. Vì cohort thay đổi, không dùng portfolio growth thay cho comparable growth.

### 7.3 Content Performance

![Content Performance](docs/evidence/content_performance.webp)

265 video đạt 72,504,761 views và 461,362 likes. Biểu đồ comment growth có các đỉnh gần chu kỳ tuần; có thể dùng lịch phát hành để kiểm tra giả thuyết về ảnh hưởng của lịch nội dung, chưa khẳng định quan hệ nhân quả. Ranking cho phép tìm video tăng trưởng nổi bật; số dòng Top 10 cần kiểm tra đồng hạng và cấu hình visual.

### 7.4 Video Detail

![Video Detail](docs/evidence/video_detail.webp)

Trang chi tiết cung cấp views, likes, comments, engagement và lịch sử tăng trưởng theo video. Ảnh hiện chọn All; chưa chứng minh drill-through đã hoạt động cho một video cụ thể.

## 8. Data quality & reconciliation

Đối chiếu cùng snapshot 02/12/2026 và phạm vi không lọc video. Bằng chứng BigQuery:

![Channel snapshot](docs/evidence/channel_snapshot.webp)
![Video snapshot](docs/evidence/video_snapshot.webp)

| KPI | BigQuery | Power BI | Status |
|---|---:|---:|---|
| Channel views | 4,194,142,877 | 4,194,142,877 | PASS |
| Subscribers | 11,500,000 | 11,500,000 | PASS |
| Channel 7D change | 10,227,240 | 10,227,240 | PASS |
| Tracked videos | 265 | 265 | PASS |
| Tracked views | 72,504,761 | 72,504,761 | PASS |
| Tracked likes | 461,362 | 461,362 | PASS |
| Tracked comments | 45,541 | 45,541 | PASS |
| Engagement rate | 0.69913064% | 0.70% | Display match |
| Channel 7D rate | 0.24444183% | 0.24% | Display match |

**7 KPI số nguyên khớp tuyệt đối qua ảnh; 2 tỷ lệ khớp ở độ chính xác hiển thị.** Không đồng nghĩa toàn bộ pipeline đã vượt qua kiểm thử.

Bộ [SQL validation](docs/sql/validate.sql) gồm Q01–Q10: snapshot KPI, duplicate keys, coverage, null/negative values, dimension integrity, growth, rolling average, ranking, portfolio bridge và negative changes. Các kiểm thử chưa có kết quả thực thi đầy đủ vẫn ở trạng thái Pending. Tiêu chí nghiệm thu: integer delta = 0; tỷ lệ gốc tolerance 1e-9 trên thang 0–1; cùng ngày, grain và filter context.

## 9. Repository structure

```text
StreamPulse/
├── main.py                  # Pipeline entry point
├── run.sh                   # Bash runner
├── requirements.txt
├── elt/                     # API, storage, loader, SQL execution, logging
├── sql/                     # Bronze, Staging, Silver transformations
├── data/raw/                # Local JSON payloads
├── logs/                    # Execution logs
├── docs/
│   ├── evidence/            # BigQuery and Power BI screenshots
│   └── sql/validate.sql     # Reconciliation queries
└── README.md
```

## 10. Setup & execution

Yêu cầu Python 3, YouTube API key, GCP project bật BigQuery API, credentials có quyền đọc/ghi phù hợp và các dataset `raw_youtube`, `bronze_youtube`, `staging_youtube`, `silver_youtube`. Source hiện hard-code project ID; đổi đồng bộ trong Python và SQL nếu triển khai project khác.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
gcloud auth application-default login
```

Tạo `.env` tại root (không commit secrets):

```dotenv
api=YOUR_YOUTUBE_API_KEY
url=https://www.googleapis.com/youtube/v3
```

```bash
python main.py --channel "@VieChannelOfficial" --show "casimatna"
# Hoặc chạy wrapper
bash run.sh
```

Cron trên GCE: cấu hình giờ theo timezone của VM. README gốc mô tả lịch 12:00 UTC+7 (`0 5 * * *` nếu VM dùng UTC), nhưng snapshot ảnh tháng 12 có timestamp khoảng 10:00 UTC; cần kiểm tra crontab thực tế trước khi khẳng định giờ chạy hiện tại.

Power BI Desktop: kết nối Google BigQuery, chọn bốn bảng Silver, Import, tạo Calendar và relationships, áp dụng DAX snapshot/growth. Refresh sau khi pipeline hoàn tất; scheduled refresh trên Power BI Service chưa được xác nhận.

## 11. Engineering decisions & trade-offs

| Quyết định | Lợi ích | Đánh đổi |
|---|---|---|
| ELT trên BigQuery | Tận dụng SQL warehouse, giữ payload | Chi phí scan và bảng trung gian |
| Daily snapshots | Theo dõi lịch sử tăng trưởng | Không tái tạo chính xác ngày bỏ lỡ |
| MERGE + dedup | Giảm trùng khóa fact | Phụ thuộc chất lượng source và grain |
| Partition + cluster | Hỗ trợ truy vấn theo ngày/entity | Lợi ích phụ thuộc workload |
| Cron thay Airflow | Đơn giản cho MVP | Retry, backfill, monitoring hạn chế |
| Comparable cohort | So sánh cùng tập video | Không bao gồm toàn bộ đóng góp video mới |

## 12. Limitations & roadmap

- Hoàn thiện automated data quality gates, retry, alerting và freshness monitoring.
- Tối ưu API quota bằng batching video IDs; hiện source gọi thống kê từng video.
- Xác nhận SQL Q01–Q10 và drill-through, tooltip, ranking trên dữ liệu thật.
- Cải thiện nhận diện chương trình ngoài keyword/hashtag; không mặc định mọi video được chọn thuộc đúng chương trình.
- Quản lý secrets, loại raw dump/log/cache không cần thiết khỏi Git; cấu hình refresh và CI/CD khi phù hợp.

---
**StreamPulse — Turning cumulative YouTube metrics into reproducible growth intelligence.**
