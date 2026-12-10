# Phân tích và thiết kế: chờ giá giảm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `wait_days_v1(prices)` | `prices`: danh sách/list các giá, mỗi phần tử là số (ưu tiên `int`) | Danh sách `n` số: số ngày chờ tới ngày gần nhất sau đó có giá thấp hơn hẳn; không có thì là `0` | Nếu `prices=[]` hoặc `[x]` thì trả về `[]` hoặc `[0]`; không tự kiểm tra `None`/kiểu sai, trường hợp đó có thể phát sinh `TypeError` |
| `wait_days_v2(prices)` | `prices`: danh sách/list các giá, mỗi phần tử là số (ưu tiên `int`) | Cùng kết quả với `wait_days_v1(prices)` | Cùng xử lý giá trị trùng nhau, tăng dần, giảm dần, danh sách rỗng và dữ liệu không hợp lệ với giải pháp 1 |
| `wait_message(prices, day)` | `prices`: danh sách giá; `day`: số nguyên dương, đếm từ `1` | Thông báo giá thấp hơn và ngày tương ứng, hoặc thông báo chưa có ngày nào sau đó rẻ hơn | `day` không phải `int`, là `bool`, nhỏ hơn `1` hoặc lớn hơn `len(prices)` đều trả `"Ngày không hợp lệ."` |

## 2. Giải pháp 1

Ý tưởng:

- Với mỗi vị trí `i`, duyệt tuần tự các phần tử phía sau `j = i + 1, i + 2, ...`.
- Khi gặp `prices[j] < prices[i]`, tính khoảng cách `j - i` và gán kết quả.
- Nếu duyệt hết mà không gặp giá thấp hơn, mặc định kết quả tại `i` vẫn là `0`.
- Phần tử trùng giá không được xem là giá giảm.

Minh họa trên ví dụ ở mục 1:

`[129000, 125000, 135000, 140000, 119000, 119000, 139000, 99000]`

- Ngày 1: duyệt sang ngày 2 thấy `125000 < 129000`, chờ `1` ngày.
- Ngày 2: duyệt ngày 3, 4 rồi gặp `119000` ở ngày 5, chờ `3` ngày.
- Ngày 4: gặp `119000` ở ngày 5 ngay sau đó, chờ `1` ngày.
- Ngày 5: gặp giá bằng `119000` ở ngày 6 nên bỏ qua; gặp `99000` ở ngày 8, chờ `3` ngày.
- Ngày 8: không còn ngày sau, kết quả `0`.

Mã giả:

```text
nhan_result = mang 0 có độ dài n
với i từ 0 đến n - 1:
    với j từ i + 1 đến n - 1:
        nếu prices[j] < prices[i]:
            nhan_result[i] = j - i
            dừng vòng lặp j
trả về nhan_result
```

## 3. Giải pháp 2

Ý tưởng:

- Duyệt các ngày từ trái sang phải và lưu chỉ số các ngày chưa tìm được giá thấp hơn trong ngăn xếp.
- Ngăn xếp chỉ giữ các chỉ số có giá chưa bị một phần tử thấp hơn ở bên phải làm kết quả.
- Khi gặp `prices[i] < prices[j]` với `j` ở đỉnh ngăn xếp, ngày `j` vừa tìm được giá thấp hơn ở ngày `i`; gán `i - j`, rồi lấy `j` ra khỏi ngăn xếp.
- Tiếp tục cho tới khi đỉnh không còn giá cao hơn `prices[i]`; sau đó thêm `i` vào ngăn xếp.
- Giá bằng nhau không làm phần tử cũ bị pop, nên không tính là giá giảm.

Minh họa trên ví dụ ở mục 1:

- Ngày 2 có `125000 < 129000`, lấy ngày 1 ra khỏi ngăn xếp và ghi `1`.
- Ngày 5 có `119000`, lần lượt lấy các ngày 4, 3, 2 ra khỏi ngăn xếp và ghi khoảng cách `1`, `2`, `3`.
- Khi đến ngày 6, giá `119000` bằng giá ngày 5 nên ngày 6 không pop ngày 5.
- Ngày 8 có `99000`, lần lượt lấy ngày 7, 6, 5 ra và ghi `1`, `2`, `3`.

Mã giả:

