# medical-ai

Thả một phim X-quang ngực, nhận 18 điểm mô hình và bản đồ vùng ảnh hưởng tính ngay trên máy bạn, rồi hỏi chatbot (Mun,
một trợ lý AI) về các dấu hiệu ở phổi và tim. Chatbot trả lời tiếng Việt và ghi nguồn.

Trang cũng mở được phim CT hoặc MRI (thư mục DICOM, ZIP của thư mục đó, hoặc tệp NIfTI) thành ba mặt cắt và một khung 3D,
không diễn giải gì. Trên máy tính, một nút trên CT ngực khoanh năm thuỳ phổi và khí quản bằng mô hình chạy ngay trong
trình duyệt (TotalSegmentator, WebGPU); mô hình có thể sai, nhất là khi phổi có bệnh. Điện thoại chỉ mở được hai CT mẫu.

**Dùng thử: https://medical-ai-web.havv-tools.workers.dev**

**Chỉ dùng cho nghiên cứu và học tập. Không phải thiết bị y tế, không thay thế bác sĩ.** Điểm số không phải xác suất mắc
bệnh, mô hình không nhận biết lao phổi và chưa được chúng tôi đánh giá trên tập kiểm tra bên ngoài.

## Cách hoạt động

- Ảnh được xử lý ngay trong trình duyệt (ONNX Runtime Web và Rust biên dịch sang WebAssembly), không gửi đi đâu.
- Câu hỏi đi qua bốn Cloudflare Worker: tìm trong một kho tài liệu nhỏ (tìm theo vector và từ khoá, rồi xếp hạng lại),
  và một mô hình trên Workers AI viết câu trả lời. Không cần đăng nhập; mỗi địa chỉ có hạn mức theo ngày và tháng.

## Các repo

Repo này chỉ gom ba dự án dưới dạng Git submodule, cùng bố cục với workspace của chủ dự án.

| Đường dẫn | Repo | Nội dung |
|---|---|---|
| `react/apps/medical-ai` | [havv-workspaces/react-medical-ai](https://github.com/havv-workspaces/react-medical-ai) | Trang web và Worker công khai (TypeScript, React) |
| `rust/apps/medical-ai` | [havv-workspaces/rust-medical-ai](https://github.com/havv-workspaces/rust-medical-ai) | Tiền xử lý ảnh (Rust) và các service chatbot (gateway bằng Rust, chat và retrieval bằng TypeScript) |
| `python/apps/medical-ai` | [havv-workspaces/python-medical-ai](https://github.com/havv-workspaces/python-medical-ai) | Xuất model, kho tài liệu chatbot và đánh giá |

Con trỏ submodule được cập nhật bằng tay nên có thể chậm hơn nhánh `dev` của từng repo.

[English](README.md)

## Clone

```sh
git clone --recurse-submodules https://github.com/havv-workspaces/medical-ai.git
# đã clone mà chưa có submodule:
git submodule update --init
```

Bản clone này đọc được toàn bộ mã, nhưng chưa đủ để build trang web: trang dùng một thư viện giao diện chung đang để
riêng tư, và file model chưa có bản phát hành (xuất bằng dự án Python).

## Giấy phép

Mã: MIT. Trọng số model và tài liệu có điều khoản riêng: xem từng repo.
