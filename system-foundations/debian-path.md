---
title: "Vì sao lệnh đã cài trên Debian vẫn báo không tìm thấy?"
description: "Hiểu vì sao lệnh đã cài trên Debian vẫn báo không tìm thấy: shell chỉ quét PATH, còn Debian giữ các thư mục sbin ngoài PATH người dùng thường."
permalink: ""
lang: vi
publish: true
updated: 2026-12-29
tags:
  - GenAI
  - Beginner
  - linux
  - debian
  - shell
  - path
aliases:
cssclasses:
socialDescription: "Lệnh đã cài trên Debian vẫn báo không tìm thấy? Nguyên nhân nằm ở PATH và các thư mục sbin."
socialImage: ""
---

Một lệnh đã cài trên Debian vẫn có thể báo `command not found` vì shell chỉ tìm lệnh trong các thư mục có trong biến môi trường `PATH`. Trên Debian, `PATH` mặc định của người dùng thường không chứa `/usr/local/sbin` và `/usr/sbin` - nơi các công cụ quản trị hệ thống được cài - nên `which` hay `type` không thấy chúng, trong khi shell đăng nhập của root thì có. Lệnh không hỏng và cũng chưa bị gỡ; nó chỉ nằm ngoài những thư mục mà shell đang quét.

## Shell chỉ tìm lệnh trong PATH

Khi gõ một lệnh không kèm dấu `/`, Bash lần lượt kiểm tra hàm shell, builtin, rồi quét từng phần tử của `PATH` để tìm tệp thực thi trùng tên. Nếu không thư mục nào trong `PATH` chứa lệnh, shell báo lỗi và trả mã thoát 127, kể cả khi tệp vẫn nằm đâu đó trên ổ đĩa. Nguyên tắc này được ghi trong [hướng dẫn Bash: Command Search and Execution](https://www.gnu.org/software/bash/manual/html_node/Command-Search-and-Execution.html). Các công cụ như `which` hay builtin `type` cũng chỉ nhìn những thư mục có trong `PATH`, nên lệnh nằm ngoài `PATH` sẽ vô hình với chúng.

## Vì sao Debian giữ thư mục sbin ngoài PATH người dùng thường

Tệp `/etc/profile` của Debian - được cài từ gói `base-files` (bản 13.8+deb13u8 trong Debian 13 trixie) - đặt `PATH` khác nhau tuỳ theo người đăng nhập. Nếu `id -u` bằng 0 (root), `PATH` gồm `/usr/local/sbin`, `/usr/local/bin`, `/usr/sbin`, `/usr/bin`, `/sbin` và `/bin`; nếu không, `PATH` chỉ còn `/usr/local/bin`, `/usr/bin`, `/bin`, `/usr/local/games` và `/usr/games`. Có thể xem trực tiếp [tệp profile mặc định trong kho mã nguồn base-files](https://salsa.debian.org/api/v4/projects/sanvila%2Fbase-files/repository/files/share%2Fprofile/raw?ref=master).

Vì vậy cùng một lệnh nằm trong `/usr/sbin`, tài khoản thường sẽ nhận thông báo không tìm thấy, còn sau khi chuyển sang shell đăng nhập root (`sudo -i` hoặc `su -`) thì lệnh lại được tìm thấy. Hành vi này phụ thuộc bản phân phối và cấu hình phiên đăng nhập; một số hệ thống khác đưa sẵn các thư mục `sbin` vào `PATH` cho mọi người dùng.

## bin và sbin khác nhau ở đâu

Sự phân chia giữa `bin` và `sbin` nói về người dùng đích và quyền cần có, không phải loại tệp thực thi. Trang [hier(7) của man-pages](https://man7.org/linux/man-pages/man7/hier.7.html) mô tả `/usr/bin` là thư mục chính cho các chương trình thực thi, nơi đặt phần lớn chương trình mà người dùng thường chạy và không cần cho việc khởi động hay sửa chữa hệ thống. Ngược lại, [tài liệu FHS về cây thư mục `/usr`](https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/usr.html) giải thích `/usr/sbin` chứa các chương trình quản trị hệ thống dành cho root, và như `/sbin`, thư mục này không nằm trong `PATH` của người dùng thường. Nói cách khác, công cụ quản trị vẫn là tệp thực thi bình thường, chỉ khác ở chỗ chúng phục vụ việc quản trị hệ thống.

## /usr/local/sbin dành cho công cụ cài thủ công

Khi bạn tự viết hoặc tự cài một chương trình quản trị, chỗ đặt chuẩn là `/usr/local/sbin`. [hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html) ghi rõ đây là nơi chứa "các chương trình cài cục bộ cho quản trị hệ thống". Cũng theo [FHS](https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/usr.html), cây `/usr/local` dành cho quản trị viên khi cài phần mềm cục bộ và cần an toàn, không bị ghi đè mỗi khi phần mềm hệ thống được cập nhật; phần mềm cài cục bộ phải nằm trong `/usr/local` thay vì `/usr`. Vì thế `/usr/local/sbin` tách khỏi phần do trình quản lý gói quản lý, và cũng như `/usr/sbin`, nó có thể vắng mặt trong `PATH` của người dùng thường trên Debian.

## Kiểm tra khi lệnh báo không tìm thấy

Thay vì cài lại, hãy xác định xem lệnh có thực sự nằm ngoài `PATH` không:

```bash
echo "$PATH"                 # shell hiện tại đang tìm ở đâu
type -a <lệnh>               # mọi vị trí khớp trong PATH, kèm alias và hàm
command -v <lệnh>            # dạng POSIX của cùng phép tìm
ls -l /usr/sbin/<lệnh>       # tệp có tồn tại ngoài PATH không?
sudo -i which <lệnh>         # shell đăng nhập root có thấy không?
```

Nếu tệp có đó, hệ thống không hỏng và gói không bị thiếu. Cách gọi đúng là dùng đường dẫn tuyệt đối, thêm thư mục chứa lệnh vào `PATH`, hoặc chạy lệnh qua `sudo`.
