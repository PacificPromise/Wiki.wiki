# Cấu trúc src(mobile react native)
 - components 
     > Chứa các component chung cho app
 - container  
     >Bao gồm nhiều nhiều component dùng chung cho app
 - screens 
     >các screen chính của app
 - i18n       
   > Đa ngôn ngữ
 - navigation 
   > Cấu trúc dự
 - services   
   > Giao tiếp api, xử lý data
 - store 
   > Redux
 - types 
   > Khai báo các data type
 - constants 
   > chưa các biến tĩnh
 - access 
   > chứa các file vd hình fonts ...

# Quy trinh merge code
- Sau khi check out ra nhanh features và hoàn thành thì cần tạo pull request vào nhánh release, add người review(thường là lead) và người đó sẽ là người merge code

# Một số điểm cần cải thiện
- Hạn chế sử dụng các lib thứ 3, nên tự làm nếu như mình có thể làm được
- Nên có 1 bộ designer systems chung cho toàn app(icon, color, components, card ...)

# Đặt tên 
- Với những biến sử dụng camelCase: chữ thường sau đó chữ hoa (fullName)
- Biến constant: sử dụng UPPERCASE in hoa toàn bộ chữ và _ giữa các từ (vd FULL_NAME)
- Thư mục đặt chữ thường
- Tên file : + UI : đặt Chữ in hoa (vd HomeScreen.ts)
             + File khác : sử dụng camelCase chữ thường sau đó chữ hoa(authService.ts)
 
