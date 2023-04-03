# Các branch chính
 - Master : chứa code stable
 - Release : chứa code release ở version tiếp theo
 - Feature : Chứa code chức năng

## Quy trình merge code
 - Check out từ branch master -> release (vd : releases/release-1.1.0)
 - Check out từb branch release -> branch feature 
 - Khi hoàn thành ở branch feature merge code vào branch releases
 - Khi hoàn release bản mới thì merge code từ branch release -> master 

# Khi nào thì hoàn thành feature
 - Sau khi dev hoàn thành -> QC test done -> PO/PA review done

# Build test
 - Build test trên branch feature

# Build release
 - Sẽ có 1 ngày dể build và release ứng dụng 
 - Trong ngày này thì QC và dev sẽ regression test lại và QC confirm 1 bản stable để lên store
 - Trường hợp feature nào có lỗi k fix kip sẽ bị loại khỏi đợt release hiện tại

# Hot fix
 - PO request 1 bản hot fix sau khi đã release 1 bản chính
 - Hot fix sẽ được tạo từ branch master -> releases/release-1.1.1(thường thì sẽ thêm 1 chấm nhỏ phía sau)
 - Sau khi hot fix xong sẽ thức hiên regression test lại
