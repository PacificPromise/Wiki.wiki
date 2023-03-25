# Rest API   Tiêu chuẩn và quy ước (do tao nghĩ ra)

_Hế lô mấy cưng, nếu mấy cưng đọc được những dòng thì cố gắng đọc cho bằng hết nhá. Vì tao đã mất thời gian viết ra nên đứa nào không đọc thì tao xẻo._

Thứ 1: Tao biết là chỉ có người việt nam đọc cái này thôi nên tao viết bằng tiếng việt cho nhanh, và tao cũng ngu tiếng anh nên đừng ai hỏi về vấn đề này nhá... Tao nhục... ô cê :).

Thứ 2: là tao thấy team tao toàn thằng giỏi mà mỗi thằng 1 bộ kiếm pháp, bí kíp khác nhau làm cho cái nồi lẩu API của team nát quá nên tao viết ra cái này để bọn mài follow theo. Đứa nào méo theo thì tao méc boss cuối năm méo tăng lương, méo thưởng cho chết mie chúng mài.

## Vấn đề

_Hiện tại thì để mà nói thì mọi người vẫn viết API như bình thường, vẫn quẩy được, đẹp và ô cê dùng được... Méo sai. Nhưng mà dưới con mắt tràn đầy gỉ mắt của tao thì tao méo thích những cái chỗ sau:_

* POST, GET, PUT, PATCH, DELETE loạn cào cào lên => không theo quy tắc nào cả. Ờ thì ai cũng biết là Post cho insert rồi Put cho update hay Get cho lấy data, nhưng mà tới vừa insert vừa update thì sao, rồi trường hợp xử lý lồng có cả delete dữ liệu kèm cập nhật kèm thêm mới rồi trả về dữ liệu nữa thì sao :v 

* Rồi PUT là update đúng không thế sao endpoint còn kèm thêm từ update vào làm gì kiểu ```PUT-/api/product/update?id=10```. :v nhìn có ngứa mắt không chứ.

* Rồi lại PUT tiếp này nhưng mà body request gửi lên 10 field thì update 10 còn gửi lên 2 thì update 2, mà tao nhớ không nhầm thì cái đó là patch thì tính ra vài anh em chưa phân biệt được put và patch.



