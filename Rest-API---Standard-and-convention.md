# Rest API   Tiêu chuẩn và quy ước (do tao nghĩ ra)

***

_Hế lô mấy cưng, nếu mấy cưng đọc được những dòng thì cố gắng đọc cho bằng hết nhá. Vì tao đã mất thời gian viết ra nên đứa nào không đọc thì tao xẻo._

Thứ 1: Tao biết là chỉ có người việt nam đọc cái này thôi nên tao viết bằng tiếng việt cho nhanh, và tao cũng ngu tiếng anh nên đừng ai hỏi về vấn đề này nhá... Tao nhục... ô cê :).

Thứ 2: là tao thấy team tao toàn thằng giỏi mà mỗi thằng 1 bộ kiếm pháp, bí kíp khác nhau làm cho cái nồi lẩu API của team nát quá nên tao viết ra cái này để bọn mài follow theo. Đứa nào méo theo thì tao méc boss cuối năm méo tăng lương, méo thưởng cho chết mie chúng mài.

# Vấn đề

_Hiện tại thì để mà nói thì mọi người vẫn viết API như bình thường, vẫn quẩy được, đẹp và ô cê dùng được... Méo sai. Nhưng mà dưới con mắt tràn đầy gỉ mắt của tao thì tao méo thích những cái chỗ sau:_

* POST, GET, PUT, PATCH, DELETE loạn cào cào lên => không theo quy tắc nào cả. Ờ thì ai cũng biết là Post cho insert rồi Put cho update hay Get cho lấy data, nhưng mà tới vừa insert vừa update thì sao, rồi trường hợp xử lý lồng có cả delete dữ liệu kèm cập nhật kèm thêm mới rồi trả về dữ liệu nữa thì sao :v 

* Rồi PUT là update đúng không thế sao endpoint còn kèm thêm từ update vào làm gì kiểu ```PUT-api/product/update?id=10```. :v nhìn có ngứa mắt không chứ.

* Rồi lại PUT tiếp này nhưng mà body request gửi lên 10 field thì update 10 còn gửi lên 2 thì update 2, mà tao nhớ không nhầm thì cái đó là patch thì tính ra vài anh em chưa phân biệt được put và patch.

* Rồi GET thì lại chèn thêm list, hoặc get trong url kiểu ```GET - api/product/list``` hoặc ```GET - api/product/getPagingProduct``` đấy nhìn có tức mắt không.

# Quy ước

_Phần này sẽ nói chung chung về các quy ước khi làm để mọi người cùng theo. Ờ thì mục đích là thế. Nếu có sai thì report cho tao sửa lại. Tài liệu nào chả cần update dăm ba lần mới hoàn thiện, sách giáo khoa thì cũng tái bản cả chục lần cơ mà._

### Các kiểu truyền params và cách dùng.

### I. Field, parameter, url, uri:

* Các field và params:
  * Nếu là danh từ thì luôn luôn ở dạng số ít (không cần phải thêm s hay es gì cả).
  * Nếu là động từ thì luôn luôn để ở hiện tại (không có quá khứ hay tương lai, phân từ 2 hay gì hết).
  * Nếu là boolean thì luôn luôn có 'is' ở đầu (Ex: is_delete, is_update)
  * Nếu là field boolean có liên quan tới quyền được thao tác thì thêm permission (ex: is_delete_permision, is_update_permision)

* Url luôn ở dạng hyphencase (ex: /api/merchant/car-favorites)
  * không đặt Url dạng camelcase, snakecase, pascalcase 

### I. App endpoint:

> Đại khái là mỗi app có một Endpoint riêng chia ra để không chung đụng với nhau. Kể cả các API dùng chung, có chung chức năng giữa các app nhưng vẫn nên tách endpoint ra khác nhau.

* Mỗi App sẽ luôn luôn có 1 API riêng nên sẽ luôn luôn có 1 đầu riêng biệt để app dễ config 
  * /api/customer => dành cho app customer.
  * /api/merchant => dành cho app merchant.

* Các app có các API với function giống nhau vẫn phải tách ra các endpoint khác nhau, không để chung vào 1 endpoint. 
  * Cùng là login thì để riêng /api/customer/login, /api/merchant/login
  * Cùng là 1 vài ham common nào đó mà app nào cũng giống nhau thì để thành 2 cái /api/customer/common, /api/merchant/common
  * etc...
  
