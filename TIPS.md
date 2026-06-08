# n8n — Sổ tay Tips, Debug & Hands-on Practice

Tài liệu đi kèm 6 workflow trong thư mục này. Mục tiêu: vừa chạy, vừa hiểu, vừa tự mở rộng.

---

## 0. Danh sách workflow (độ khó tăng dần)

| File | API | Trọng tâm học |
|------|-----|---------------|
| `01-weather-basic` | Open-Meteo | Trigger, HTTP GET, Set, expression |
| `02-crypto-tracker` | CoinGecko | Schedule, IF, Switch, branching |
| `03-hackernews-digest` | Hacker News | Webhook, Code, lặp item, Filter, Sort, Respond |
| `04-github-issues-monitor` | GitHub | **Header Auth credential**, custom header, error output, retry, Split Out |
| `05-weather-alert-telegram` | OpenWeather + Telegram | **2 credential**, Query Auth, node tích hợp, notify |
| `06-resilient-pipeline` | httpbin | **Retry, error output, Merge, Error Trigger, timeout** |

Import: **Workflows → ⋯ → Import from File**.

---

## 1. Cài đặt nhanh n8n để thử

```bash
# Cách 1: npx (không cài lâu dài)
npx n8n

# Cách 2: Docker (giữ dữ liệu trong volume)
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```
Mở http://localhost:5678

> Webhook chỉ hoạt động khi n8n truy cập được từ bên ngoài. Khi test local, dùng nút **Test workflow** + URL webhook test mà n8n hiện ra (dạng `/webhook-test/...`). Khi muốn URL thật (`/webhook/...`) phải **Activate** workflow.

---

## 2. Credential — cách tạo cho từng loại

Tạo tại **Credentials → New** (hoặc ngay trong node, mục Authentication).

| Loại credential | Dùng khi | Cấu hình |
|-----------------|----------|----------|
| **Header Auth** | Token đặt ở HTTP header | Name: `Authorization`, Value: `Bearer <token>` |
| **Query Auth** | API key đặt ở query string | Name: `appid`/`api_key`, Value: `<key>` |
| **Basic Auth** | user/pass | username + password |
| **OAuth2** | Google, v.v. | client id/secret + n8n tự lo flow |
| **Telegram API** | node Telegram | bot token từ @BotFather |

**Lấy key miễn phí:**
- GitHub PAT: Settings → Developer settings → Personal access tokens (classic), scope `public_repo`.
- OpenWeather: openweathermap.org → API keys (free tier ~60 req/phút, key cần ~10 phút để kích hoạt).
- Telegram: nhắn @BotFather → `/newbot`. Lấy chat_id qua `https://api.telegram.org/bot<token>/getUpdates`.

> **Mẹo bảo mật:** credential không nằm trong file workflow export → bạn chia sẻ workflow mà không lộ key. Đó là lý do nên dùng credential thay vì hard-code token vào URL.

---

## 3. Expression — cú pháp hay dùng

Bật chế độ expression bằng `=` đầu ô, hoặc `{{ }}` trong text.

```js
{{ $json.field }}                       // field của item hiện tại
{{ $json.a.b.c }}                       // lồng nhau
{{ $json.list[0] }}                     // phần tử mảng
{{ $('Tên Node').item.json.x }}         // dữ liệu từ node khác
{{ $('Tên Node').all() }}               // tất cả item của node khác
{{ $json.gia.toFixed(2) }}             // method JS
{{ $json.name ?? 'mặc định' }}          // giá trị mặc định
{{ $now.toISO() }}                      // thời gian hiện tại (Luxon)
{{ $now.minus({days: 7}).toISODate() }} // 7 ngày trước
{{ $itemIndex }}                        // số thứ tự item
{{ $env.MY_VAR }}                       // biến môi trường
```

Test nhanh expression: gõ trong ô có biểu tượng `fx`, n8n hiện preview kết quả ngay bên dưới.

---

## 4. Debug — quy trình chuẩn

1. **Chạy từng phần**: bấm vào 1 node → **Execute step** để chạy tới node đó, không cần chạy cả workflow.
2. **Xem dữ liệu giữa các node**: panel phải có **Input / Output**, đổi giữa **Table / JSON / Schema**. Schema view giúp biết tên field chính xác để viết expression.
3. **Pin data**: chuột phải node → **Pin** để "đóng băng" output. Lần sau chạy không gọi API thật → debug nhanh, không tốn rate-limit. Nhớ **Unpin** khi xong.
4. **Console trong Code node**: `console.log(...)` → xem ở tab **Logs**/terminal chạy n8n.
5. **Executions list** (menu trái): xem lịch sử chạy, click vào để xem đúng node nào đỏ và message lỗi.
6. **Lỗi expression** thường do sai tên field hoặc field `undefined` → dùng `?.` và `??`.
7. **NDV "Always Output Data"** (Settings của node): cho node luôn ra item (kể cả rỗng) để nhánh sau không bị dừng.

