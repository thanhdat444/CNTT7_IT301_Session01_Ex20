
Ghi chú khi hoàn thiện: Bài yêu cầu phần phân tích và mã chính ở
mức AI-0. Tài liệu dưới đây là khung tham khảo dựa trên mã nguồn và
yêu cầu đã cung cấp. Hãy tự kiểm tra, diễn đạt lại bằng lời của mình
và tự chạy các lệnh để điền số liệu thực tế. Không được tự điền số đo
hoặc kết quả cProfile khi chưa chạy trên máy.

1. Phân tích Input/Output
1.1. Hàm daily_report(orders) --- bản đang chạy
Input
- orders: danh sách các đơn hàng (list).
- Mỗi đơn là một dict có ba khóa:
  - code: mã đơn hàng.
  - buyer: tên/mã khách hàng.
  - amount: giá trị đơn hàng.
Output

Trả về một dict gồm năm khóa:
  Khóa                                Ý nghĩa
  total                             Tổng tiền của tất cả đơn hàng

  buyers                            Số lượng khách hàng khác nhau

  best_buyer                        Khách có tổng tiền mua cao nhất

  big_orders                        Danh sách mã đơn có giá trị lớn hơn
hai lần trung bình
largest                           Mã đơn có giá trị cao nhất
Các hạn chế của bản đang chạy
- buyer not in buyers phải tìm trong danh sách khách đã thu thập.
- Với từng khách, hàm lại duyệt toàn bộ đơn hàng để tính tiền.
- Trong vòng lặp tìm đơn lớn, sum(...) được tính lại cho từng đơn.
- orders.sort(...) sắp xếp trực tiếp danh sách đầu vào.
- Khi orders rỗng, phép chia cho len(orders) và truy cập
  orders[0] gây lỗi.

1.2. Hàm daily_report_fast(orders) --- bản tối ưu
Input: giống daily_report.

Output: giống năm khóa của daily_report đối với mọi danh sách
không rỗng; riêng danh sách rỗng trả về:
{
    "total": 0,
    "buyers": 0,
    "best_buyer": None,
    "big_orders": [],
    "largest": None
}
Hàm tối ưu không thay đổi orders. Danh sách phụ được tạo để sắp xếp và
gom các đơn theo khách hàng.

1.3. Xử lý các bẫy dữ liệu
  Bẫy                     Điều cần bảo đảm        Cách xử lý trong bản mới
  1. Hai khách có tổng   Chọn khách xuất hiện    Lưu chỉ số xuất hiện đầu
tiền bằng nhau          trước trong orders    tiên (first_index) của
mỗi khách; nếu tổng tiền
bằng nhau, chọn chỉ số nhỏ
hơn

  2. Hai đơn có giá trị  Chọn đơn xuất hiện      Khởi tạo
cao nhất bằng nhau      trước                   largest = orders[0]; chỉ
thay khi gặp amount lớn
hơn bằng toán tử >

  3. Không sửa danh sách Thứ tự orders giữ     Chỉ sắp xếp
đầu vào                 nguyên                  buyers_orders, không gọi
sort trên orders

  4. Danh sách rỗng      Trả về kết quả rỗng     Kiểm tra len(orders) == 0
đúng định dạng          trước khi tính toán
5. 200.000 đơn, 50.000 Không gom khách bằng    Tạo danh sách tuple
khách                   set, dict,          (buyer, amount, index),
collections           sắp xếp theo buyer, rồi
duyệt một lượt để gom nhóm

2. Phân tích độ phức tạp của bản đang chạy
Ký hiệu:
- n: số lượng đơn hàng.
- k: số lượng khách hàng khác nhau, với 1 ≤ k ≤ n nếu danh sách
  không rỗng.

2.1. Chia theo nghiệp vụ
  Nghiệp vụ               Phân tích số bước        Big-O
  Tính tổng tiền          Duyệt n đơn, mỗi đơn   O(n)
cộng một lần             

  Đếm khách khác nhau     Có n lần kiểm tra      O(nk)
buyer not in buyers;
mỗi lần có thể so sánh
tối đa k phần tử       

  Tìm khách chi nhiều     Có k khách; với mỗi    O(nk)
nhất                    khách duyệt lại n đơn
để cộng tiền             

  Tìm đơn lớn             Có n đơn; mỗi vòng lặp O(n²)
