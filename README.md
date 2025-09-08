
\documentclass[a4paper,12pt]{article}
\usepackage[utf8]{inputenc}
\usepackage[vietnamese]{babel}
\usepackage{hyperref}

\title{Phân tích \& Dự báo Chuỗi Thời gian với SARIMA}
\author{Đoàn Thị Kỳ Duyên và Nhóm 9}
\date{2025}

\begin{document}

\maketitle

\section*{Giới thiệu}
Đây là project được thực hiện trong môn học \textbf{Dự báo} tại Trường Đại học Khoa học Tự nhiên – ĐHQG TP.HCM. 
Mục tiêu chính của project là phân tích và dự báo lượng khách quốc tế đến Úc bằng mô hình \textbf{chuỗi thời gian (SARIMA)}.

\section*{Dữ liệu}
\begin{itemize}
    \item Bộ dữ liệu gồm số lượng khách quốc tế đến Úc theo tháng.
    \item Đặc điểm dữ liệu: có xu hướng (trend) và tính mùa vụ (seasonality).
    \item Các bước tiền xử lý dữ liệu:
    \begin{itemize}
        \item Kiểm tra giá trị khuyết.
        \item Làm sạch và định dạng dữ liệu.
        \item Trực quan hóa xu hướng và mùa vụ.
    \end{itemize}
\end{itemize}

\section*{Phương pháp}
\subsection*{1. Phân tích dữ liệu khám phá (EDA)}
\begin{itemize}
    \item Trực quan hóa chuỗi thời gian để nhận diện xu hướng và mùa vụ.
    \item Kiểm tra dữ liệu khuyết và ngoại lệ.
\end{itemize}

\subsection*{2. Xây dựng mô hình (SARIMA)}
\begin{itemize}
    \item Áp dụng Seasonal ARIMA (SARIMA) để mô hình hóa cả yếu tố ngắn hạn và yếu tố mùa vụ.
    \item Lựa chọn tham số dựa trên biểu đồ ACF, PACF và tiêu chí chẩn đoán mô hình.
\end{itemize}

\subsection*{3. Dự báo \& Khoảng tin cậy}
\begin{itemize}
    \item Dự báo giá trị trong các giai đoạn tiếp theo.
    \item Xây dựng khoảng tin cậy 95\% cho dự báo.
    \item Biểu diễn dự báo cùng dữ liệu lịch sử để so sánh.
\end{itemize}

\section*{Kết quả}
\begin{itemize}
    \item Mô hình SARIMA nắm bắt tốt xu hướng và mùa vụ của dữ liệu.
    \item Biểu đồ dự báo minh họa rõ ràng giá trị dự báo và khoảng tin cậy.
    \item Kết quả cho thấy SARIMA là công cụ hữu ích trong các bài toán dự báo thực tiễn.
\end{itemize}

\section*{Công cụ \& Kỹ năng}
\begin{itemize}
    \item R: \texttt{forecast}, \texttt{TSA}, \texttt{ggplot2}.
    \item Phân tích chuỗi thời gian: kiểm định dừng, nhận diện mùa vụ, tương quan tự động.
    \item Xây dựng mô hình: ARIMA, SARIMA.
    \item Trực quan hóa dữ liệu \& viết báo cáo phân tích.
\end{itemize}

\section*{Cách chạy project}
\begin{enumerate}
    \item Clone repo: \texttt{git clone https://github.com/your-username/forecasting-sarima.git}
    \item Mở file R script (\texttt{practice2.R}) hoặc báo cáo (\texttt{final-project.pdf}).
    \item Cài đặt thư viện trong R: \texttt{install.packages(c("forecast", "TSA", "ggplot2"))}.
    \item Chạy script để tái tạo kết quả phân tích và dự báo.
\end{enumerate}

\section*{Thành viên nhóm}
\begin{itemize}
    \item \textbf{Đoàn Thị Kỳ Duyên} (phụ trách chính Bài thực hành 2)
    \item Võ Thị Hồng Gấm
    \item Đàm Thị Hà
    \item Lê Bá Hải
\end{itemize}

\end{document}
