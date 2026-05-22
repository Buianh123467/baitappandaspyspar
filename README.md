BÁO CÁO BÀI TẬP THỰC HÀNH 

##VIDEO THỰC HÀNH

https://drive.google.com/file/d/1fLNsTssOgaP49ogjsoRS-kIVM5EmuUtA/view?usp=drive_link

Bài thực hành tập trung so sánh hiệu năng và kiến trúc giữa Pandas và PySpark trên dữ liệu NYC Taxi.

BÀI LÀM
Dự án này thực hiện so sánh giữa Pandas và PySpark trong việc xử lý dữ liệu lớn.

Mục tiêu của bài thực hành:
- Tìm hiểu sự khác nhau giữa xử lý dữ liệu trên đơn máy và xử lý dữ liệu phân tán.
- So sánh cơ chế thực thi Eager Execution của Pandas và Lazy Evaluation của PySpark.
- Thực hành xử lý dữ liệu thực tế bằng bộ dữ liệu NYC Taxi.

---

## 2. Công nghệ sử dụng

- Python
- Pandas
- PySpark
- PyArrow
- Apache Spark
## 3. Dataset sử dụng

Dataset được sử dụng là:

NYC TLC Yellow Taxi Trip Records

<img width="1364" height="660" alt="Image" src="https://github.com/user-attachments/assets/165405ec-7469-4c8c-b8fc-95c169bb57de" />


Dữ liệu bao gồm:
- Thời gian đón khách
- Thời gian trả khách
- Doanh thu chuyến đi
- Thông tin hãng taxi
- Khoảng cách chuyến đi

## 4. Chức năng thực hiện

### Với Pandas
- Đọc dữ liệu parquet
- Tính thời gian chuyến đi
- Trích xuất giờ đón khách
- Group dữ liệu theo giờ
- Tính:
  - Doanh thu trung bình
  - Thời gian di chuyển trung bình
  - Tổng số chuyến đi

<img width="1113" height="577" alt="Image" src="https://github.com/user-attachments/assets/72767c89-d69d-46a5-b3c9-fc1e6fb7765b" />

### Với PySpark
- Đọc dữ liệu bằng SparkSession
- Xử lý dữ liệu bằng Spark DataFrame
- Thực hiện transformation và aggregation
- So sánh hiệu năng với Pandas
- 
<img width="1124" height="657" alt="Image" src="https://github.com/user-attachments/assets/22397c48-e956-44ab-b7da-d509fc82b4c9" />

###Kết quả đạt được

Sau khi thực hiện bài thực hành, đã đạt được các kết quả sau:

### Phần Pandas
- Đọc thành công dữ liệu định dạng parquet.
- Xử lý dữ liệu taxi NYC bằng Pandas DataFrame.
- Tính được:
  - thời gian chuyến đi trung bình
  - doanh thu trung bình
  - tổng số chuyến đi theo từng giờ trong ngày.
- Thực hiện thành công các thao tác:
  - đọc dữ liệu
  - xử lý thời gian
  - groupby
  - aggregation.

### Phần PySpark
- Khởi tạo thành công SparkSession.
- Thực hiện xử lý dữ liệu bằng Spark DataFrame.
- Xây dựng pipeline xử lý dữ liệu bằng các transformation và action của PySpark.
- Tìm hiểu cơ chế hoạt động của Spark và mô hình xử lý phân tán.

### Kiến thức và kỹ năng đạt được
- Hiểu được sự khác nhau giữa Pandas và PySpark.
- Hiểu cơ chế:
  - Eager Execution của Pandas
  - Lazy Evaluation của PySpark.
- Biết cách xử lý dữ liệu parquet bằng Python.
- Làm quen với Apache Spark và Big Data.
- Biết cách xây dựng project phân tích dữ liệu bằng Python.

  Kết luận

Qua bài thực hành, có thể rút ra một số kết luận sau:

- Pandas phù hợp với dữ liệu nhỏ và trung bình do tốc độ xử lý nhanh và dễ sử dụng.
- Tuy nhiên Pandas hoạt động chủ yếu trên RAM nên bị hạn chế khi dữ liệu quá lớn.

Trong khi đó:
- PySpark được thiết kế cho xử lý dữ liệu lớn và hệ thống phân tán.
- Spark có thể chia nhỏ dữ liệu thành nhiều phần để xử lý song song trên nhiều máy.
- PySpark sử dụng cơ chế Lazy Evaluation giúp tối ưu kế hoạch thực thi trước khi chạy thực tế.

Ngoài ra:
- Pandas có ưu điểm là đơn giản, dễ cài đặt và phù hợp cho phân tích dữ liệu nhanh.
- PySpark mạnh hơn trong môi trường Big Data nhưng yêu cầu cấu hình phức tạp hơn.

Bài thực hành giúp hiểu rõ:
- sự khác nhau giữa xử lý dữ liệu đơn máy và xử lý phân tán,
- ưu nhược điểm của từng công cụ,
- cũng như ứng dụng thực tế của Pandas và PySpark trong lĩnh vực phân tích dữ liệu và Big Data.
