---
title: "Vì sao rebase và squash trước pull request cần force-push?"
description: "Rebase và squash nhánh tính năng trước khi mở pull request khiến nhánh đã push cần force-push. Tìm hiểu vì sao Git tạo lại commit và cách xử lý xung đột."
permalink: ""
lang: vi
publish: true
updated: 2026-12-29
tags:
  - GenAI
  - Beginner
  - git
  - rebase
  - pull-request
  - workflow
aliases:
cssclasses:
socialDescription: "Vì sao rebase và squash trước pull request cần force-push? Tìm hiểu lý do và cách xử lý xung đột."
socialImage: ""
---

%%wtb-lang%% Ngôn ngữ khác: [[git-rebase-force-push|日本語]]

Rebase rồi squash nhánh tính năng trước khi mở pull request sẽ khiến nhánh đã push cần force-push. Đó là vì rebase không di chuyển commit cũ mà tạo lại commit mới, khiến lịch sử trên remote bị lệch. Force-push là thao tác ghi đè lịch sử, nên cần hiểu rõ mình đang viết lại những gì trước khi dùng.

## Rebase nhánh tính năng trước khi mở pull request

Trước khi bắt đầu review pull request, rebase nhánh tính năng lên trạng thái mới nhất của nhánh gốc giúp lịch sử luôn thẳng hàng và dễ review phần thay đổi. [Tài liệu pull request merges của GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) giải thích rebase and merge đưa từng commit của pull request lên nhánh gốc mà không tạo merge commit. Tùy nhóm, quy trình có thể bắt buộc rebase thay vì merge, và nếu có xung đột thì phải xử lý tại máy rồi push nhánh đã cập nhật.

## Dọn commit bằng squash và amend

Trước khi review, các commit nhỏ trong lúc làm việc thường được gộp thành một đơn vị có ý nghĩa. Theo [giải thích của GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges), squash gộp toàn bộ commit trong pull request thành một commit trên nhánh gốc, giúp lịch sử gọn gàng và dễ đọc lại sau này.

Khi chỉ muốn gộp commit gần nhất, dùng `git commit --amend`. Pro Git cũng nói `git commit --amend` thay commit trước đó bằng commit mới ([Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)). Muốn gộp hoặc đổi thứ tự các commit cũ hơn thì dùng interactive rebase: `git rebase -i HEAD~n` mở danh sách n commit gần nhất để chỉnh sửa ([tài liệu git-rebase](https://git-scm.com/docs/git-rebase)).

## Vì sao sau khi rebase cần force-push

Rebase không di chuyển nguyên commit đến chỗ khác mà bỏ commit cũ và tạo lại commit mới. [Rebasing trong Pro Git](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) cảnh báo rằng rebase bỏ các commit hiện có và tạo các commit mới trông giống nhưng khác bản cũ, nên cần cẩn trọng khi viết lại lịch sử đã công khai.

Vì thế, rebase một nhánh đã push sẽ làm nhánh local và nhánh remote tách nhau. `git push` thông thường từ chối cập nhật không fast-forward, nên như [tài liệu git-push](https://git-scm.com/docs/git-push) nói, muốn thay lịch sử remote bằng lịch sử đã rebase phải vòng qua quy tắc fast-forward. Đó chính là force-push.

> [!tip]
> Trên nhánh dùng chung, `--force-with-lease` an toàn hơn `--force` vì giúp tránh ghi đè mất push của người khác.

## Xử lý xung đột trong lúc rebase

Khi rebase gặp xung đột, Git dừng ở commit gây lỗi và để lại các conflict marker. [Tài liệu git-rebase](https://git-scm.com/docs/git-rebase) mô tả việc xử lý xung đột rồi chạy `git rebase --continue` để tiếp tục quá trình.

Tài liệu GitHub Docs về [xử lý xung đột sau rebase](https://docs.github.com/en/get-started/using-git/resolving-merge-conflicts-after-a-git-rebase) cũng nói cần gọi `git rebase --continue` sau khi sửa xung đột để rebase tiếp tục phần còn lại. Quy trình là sửa tệp, stage bằng `git add`, rồi chạy `git rebase --continue`, lặp lại đến khi rebase kết thúc.

```bash
# sau khi sửa xung đột
git add <file>
git rebase --continue
```
