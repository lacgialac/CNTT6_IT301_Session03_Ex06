# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

Với list rỗng, `len(transactions) == 1` sai nên hàm không dừng mà chạy tiếp tới `transactions[0]`. List rỗng không có phần tử nào nên báo IndexError.

Cách sửa: thêm một cơ sở cho list rỗng và giữ nguyên cơ sở cho list một phần tử.

```python
if len(transactions) == 0:
    return None
if len(transactions) == 1:
    return transactions[0]
```

List một phần tử vẫn dừng ở cơ sở thứ hai và trả về chính phần tử đó, nên `largest([75000])` vẫn ra 75000. Giữ cơ sở một phần tử cũng giúp bước đệ quy luôn có `transactions[0]` để so sánh.

## 2. Cây lời gọi

Mã hiện tại gọi `largest(transactions[1:])` hai lần: một lần trong câu điều kiện if, một lần ở câu return cuối.

Với [1, 2, 3]:

```
largest([1,2,3])
  largest([2,3])        (lần gọi trong if)
    largest([3])
    largest([3])
  largest([2,3])        (lần gọi ở return)
    largest([3])
    largest([3])
```

Vì 1 không lớn hơn 3 nên phải gọi tiếp lần hai. Tương tự trong largest([2,3]), 2 không lớn hơn 3 nên cũng gọi hai lần largest([3]). Tổng cộng 7 lời gọi.

Với [3, 2, 1]:

```
largest([3,2,1])
  largest([2,1])
    largest([1])
```

Ở largest([3,2,1]), 3 lớn hơn kết quả của largest([2,1]) nên trả về luôn, không gọi lần hai. Ở largest([2,1]) cũng vậy. Tổng cộng 3 lời gọi.

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 7 |
| [3, 2, 1] | 3 |

## 3. Số lời gọi đo được với list tăng dần

Tôi đếm bằng một biến toàn cục tăng thêm 1 ở đầu mỗi lời gọi của mã cũ, chạy trên list [1, 2, ..., n].

| Độ dài | Số lời gọi |
|---|---|
| 10 | 1023 |
| 15 | 32767 |
| 20 | 1048575 |

Các số này đúng bằng 2^n - 1 (2^10 - 1, 2^15 - 1, 2^20 - 1), nên thêm một phần tử thì số lời gọi nhân đôi. Với 30 giao dịch tăng dần là khoảng 2^30, hơn một tỷ lời gọi, nên ứng dụng đứng yên.

Vì sao list giảm dần nhanh: phần tử đầu luôn lớn hơn giá trị lớn nhất của phần còn lại, nên điều kiện if đúng và hàm trả về luôn, lời gọi thứ hai không bao giờ chạy. Mỗi tầng chỉ gọi một lần nên list dài n chỉ cần n lời gọi. List tăng dần thì phần tử đầu luôn nhỏ hơn, điều kiện if sai ở mọi tầng, nên tầng nào cũng gọi hai lần.

## 4. Phần ghép mới; số lời gọi; Big-O

Gọi đệ quy một lần, lưu kết quả vào biến rồi dùng lại:

```python
rest = largest(transactions[1:])
if transactions[0] > rest:
    return transactions[0]
return rest
```

Sau khi sửa, list dài n (n từ 1 trở lên) cần đúng n lời gọi, mỗi tầng một lời gọi, tầng cuối là list một phần tử. List rỗng cần 1 lời gọi. Số lời gọi tăng theo n nên thời gian là O(n) lời gọi (tính cả chi phí cắt list thì xem mục 5). List tăng dần 30 phần tử chỉ còn 30 lời gọi.

## 5. Chi phí sao chép lát cắt

Lời gọi với list dài m tạo lát cắt `transactions[1:]` dài m - 1, và Python sao chép từng phần tử sang list mới. Với list dài n, các lát cắt có độ dài n - 1, n - 2, ..., 1, 0, nên tổng số phần tử được sao chép là n(n - 1) / 2. Vậy tổng chi phí thời gian thực tế là O(n^2), dù số lời gọi chỉ là n.

Khi n chỉ vài trăm thì không đáng kể: n = 300 sao chép khoảng 44.850 phần tử, n = 500 khoảng 124.750 phần tử, vẫn chạy trong một phần nhỏ của giây. Bộ nhớ tại một thời điểm cũng chỉ thêm khoảng n phần tử mỗi lát cắt đang giữ trên ngăn xếp. Nếu n lên tới hàng chục nghìn thì chi phí này mới thành vấn đề, và độ sâu đệ quy cũng vượt giới hạn mặc định của Python (khoảng 1.000) từ trước đó.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | None | None |
| [75000] | 75000 | 75000 |
| [10000, 20000, 30000, 40000, 50000] | 50000 | 50000 |
| [150000, 2500000, 49000, 2500000, 320000] | 2500000 | 2500000 |
