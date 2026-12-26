# Báo cáo

Mở `main.tex` để biên dịch báo cáo. Viết nội dung từng chương trong `chapters/`, đặt ảnh trong `figures/` và lưu tài liệu tham khảo trong `references.bib`. Giữ thiết lập font chữ, khổ giấy và lề trong `preamble.tex` theo mẫu trường.

## Nguồn gốc và giấy phép

Mẫu này được phát triển dựa trên [mẫu báo cáo LaTeX gốc](https://github.com/thuanmazda/hcmut-report-template)
của **Thuan Nguyen Minh** ([@thuanmazda](https://github.com/thuanmazda)). Phiên bản này tổ chức lại cấu trúc tệp, tách phần cấu hình, định dạng và nội dung, đồng thời bổ sung chú thích để dễ sử dụng và bảo trì.

Dự án được phát hành theo [MIT License](LICENSE). Thông báo bản quyền của tác giả gốc và nội dung giấy phép được giữ trong tệp `LICENSE`.

## Chèn đoạn mã


Dùng môi trường `lstlisting`. Mẫu hiện tại có style `mystyle`, đã được đặt làm mặc định. Dùng tùy chọn `language` để tô cú pháp theo ngôn ngữ.

```latex
\begin{lstlisting}[style=mystyle, language=Python, caption={Ví dụ in mã đơn hàng}]
print("ORD-001")
\end{lstlisting}
```

Có thể dùng `language=C`, `language=Python`, `language=Matlab` hoặc `language=Verilog`. Nếu muốn gọi các style có tên `prettyc`, `prettypython`, `prettymatlab` hoặc `prettyverilog`, cần khai báo chúng bằng `\lstdefinestyle` trước khi dùng.

## Bỏ thụt đầu dòng cho một đoạn

Mẫu mặc định thụt đầu dòng `1.25cm`. Khi cần một đoạn bắt đầu sát lề trái của vùng văn bản, ví dụ dòng chú giải trước bảng API, đặt `\noindent` ngay đầu đoạn.

```latex
\noindent Chú giải mã HTTP

Đoạn tiếp theo vẫn thụt đầu dòng theo mẫu.
```

Lệnh chỉ áp dụng cho đoạn đó. Hãy để một dòng trống trước đoạn nếu nó nối tiếp một đoạn khác trong mã nguồn.

## Trích dẫn và tài liệu tham khảo

Thêm mỗi nguồn vào `references.bib` dưới dạng một mục BibLaTeX. Dùng `@online` cho trang web hoặc `@book` cho sách. Mỗi mục cần một khóa riêng để gọi bằng `\cite{khóa}` trong nội dung.

```bibtex
@online{tai-lieu-web,
  author = {{Tên tổ chức}},
  title  = {Tên tài liệu},
  url    = {https://example.com/tai-lieu}
}
```

Ví dụ, dùng `\cite{tai-lieu-web}` ở đoạn văn có sử dụng nguồn này. Trong `main.tex`, `\nocite{*}` đưa toàn bộ nguồn trong `references.bib` vào danh mục, kể cả nguồn chưa được gọi bằng `\cite`. Lệnh `\printbibliography` in danh mục Tài liệu tham khảo.

Mẫu đang dùng **IEEE** qua tùy chọn `style=ieee` của gói `biblatex` trong `preamble.tex`. Nếu khoa yêu cầu **APA**, đổi thành `style=apa` tại dòng nạp gói đó và giữ `backend=biber`. Khi biên dịch cục bộ, chạy pdfLaTeX → Biber → pdfLaTeX hai lần để cập nhật trích dẫn và danh mục.

## Thêm ảnh

Đặt ảnh trong `figures/`. Do `preamble.tex` đã khai báo `\graphicspath{{figures/}}`, có thể gọi trực tiếp tên tệp, chẳng hạn `HCMUT.png` nếu ảnh nằm ngay trong thư mục này. Nếu dùng thư mục con, gọi đường dẫn tương đối từ `figures/`, chẳng hạn `chapter_4/erd.png`.

```latex
\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.8\linewidth]{chapter_4/erd.png}
    \caption{Sơ đồ thực thể liên kết}
    \label{fig:erd}
\end{figure}
```

## Đánh số hình và bảng

Mẫu dùng `\counterwithin{figure}{section}` và `\counterwithin{table}{section}` trong `preamble.tex`. Số có dạng **số chương.số thứ tự trong chương** vì mỗi chương của mẫu được khai báo bằng `\section`.

- **Hình 3.2** là hình thứ hai của chương 3.
- **Bảng 3.2** là bảng thứ hai của chương 3. Hình và bảng có bộ đếm riêng.
- Khi sang chương 4, hình đầu tiên là **Hình 4.1** và bảng đầu tiên là **Bảng 4.1**.

Đặt `\caption{...}` dưới hình và trên nội dung bảng theo cách trình bày của mẫu. Đặt `\label{...}` sau `\caption{...}` rồi gọi `Hình~\ref{fig:erd}` hoặc `Bảng~\ref{tab:ket-qua}` trong phần nội dung để LaTeX tự cập nhật số.

## Viết phụ lục

Phụ lục được tổ chức thủ công trong mẫu. Có thể tùy chỉnh tiêu đề, số lượng và nội dung theo báo cáo. Phụ lục hiện có chứa đặc tả API và mã phản hồi HTTP, với nội dung trong `outro/phu_luc_api.tex`.

Muốn thêm phụ lục, tạo một tệp `.tex` trong `outro/` rồi thêm khối tương ứng trong `main.tex`, sau phần Tài liệu tham khảo và trước `\end{document}`.

```latex
\newpage
\phantomsection
\section*{PHỤ LỤC 2 KỊCH BẢN KIỂM THỬ}
\addcontentsline{toc}{section}{PHỤ LỤC 2 KỊCH BẢN KIỂM THỬ}
\input{outro/phu_luc_kiem_thu}
```

Viết nội dung trong `outro/phu_luc_kiem_thu.tex`. Ghi số phụ lục trực tiếp trong tiêu đề, đồng thời dùng cùng tiêu đề ở `\addcontentsline` để mục lục hiển thị đúng. Vì `\section*` không tăng bộ đếm chương, hình và bảng có chú thích trong phụ lục tiếp tục dùng bộ đếm của chương đánh số gần nhất theo cấu hình hiện tại.
