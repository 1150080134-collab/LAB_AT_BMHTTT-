BÁO CÁO LAB 2
Cấu hình mạng ảo và truyền tệp qua SSH/SCP
Sinh viên: Nguyễn Minh Hoàng
Lớp: 11_ĐH_THMT
MSSV: 1150080134
Video tham khảo: https://youtu.be/j6MSfGkwkOE
1. Mục tiêu thực hành
- Thiết lập mạng ảo NAT trên VMware để các máy ảo liên lạc trong cùng
  mạng.
- Kiểm tra kết nối giữa Windows 11 Client-B và Ubuntu 64-bit.
- Cài đặt, khởi động và kiểm tra dịch vụ OpenSSH Server trên Ubuntu.
- Dùng SCP từ Windows 11 để sao chép tệp từ Ubuntu về Windows và kiểm
  tra nội dung.
2. Mô hình và thông số mạng
Thông số được tổng hợp từ ảnh chụp và các lệnh đã thực hiện trong buổi
lab.

  Thành phần            Thông tin                   Vai trò
  VMware VMnet8         NAT -- 192.168.250.0/24   Mạng ảo dùng chung cho VM
Ubuntu 64-bit         192.168.250.129           SSH server; user minhhoang
Windows 11 Client-B   192.168.250.130           Máy khách ping/SSH/SCP
Default gateway       192.168.250.2             Gateway NAT VMware
3. Quy trình thực hiện
3.1. Cấu hình mạng ảo VMware
Trong Virtual Network Editor, chọn VMnet8 và đặt chế độ NAT. Mạng con là
192.168.250.0, subnet mask 255.255.255.0. DHCP của VMware được bật.

Hình 2. VMware Virtual Network Editor: VMnet8 ở chế độ NAT, mạng
192.168.250.0/24.
3.2. Kết nối Windows 11 Client-B vào VMnet8
Trong Virtual Machine Settings của Windows 11 Client-B, chọn Network
Adapter → Custom: Specific virtual network → VMnet8 (NAT). Bật
Connected và Connect at power on.

Hình 3. Network Adapter của Windows 11 Client-B được kết nối vào VMnet8
(NAT).
3.3. Kết nối Ubuntu-64bit Client-B vào VMnet8
Kết nối card mạng của máy ảo Ubuntu 64-bit vào VMnet8 (NAT) trong phần
Virtual Machine Settings.
3.4. Kiểm tra địa chỉ IP và kết nối
Trên Windows 11, lệnh ipconfig cho kết quả:
- IPv4 Address: 192.168.250.130
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.250.2
Lệnh ping 192.168.250.129 nhận được phản hồi. Trên Ubuntu, interface
ens33 có địa chỉ 192.168.250.129/24.
3.5. Cài đặt và kiểm tra SSH Server trên Ubuntu
Thực hiện các lệnh sau trên Ubuntu:
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
sudo ss -tlnp | grep ':22'
Kết quả đã ghi nhận: ssh.service ở trạng thái active (running), được
enable khi khởi động; sshd lắng nghe trên cổng TCP 22.
3.6. Tạo tệp và truyền bằng SCP
Trên Ubuntu, tạo tệp testssh.txt với nội dung
Lab 2 - SSH Transfer Test và kiểm tra bằng cat:
echo "Lab 2 - SSH Transfer Test" > testssh.txt
cat testssh.txt
Trên Windows 11 Command Prompt, chạy lệnh dưới đây. Dấu chấm cuối lệnh
yêu cầu lưu tệp vào thư mục hiện hành (ví dụ C:\Users\nguye):
scp minhhoang@192.168.250.129:/home/minhhoang/testssh.txt .
Nhập mật khẩu Ubuntu. Khi SCP hiển thị 100%, dùng các lệnh sau để xác
nhận tệp đã tải về và kiểm tra nội dung:
dir testssh.txt
type testssh.txt
Hình 1. Windows 11 Client-B tải testssh.txt từ Ubuntu bằng SCP thành
công (100%); lệnh dir xác nhận tệp tồn tại và type hiển thị nội dung
"Lab 2 - SSH Transfer Test".
4. Kết quả đạt được
- Windows 11 Client-B và Ubuntu 64-bit kết nối trong mạng VMware
  VMnet8 NAT, cùng lớp 192.168.250.0/24.
- Windows 11 ping được Ubuntu tại 192.168.250.129.
- Dịch vụ OpenSSH trên Ubuntu hoạt động và lắng nghe cổng 22.
- Tệp testssh.txt được truyền từ Ubuntu về Windows 11 bằng SCP; nội
  dung nhận được đúng là Lab 2 - SSH Transfer Test.
6. Kết luận
Máy Windows 11 Client-B đã kết nối được với Ubuntu 64-bit trong mạng ảo
VMware VMnet8 NAT. Dịch vụ SSH trên Ubuntu hoạt động bình thường và việc
truyền tệp testssh.txt từ Ubuntu về Windows 11 bằng SCP đã hoàn tất.

Cần bổ sung ảnh cấu hình mạng Windows Server 2022 cùng các ảnh minh
chứng ở mục 5 nếu đề bài yêu cầu ghi lại toàn bộ quy trình.
Phụ lục -- Các lệnh kiểm tra và ảnh cần chèn
Các lệnh dưới đây dùng để chụp bổ sung bằng chứng trực tiếp. Chỉ ghi kết
quả Đạt khi đã chạy lệnh và có ảnh chụp màn hình thực tế.
A. Ubuntu -- kiểm tra địa chỉ IP
ip -4 addr show ens33
B. Ubuntu -- kiểm tra dịch vụ SSH
sudo systemctl status ssh
C. Ubuntu -- kiểm tra cổng TCP 22
sudo ss -tlnp | grep ':22'
D. Windows 11 Client-B -- kiểm tra IP và ping
ipconfig
ping 192.168.250.129
E. Windows 11 Client-B -- kiểm tra đăng nhập SSH
ssh minhhoang@192.168.250.129
Ghi chú: Nội dung Markdown được chuyển từ tài liệu Lab1.2.docx
người dùng cung cấp. Các ảnh minh chứng trong DOCX được mô tả bằng chú
thích; ảnh không được nhúng vào tệp Markdown này.