tính lại sum trên n
đơn                      
Tìm đơn cao nhất        Sắp xếp n đơn bằng     O(n log n)
sort

Chú ý phần tìm đơn lớn: trong mã gốc, dòng:
average = sum(x["amount"] for x in orders) / len(orders)
nằm bên trong vòng lặp for o in orders. Vì vậy tổng tiền bị tính lại
n lần. Mỗi lần tính tổng duyệt n đơn, tạo ra khoảng n × n = n²
lượt xử lý.

2.2. Tổng độ phức tạp
Cộng các phần:

\(O(n) + O(nk) + O(nk) + O(n\^2) + O(n`\log `{=tex}n)\)

Rút gọn:

\(O(n\^2 + nk + n`\log `{=tex}n)\)

Vì k ≤ n, trong trường hợp xấu nhất:

\(O(n\^2 + n\^2 + n`\log `{=tex}n) = O(n\^2)\)

Do đó, độ phức tạp thời gian tổng thể của bản đang chạy là O(n²).

Những phần gây chậm chính:
1. Tìm đơn lớn: tính lại tổng tiền cho từng đơn, tạo O(n²).
2. Đếm khách và tính tiền từng khách: có thể tạo O(nk), và cũng đạt
   O(n²) khi k gần n.

2.3. Bộ nhớ phụ của bản cũ
- Danh sách buyers lưu tối đa k tên khách: O(k).
- Việc sắp xếp tại chỗ không tạo một danh sách kết quả mới ở cấp mã
  Python, nhưng thuật toán sắp xếp của Python có thể dùng bộ nhớ tạm.
  Vì vậy, nếu tính cả bộ nhớ tạm nội bộ của thao tác sort, cần lưu ý
  có thể phát sinh đến O(n) bộ nhớ phụ.
- Bỏ qua bộ nhớ tạm nội bộ của sort, bộ nhớ phụ rõ ràng do mã tự tạo
  là O(k).

3. Đo hiệu năng bản cũ bằng timeit
3.1. Cách tạo dữ liệu và đo
Có thể dùng đoạn mã sau trong một tệp thử nghiệm riêng. Điều chỉnh tên
hàm tạo dữ liệu nếu dự án đã có hàm tương ứng.
import timeit
from bao_cao_ngay import daily_report


def tao_du_lieu(n):
    orders = []

    for i in range(n):
        orders.append({
            "code": f"DH{i + 1}",
            "buyer": f"khach{i % 100}",
            "amount": (i % 100 + 1) * 10000
        })

    return orders


for n in [1000, 2000, 4000]:
    orders = tao_du_lieu(n)

    elapsed = timeit.timeit(
        lambda: daily_report(orders.copy()),
        number=1
    )

    print(f"n = {n}: {elapsed:.6f} giây")

Dữ liệu được tạo trước khi đo để thời gian tạo dữ liệu không bị tính vào
thời gian chạy hàm. Dùng orders.copy() vì hàm cũ sắp xếp trực tiếp
danh sách truyền vào; mỗi lượt đo cần một danh sách có thứ tự ban đầu.

3.2. Bảng ghi kết quả thực tế
Chạy trên máy của người thực hiện và điền số đo, không dùng số liệu
minh họa thay cho kết quả thật.
Số đơn `n`   Thời gian (giây)

     1.000                ...
     2.000                ...
     4.000                ...

Tính tỉ lệ:
undefined
Bộ nhớ phụ: danh sách buyers_orders chứa n tuple nên cần O(n)
bộ nhớ. Danh sách big_orders có thể chứa tối đa n mã đơn, cũng là
O(n). Bộ nhớ phụ tổng thể của bản mới là O(n) (không tính đầu
vào và các cấu trúc tạm bên trong thao tác sort).

4.6. So sánh trước và sau

  Tiêu chí                               Bản cũ                   Bản mới
  Thời gian tổng thể                    O(n²)              O(n log n)

  Bộ nhớ phụ do mã tự  O(k) (chưa tính bộ nhớ                    O(n)
tạo                             tạm của sort) 

  Sắp xếp                     Sắp xếp trực tiếp     Sắp xếp danh sách phụ
orders 

  Danh sách đầu vào          Bị thay đổi thứ tự           Được giữ nguyên