```text
nhan_result = mang 0 có độ dài n
ngan_xep = mảng rỗng
với i từ 0 đến n - 1:
    trong khi ngan_xep không rỗng
          và prices[i] < prices[ngan_xep.phần_tử_cuối]:
        j = lấy phần tử cuối khỏi ngan_xep
        nhan_result[j] = i - j
    thêm i vào ngan_xep
trả về nhan_result
```

## 4. Đo thời gian và số thao tác

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số thao tác GP1 | Số thao tác GP2 |
|---|---|---|---|---|
| 1.000 | 0.011973 | 0.000110 | ~499.500 phép so sánh trong trường hợp tăng dần | ~999 phép so sánh |
| 5.000 | 0.270669 | 0.000471 | ~12.497.500 phép so sánh trong trường hợp tăng dần | ~4.999 phép so sánh |
| 10.000 | 1.101415 | 0.000703 | ~49.995.000 phép so sánh trong trường hợp tăng dần | ~9.999 phép so sánh |

Phiên bản Python và máy đo:

- Python `3.14.5`
- Windows `11`
- Trường hợp đo là mảng tăng dần `[1, 2, ..., n]`; đây là trường hợp xấu nhất của giải pháp vét cạn.
- Mỗi thời gian là trung bình một lần chạy cho giải pháp 1 và trung bình năm lần chạy cho giải pháp 2.

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | Trường hợp xấu nhất `O(n²)`; trường hợp giảm dần có thể nhanh hơn do tìm thấy phần tử liền sau | `O(n)` với mỗi chỉ số được đẩy vào và lấy ra ngăn xếp tối đa một lần |
| Bộ nhớ phụ (Big-O) | `O(1)` ngoài danh sách kết quả `n` phần tử | `O(n)` cho ngăn xếp ngoài danh sách kết quả |
| Kết quả đo | Tăng mạnh theo kích thước, 10.000 phần tử mất khoảng `1.101415` giây | Gần tuyến tính, 10.000 phần tử mất khoảng `0.000703` giây |
| Dễ đọc, dễ bảo trì | Rất dễ hiểu, code ngắn, phù hợp cho bài mẫu và dữ liệu nhỏ | Cần hiểu ngăn xếp và điều kiện pop, nhưng vẫn ngắn gọn và có pattern rõ ràng |
| Phù hợp với bối cảnh | Chỉ phù hợp với dữ liệu nhỏ hoặc kiểm tra đối chiếu | Phù hợp để xử lý lịch sử nhiều ngày, đặc biệt dữ liệu lớn |

Giải pháp được chọn và lý do:

- Chọn giải pháp 2 (`wait_days_v2`) cho `wait_message`.
- Lý do: ngăn xếp có độ phức tạp tuyến tính `O(n)`, không có khả năng trở thành hai vòng lặp lồng nhau với lịch sử giá lớn.
- Giải pháp 1 vẫn hữu ích làm oracle đơn giản để kiểm tra tính đúng của giải pháp 2 trong test.

## 6. Chạy tay

| Ngày | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| 1 | `125000 < 129000`: chờ 1 ngày | Ngày 2 pop ngày 1: chờ 1 ngày |
| 2 | Duyệt ngày 3, 4, gặp ngày 5: chờ 3 ngày | Ngày 5 pop ngày 2: chờ 3 ngày |
| 3 | Gặp ngày 5: chờ 2 ngày | Ngày 5 pop ngày 3: chờ 2 ngày |
| 4 | Gặp ngày 5: chờ 1 ngày | Ngày 5 pop ngày 4: chờ 1 ngày |
| 5 | Bỏ qua ngày 6 vì bằng nhau, gặp ngày 8: chờ 3 ngày | Ngày 8 pop ngày 5: chờ 3 ngày |
| 6 | Gặp ngày 8: chờ 2 ngày | Ngày 8 pop ngày 6: chờ 2 ngày |
| 7 | Gặp ngày 8: chờ 1 ngày | Ngày 8 pop ngày 7: chờ 1 ngày |
| 8 | Không có ngày sau: `0` | Không pop: `0` |

Kết quả chung:

`[1, 3, 2, 1, 3, 2, 1, 0]`

Số phép so sánh: giải pháp 1 `13`, giải pháp 2 `11` (chỉ tính các phép `price_bên_phải < price_đang_xét`, phép kiểm tra điều kiện trùng giá được tính trong cùng phép so sánh).