### Bảng lỗi thường gặp
| Triệu chứng | Nguyên nhân & cách sửa |
|-------------|------------------------|
| `Cannot read properties of undefined` | Sai tên field. Mở Schema view kiểm tra. Dùng `$json.a?.b`. |
| HTTP 401/403 | Credential sai/thiếu, token hết hạn. |
| HTTP 403 ở GitHub | Thiếu header `User-Agent`, hoặc hết rate-limit (60 req/h khi chưa auth). |
| HTTP 429 | Quá nhiều request → giảm tần suất, thêm wait/batch. |
| Webhook 404 | Workflow chưa Activate (URL `/webhook/...` chỉ có khi active). |
| Node sau không chạy | Node trước ra 0 item → bật "Always Output Data" hoặc kiểm tra Filter. |

---

## 5. Patterns xử lý lỗi (xem `06`)

- **Retry On Fail**: tự thử lại lỗi tạm thời (mạng, 5xx). Đặt `maxTries`, `waitBetweenTries`.
- **On Error = Continue (using error output)**: node có nhánh đỏ thứ 2 → tách luồng thành công / thất bại.
- **On Error = Continue (regular output)**: bỏ qua lỗi, đi tiếp bằng output thường.
- **Stop And Error node**: chủ động ném lỗi khi gặp điều kiện xấu.
- **Error Trigger + Error Workflow**: 1 workflow chuyên nhận lỗi của các workflow khác (Settings → Error Workflow) → gửi cảnh báo tập trung.
- **Timeout**: trong HTTP options, tránh treo vô hạn.
- **IF kiểm tra status**: sau HTTP, rẽ nhánh theo `statusCode` nếu bật "Full Response".

---

## 6. Khái niệm cốt lõi cần nắm

- **Item**: mọi thứ chạy theo "item" (mỗi item = 1 object JSON). Hầu hết node **tự lặp**: nếu input có 10 item, HTTP Request gọi 10 lần. Đây là điều quan trọng nhất của n8n.
- **`$json` vs `$item`**: `$json` = item hiện tại; tham chiếu node khác qua `$('Node')`.
- **runOnceForAllItems vs runOnceForEachItem** (Code node): xử lý cả lô 1 lần, hay từng item.
- **Branching**: 1 output có thể nối nhiều node (chạy song song). Nhiều output (IF/Switch/error) = rẽ nhánh.
- **Merge**: gộp nhiều nhánh lại (Append / Combine / SQL-like join).

---

## 7. Bài tập mở rộng (hands-on)

### Mức cơ bản (sửa `01`–`03`)
- [ ] `01`: thêm field "cảnh báo mưa" dựa trên `weather_code`.
- [ ] `02`: thêm coin thứ 3 (vd `solana`) và 1 nhánh Switch mới.
- [ ] `03`: đổi Code đầu sang node **Loop Over Items (SplitInBatches)** batchSize=5 để tránh rate-limit; thêm node **Aggregate** thay Code cuối.

### Mức credential & lỗi (sửa `04`–`06`)
- [ ] `04`: thêm **pagination** lấy >100 issue (option Pagination của HTTP Request); lọc issue có label `bug`.
- [ ] `05`: nếu OpenWeather lỗi, gửi Telegram báo "không lấy được thời tiết" (dùng nhánh error).
- [ ] `06`: gắn node Telegram vào nhánh **Error Trigger**; set workflow này làm Error Workflow cho `02`.

### Dự án nhỏ tổng hợp
- [ ] **RSS → Telegram**: node RSS Read → Filter bài mới (so với lần chạy trước, dùng Static Data) → gửi Telegram. Học: dedup, `$getWorkflowStaticData`.
- [ ] **Form → Google Sheets**: Webhook nhận form → validate bằng IF → ghi vào Google Sheets (OAuth2 credential) → Respond. Học: OAuth2, ghi dữ liệu.
- [ ] **Daily digest**: gộp `03` + `04`, chạy 8h sáng (Schedule cron `0 8 * * *`), gửi tổng hợp qua Telegram/email.
- [ ] **Mini AI agent**: Webhook → HTTP gọi 1 LLM API → Respond. Học: gọi API có body JSON + Bearer token.

---

## 8. Tài nguyên

- Docs: https://docs.n8n.io
- Expressions: https://docs.n8n.io/code/expressions/
- Error handling: https://docs.n8n.io/flow-logic/error-handling/
- Workflow templates: https://n8n.io/workflows/
- API miễn phí khác để thử: https://github.com/public-apis/public-apis

---

## 9. API miễn phí KHÔNG cần key (tốt để luyện nhanh)

| API | Endpoint mẫu |
|-----|--------------|
| Open-Meteo (thời tiết) | `https://api.open-meteo.com/v1/forecast?...` |
| CoinGecko (crypto) | `https://api.coingecko.com/api/v3/simple/price?...` |
| Hacker News | `https://hacker-news.firebaseio.com/v0/topstories.json` |
| httpbin (test/lỗi) | `https://httpbin.org/status/500`, `/delay/3`, `/json` |
| REST Countries | `https://restcountries.com/v3.1/name/vietnam` |
| JSONPlaceholder (fake CRUD) | `https://jsonplaceholder.typicode.com/posts` |
| Frankfurter (tỷ giá) | `https://api.frankfurter.app/latest?from=USD&to=VND` |
| Random user | `https://randomuser.me/api/` |