_Nói chung mục tiêu hướng tới là mỗi app 1 bộ API riêng. Không chung đụng. Còn mục tiêu sâu xa hơn thì đi uống beer nói phét sau._

### II. Các cách truyền params từ client tới sever: 

1. Url params.

> Url params là dạng params ngay trên url, là 1 phần của url đó luôn. Thường sẽ để gắn id và id đó cũng là id của 1 table trong db.

* Param phải luôn luôn là id.

* Tốt nhất là nên chỉ có 1 param trên url param (trong các trường hợp nhất định cần thiết thì có thể thêm param nếu cần).

* Url dài hay ngắn mặc kệ. Chả sao cả, nhưng teammate đọc mà khó hiểu thì ăn chửi. Thế thôi.

2. Query params (Query string).

> Query param là cái loại mà để sau dấu ? của url ý. Cái loại này có dạng `?id=123&name=abc`

* Nếu param là array thì sẽ cách nhau bằng dấu phẩy
* Nếu param là string và trong string có dấu phẩy thì bổ sung thêm dấu nháy đơn bao ngoài param.

3. Body (request/response)

> Là cái mớ được gửi trong body mà thường là dạng JSON. Và cũng chỉ nói về dạng JSON thôi, các dạng khác thì sẽ là trường hợp đặc biệt gắn với các API đó nên không nhắc tới ở đây.

* Dữ liệu gửi lên luôn luôn ở dạng JSON
* Số điện thoại luôn luôn là dạng String.
* Date time luôn luôn là String ISO => (sẽ có trường hợp đặc biệt nhưng chủ yếu là ISO).
* Dữ liệu trong body càng ngắn càng tốt. dưới 4 kilobytes là pơ phẹt (khoảng 4800~5000 kí tự).
* Dữ liệu trong trường data luôn luôn là object => không phải là array.
* Nếu cần trả array thì bọc lại trong field data (tức là bọc thêm data 1 lần nữa) => truyền thêm các field limit, take, page, total, etc... nếu cần. (các field này sẽ lấy theo chuẩn của [datatable severside](https://datatables.net/manual/server-side), nhưng sửa lại từ camelcase -> snakecase)

```json 
{
  "draw": 1,
  "records_total": 57,
  "records_filtered": 57,
  "data": [
      [
          "Angelica",
          "Ramos",
          "System Architect",
          "London",
          "9th Oct 09",
          "$2,875"
      ],
      [
          "Ashton",
          "Cox",
          "Technical Author",
          "San Francisco",
          "12th Jan 09",
          "$4,800"
      ],
      ...
  ]
}
```


### III Các Method và ý nghĩa của nó.

1. GET: Được dùng để lấy dữ liệu.

2. POST: Được sử dụng khi insert dữ liệu.

3. PUT: Được sử dụng để update toàn bộ record (thiếu field nào thì field đó sẽ có giá trị null/undefined).

4. PATCH: Được sử dụng để update 1 vài field nhất định mà client gửi lên (field nào không gửi thì field đó không thay đổi).

5. DELETE: Được dùng để xoá dữ liệu (hoặc với ý nghĩa xoá dữ liệu như update isDelete = true cũng sử dụng DELETE).

> Nếu trong 1 API có sử dụng chung nhau, vừa update vừa insert vừa xoá thì sử dụng METHOD có mức độ lớn hơn để áp vào.
>
> EX: 
> * Vừa insert vừa update thì dùng PUT.
> * Vừa update vừa xoá thì là DELETE.
> * Vừa insert, update, xoá thì DELETE

# Tổng kết

> Trên đây là các rule cơ bản, có tham khảo từ các rule khác trên mạng, mỗi nơi cóp nhặt một tí, kèm thêm tự chế thêm vài cái để phù hợp. Nên có thể sẽ giống và khác so với các chuẩn mà mọi người từng làm. nhưng cơ bản là vẫn trên tinh thần dễ hiểu và có 1 rule chung để dễ làm viêc.

Cảm ơn vì đã dành thời gian đọc hết cái mớ này. 