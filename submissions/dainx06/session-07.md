# Session 07 - Practice + AMA (Thực hành Testnet & Tổng kết Phase 1)

* Student: Nguyen Xuan Dai
* GitHub: [@dainx06](https://github.com/dainx06)
* Submitted: 2026-11-30
* Commit: [S07] add devlog - @dainx06

## 1. Summary
* **Thiết lập ví Testnet**: Cài đặt tiện ích ví **Eternl**, cấu hình mạng thử nghiệm **Cardano Pre-Production (Preprod)**, sao lưu Seed Phrase và tạo địa chỉ nhận tài sản (`addr_test1...`).
* **Thực hành Faucet & Gửi Transaction**: Nhận thành công `10,000 tADA` từ vòi thử nghiệm và thực hiện giao dịch chuyển `3.6 tADA` sang địa chỉ ví khác.
* **Kiểm tra Explorer & Phân tích UTXO**: Tra cứu giao dịch trên **Cardanoscan (Preprod)**, quan sát trực tiếp cách mô hình UTXO chia tách 1 Input thành nhiều Output và xác nhận tính hoàn tất (Finality) qua số block xác nhận.
* **Kết nối dApp & Định hướng Phase 2**: Kích hoạt **DApp Connector** trên ví để kết nối với ứng dụng Web3; tổng kết kiến thức Phase 1 và chuẩn bị ý tưởng cho dự án cuối khóa ở Phase 2.

## 2. Topic notes

### 2.1. Tạo ví Testnet & Nhận token từ Faucet
* **Bản chất ví Web3**: Ví như Eternl không trực tiếp lưu giữ coin mà quản lý cặp khóa mật mã (**Private Key** dùng để ký giao dịch và **Public Address** dùng để nhận tài sản).
* **Quy trình thiết lập trên Cardano Preprod**:
  * Cài đặt extension Eternl trên trình duyệt và chuyển môi trường mạng sang **Pre-Production testnet**.
  * Tạo ví mới, thiết lập **Spending Password** (mật khẩu xác nhận giao dịch) và lưu trữ cụm từ khôi phục (**Seed Phrase**).
  * Lấy địa chỉ ví testnet (bắt đầu bằng tiền tố `addr_test1...`) và yêu cầu cấp `10,000 tADA` từ Cardano Testnet Faucet để làm phí giao dịch (gas) thực hành.

---

### 2.2. Gửi Transaction & Quan sát cơ chế UTXO thực tế
* **Thao tác gửi giao dịch (Write)**: Thực hiện gửi `3.6 tADA` sang một địa chỉ ví testnet khác, chịu mức phí mạng là `0.179713 tADA` (tổng trừ `3.779713 tADA`).
* **Cơ chế Đầu vào / Đầu ra (Input / Output)**:
  * **1 Input**: Hệ thống sử dụng toàn bộ UTXO trị giá `10,000 tADA` nhận từ Faucet làm đầu vào.
  * **6 Outputs**: Ngoài `3.6 tADA` chuyển tới ví người nhận, ví Eternl tự động chia phần tiền thừa (`9,996.220287 tADA`) thành 5 UTXO nhỏ hơn trả ngược về ví nguồn. Việc tách nhỏ UTXO giúp ví có sẵn nhiều "tờ tiền lẻ" để thực hiện nhiều giao dịch hoặc tương tác song song với các dApp mà không bị kẹt lệnh.

---

### 2.3. Xem Transaction trên Block Explorer
* Sử dụng **Transaction ID (TxHash)** để tra cứu lịch sử công khai trên **Cardanoscan Preprod**.
* Các thông số cốt lõi cần đối chiếu trên Explorer:
  * **Block Height & Confirmations**: Giao dịch được đóng gói tại block `5462367` và tích lũy dần các block xác nhận phía sau, đảm bảo tính không thể đảo ngược (**Finality**).
  * **Input / Output Addresses**: Hiển thị minh bạch địa chỉ ví gửi, địa chỉ ví nhận và các địa chỉ nhận tiền thừa.
  * **Transaction Fee**: Lượng tADA thực tế trả cho các Stake Pool / Validator để xử lý giao dịch.

---

### 2.4. Connect Wallet vào một dApp đơn giản
* Bật tính năng **DApp Connector** trên thanh công cụ của ví Eternl để cho phép trình duyệt giao tiếp với ví.
* Khi bấm **Connect Wallet** trên giao diện dApp và chọn Eternl:
  * Ví chỉ chia sẻ địa chỉ công khai (`addr_test1...`) và số dư UTXO để Frontend hiển thị dữ liệu (thao tác đọc).
  * Việc kết nối này **không cấp quyền tự động rút tài sản**; mọi giao dịch làm thay đổi số dư đều yêu cầu người dùng kiểm tra chi tiết và nhập Spending Password để ký xác nhận.

---

### 2.5. Recap Phase 1, Q&A & Giới thiệu Phase 2
* **Tổng kết luồng hoạt động End-to-End**: Kết nối toàn bộ kiến thức từ kiến trúc Blockchain, mô hình UTXO/Account-based, cơ chế đồng thuận PoS, phí giao dịch cho đến luồng tương tác 4 lớp của một dApp thực tế.
* **Định hướng Phase 2**: Vận dụng kiến thức đã học để bắt tay vào xây dựng một sản phẩm/ứng dụng nhỏ hoàn chỉnh trên mạng thử nghiệm (như hệ thống điểm danh sự kiện, token điểm thưởng nội bộ hoặc vé NFT cho CLB) và ghi chép lại toàn bộ quá trình phát triển.

## 3. Work completed
* Cài đặt và cấu hình thành công ví **Eternl** trên mạng thử nghiệm **Cardano Pre-Production (Preprod)**.
* Nhận thành công `10,000 tADA` từ Faucet và thực hiện chuyển `3.6 tADA` sang ví khác.
* Tra cứu và phân tích cấu trúc Input/Output của giao dịch trên **Cardanoscan Preprod**.
* Kích hoạt DApp Connector và thực hành kết nối ví với giao diện dApp thử nghiệm.
* Hoàn thành tổng kết Phase 1 và nắm bắt yêu cầu triển khai dự án cho Phase 2.

## 4. Evidence
 Task  Evidence URL  What it proves
## 5. Blockers
* Ban đầu hơi bất ngờ khi gửi đi `3.6 tADA` nhưng chi tiết giao dịch lại hiển thị tới **6 Outputs** trả về ví mình. Sau khi đối chiếu lại kiến thức về mô hình UTXO và cơ chế quản lý tài sản của ví Eternl đã hiểu rõ đây là tính năng tự động chia nhỏ UTXO tiền thừa để tối ưu cho các giao dịch dApp tiếp theo.

## 6. Takeaway
* Thực hành trực tiếp trên Testnet giúp hình dung rõ ràng cách lý thuyết vận hành ngoài thực tế: từ việc mỗi giao dịch UTXO đều tiêu thụ toàn bộ đầu vào và tạo đầu ra mới, cho đến sự tách biệt rõ ràng giữa thao tác **Connect Wallet** (chỉ đọc địa chỉ) và **Sign Transaction** (ký xác nhận chuyển tài sản). Đây là nền tảng quan trọng để bước vào giai đoạn xây dựng sản phẩm ở Phase 2.