Danh sách rỗng                  Phát sinh lỗi Trả về dict rỗng theo yêu
cầu

5. Nghiên cứu mở rộng: công cụ cProfile

5.1. cProfile là gì?
cProfile là bộ profiler có sẵn trong Python. Công cụ ghi nhận số lần
gọi hàm và thời gian thực thi, giúp xác định hàm nào tiêu tốn nhiều thời
gian. Có thể chạy một chương trình bằng lệnh:
python -m cProfile -s cumtime nghien_cuu.py
Tùy chọn -s cumtime sắp xếp kết quả theo thời gian tích lũy giảm dần.

5.2. Ý nghĩa các cột

  Cột                                 Ý nghĩa
  ncalls                            Số lần hàm được gọi; có thể hiện
dạng primitive/total nếu có gọi
đệ quy

  tottime                           Tổng thời gian bên trong hàm, không
tính thời gian ở các hàm con

  percall (sau tottime)           tottime chia cho số lần gọi
primitive

  cumtime                           Thời gian tích lũy của hàm, bao gồm
thời gian trong các hàm con

  percall (sau cumtime)           cumtime chia cho tổng số lần gọi
filename:lineno(function)         Tên tệp, số dòng và tên hàm

Cách đọc:
- tottime cao: bản thân phần thân hàm tiêu tốn nhiều thời gian.
- cumtime cao: tổng thời gian của hàm và các hàm được gọi bên trong
  nó cao.
- ncalls lớn: hàm được gọi nhiều lần; cần xem cùng thời gian mỗi lần
  gọi để hiểu mức ảnh hưởng.
- Dòng sum có thể xuất hiện nhiều lần vì chương trình gọi sum bên
  trong vòng lặp. Đây là dấu hiệu đáng chú ý trong hàm cũ.
5.3. Tạo nghien_cuu.py

Tạo dữ liệu 3.000 đơn rồi gọi bản cũ đúng một lần. Đặt phần chạy thử của
bao_cao_ngay.py trong điều kiện if __name__ == "__main__": để khi
import không tự chạy kịch bản mẫu.
from bao_cao_ngay import daily_report


def tao_du_lieu(n):
    orders = []

    for i in range(n):
        orders.append({
            "code": f"DH{i + 1}",
            "buyer": f"khach{i % 100}",
            "amount": (i % 100 + 1) * 10000
        })

    return orders


if __name__ == "__main__":
    orders = tao_du_lieu(3000)
    daily_report(orders)
Chạy:
python -m cProfile -s cumtime nghien_cuu.py

5.4. Bảng kết quả cProfile
Chạy lệnh trên máy, sao chép 5 dòng đầu tiên của bảng thống kê vào
đây (không tính các dòng tiêu đề và dòng tổng kết nếu giảng viên yêu cầu
5 hàm đầu):
DÁN 5 DÒNG KẾT QUẢ cProfile THỰC TẾ VÀO ĐÂY

5.5. Nhận xét kết quả
Đối chiếu các dòng có tottime hoặc cumtime cao với phân tích ở mục
2:
- Nếu phần tính sum lặp lại trong vòng lặp xuất hiện với số lần gọi
  lớn hoặc chiếm nhiều thời gian, điều đó phù hợp với nhận định rằng
  bước tìm đơn lớn đang tính lại tổng tiền nhiều lần.
- Nếu phần kiểm tra thành viên danh sách hoặc vòng lặp tính tiền theo
  từng khách chiếm nhiều thời gian, điều đó phù hợp với phân tích
  O(nk).
- Kết quả profiler là số đo trên một bộ dữ liệu và một máy cụ thể; nó
  giúp xác định điểm nóng thực tế, nhưng không tự chứng minh Big-O.
  Big-O vẫn cần được suy ra từ số bước khi n và k tăng.
Kết luận sau khi chạy: ... (ghi tên hàm/dòng thực tế nổi bật và cho
biết có khớp phân tích ở mục 2 hay không).

5.6. Nguồn tham khảo
1. Python Software Foundation, The Python Profilers --- cProfile:
   https://docs.python.org/3/library/profile.html
2. Python Software Foundation, timeit --- Measure execution time of
   small code snippets: https://docs.python.org/3/library/timeit.html
3. Python Software Foundation, Sorting HOW TO:
   https://docs.python.org/3/howto/sorting.html