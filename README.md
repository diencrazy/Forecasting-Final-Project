# Phân tích \& Dự báo Chuỗi Thời gian với SARIMA
## Giới thiệu
Đây là project được thực hiện trong môn học *Dự báo* tại Trường Đại học Khoa học Tự nhiên – ĐHQG TP.HCM. 
Mục tiêu chính của project là phân tích và dự báo lượng khách quốc tế đến Úc bằng mô hình \textbf{chuỗi thời gian (SARIMA)}.
* Bộ dữ liệu gồm số lượng khách quốc tế đến Úc theo tháng.
* Đặc điểm dữ liệu: có xu hướng (trend) và tính mùa vụ (seasonality).
* Các bước tiền xử lý dữ liệu:
  * Kiểm tra giá trị khuyết.
  * Làm sạch và định dạng dữ liệu.
  * Trực quan hóa xu hướng và mùa vụ.


### 1. Phân tích dữ liệu khám phá (EDA)
* Trực quan hóa chuỗi thời gian để nhận diện xu hướng và mùa vụ.
* Kiểm tra dữ liệu khuyết và ngoại lệ.

### 2. Xây dựng mô hình (SARIMA)
* Áp dụng Seasonal ARIMA (SARIMA) để mô hình hóa cả yếu tố ngắn hạn và yếu tố mùa vụ.
* Lựa chọn tham số dựa trên biểu đồ ACF, PACF và tiêu chí chẩn đoán mô hình.

### 3. Dự báo \& Khoảng tin cậy
* Dự báo giá trị trong các giai đoạn tiếp theo.
* Xây dựng khoảng tin cậy 95\% cho dự báo.
* Biểu diễn dự báo cùng dữ liệu lịch sử để so sánh.

## Kết quả
* Mô hình SARIMA nắm bắt tốt xu hướng và mùa vụ của dữ liệu.
* Biểu đồ dự báo minh họa rõ ràng giá trị dự báo và khoảng tin cậy.
* Kết quả cho thấy SARIMA là công cụ hữu ích trong các bài toán dự báo thực tiễn.


## Công cụ \& Kỹ năng
* R: \texttt{forecast}, \texttt{TSA}, \texttt{ggplot2}.
* Phân tích chuỗi thời gian: kiểm định dừng, nhận diện mùa vụ, tương quan tự động.
* Xây dựng mô hình: ARIMA, SARIMA.
* Trực quan hóa dữ liệu \& viết báo cáo phân tích.

## Thành viên nhóm
 \textbf{Đoàn Thị Kỳ Duyên} (phụ trách chính Bài thực hành 2)
* Võ Thị Hồng Gấm
* Đàm Thị Hà
* Lê Bá Hải

