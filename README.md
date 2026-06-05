# Understand Anything LLM

> Giải mã 13 paper nền tảng về LLM bằng tiếng Việt, theo phong cách ELI5 (giải thích như cho trẻ 5 tuổi) — ưu tiên trực giác hơn công thức.

Một trang tài liệu tĩnh kiểu GitBook (SPA), đóng gói trong **một file `index.html` duy nhất**: thuần HTML + CSS + JS, không framework, không bước build. Chỉ cần mở bằng trình duyệt là chạy.

## Bắt đầu nhanh

```bash
# Mở trực tiếp bằng trình duyệt
open index.html            # macOS
xdg-open index.html        # Linux

# Hoặc chạy qua một local server (tuỳ chọn)
python3 -m http.server 8000   # rồi mở http://localhost:8000
```

Không cần cài đặt gì cả — toàn bộ site là một file `file://`.

## Nội dung

Một module nhập môn + 13 paper kinh điển, mỗi paper chia thành nhiều trang nhỏ (tổng quan → giải thích trực giác → kết quả → tóm tắt & thuật ngữ):

| # | Paper | Chủ đề |
|---|---|---|
| 00 | Các khái niệm đầu tiên | AI/ML/DL, token, embedding, huấn luyện, suy luận |
| 01 | Attention Is All You Need | Transformer, self-attention, multi-head |
| 02 | GPT-3 | In-context learning, few-shot, scaling |
| 03 | ResNet | Học phần dư, kết nối tắt |
| 04 | Scaling Laws (Kaplan) | Power law, phân bổ ngân sách compute |
| 05 | Chinchilla | Compute-optimal, cân bằng model & data |
| 06 | FFN as Key-Value Memories | FFN như bộ nhớ key-value |
| 07 | ROME | Định vị & chỉnh sửa kiến thức trong model |
| 08 | Chain-of-Thought | Prompting suy luận từng bước |
| 09 | InstructGPT | RLHF, reward model, PPO |
| 10 | Constitutional AI | RLAIF, alignment không cần nhãn người |
| 11 | LoRA | Fine-tuning hạng thấp |
| 12 | QLoRA | Lượng tử hoá + LoRA |
| 13 | GPTQ | Lượng tử hoá để suy luận trên ít GPU |

## Cấu trúc thư mục

```
index.html        # Toàn bộ site: HTML + CSS + JS + mọi trang nội dung
assets/           # Hình minh hoạ & figure trích từ paper (mỗi paper một prefix)
docs/             # PDF gốc của 13 paper
CLAUDE.md         # Hướng dẫn cho Claude Code khi làm việc với repo
_BUILD_GUIDE.md   # Playbook biên soạn — guide chuẩn để thêm/sửa nội dung paper
LICENSE
```

### Bên trong `index.html`

Một file gồm 4 phần theo thứ tự:
1. `<head>` + toàn bộ CSS (biến màu, layout, dark mode, callout, figure, table, pager).
2. `<body>`: `#sidebar`, topbar mobile, `#content`, `#toc`.
3. `<div id="pages">` — chứa **mọi trang** dưới dạng `<div id="page-XXX">`.
4. `<script>`: mảng `NAV` (cấu trúc sidebar) + `ORDER` (sinh tự động, điều khiển pager prev/next) + logic routing/search/theme/TOC.

Routing dựa trên hash: mỗi link `#XXX` hiện `<div id="page-XXX">` và ẩn các trang còn lại. ID trang theo dạng `p<số>-<slug>` (vd. `p7-overview`).

## Đóng góp & biên soạn

`_BUILD_GUIDE.md` là guide chuẩn cho việc thêm/sửa nội dung paper. Một vài quy ước cốt lõi:

- **Tiếng Việt, giọng ELI5**, ưu tiên trực giác; giữ nguyên thuật ngữ kỹ thuật bằng tiếng Anh.
- Mỗi khái niệm khó → một ví dụ đời thường trong `box analogy`.
- Mỗi paper: trang đầu có TL;DR (`box tip`), trang cuối có bảng thuật ngữ + mục "Đọc gì tiếp theo".
- **Không thêm CSS mới** — tái sử dụng class sẵn có để giữ tính nhất quán và hỗ trợ dark mode.
- Hình ảnh đặt trong `assets/` với prefix riêng theo paper; figure trích từ PDF phải ghi chú "(trích từ paper gốc)".

### Kiểm tra nhanh sau khi sửa

```bash
# div đã cân bằng chưa?
echo "open $(grep -o '<div' index.html | wc -l) / close $(grep -o '</div>' index.html | wc -l)"

# mọi ảnh được tham chiếu có tồn tại không?
for f in $(grep -o 'assets/[a-z0-9_]*\.png' index.html | sort -u); do
  [ -f "$f" ] && echo "OK $f" || echo "MISSING $f"
done
```

## Trạng thái

Hoàn thành cả 13 paper + module nhập môn. ✅

## License

Xem [LICENSE](LICENSE).
