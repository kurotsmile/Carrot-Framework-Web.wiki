Những phương thức tích hợp giao diện để người dùng tương tác

# show_setting
Phương thức hiện hộp thoại tùy chỉnh cài đặt web với trường ngôn ngữ , kiểu dáng nút trở về đầu trang và bạn có thể thêm các trường tùy biến vào tham số **html_extension**

> `cr`.**show_setting**(act_done=null,html_extension='')

- Parameters:
	- `act_done` (function): Phương thức gọi lại khi bấm nút hoàn tất (ok) trong cửa sổ cài đặt 
		- Giá trị trả về (json) : data.lang

	- `html_extension` (string):Các trường html tùy biến thêm vào phần cài đặt

# show_pay
Displays a payment prompt with the specified item name, tip, price, value, and type.

> `cr`.**show_pay**(name_item='Test item', tip='Please start paying to use the corresponding function', price_item='2.00', val='', type='link')

- Parameters:
	- `name_item` (string) : Tên sản phẩm hoặc dịch vụ đơn hàng
	- `tip` (string) : Mô tả ngắn cho đơn hàng
	- `price_item` (float srting) : giá
	- `val` : tham số lưu lại giá trị đơn hàng thường dùng cho cách đơn hàng dịch vụ . Sau khi thanh toán thành công sẽ lưu lại dữ liệu cục bộ là `localStorage`.**setItem**(`type`,`val`)
	- `type` : truyền vào tham số khác với *link* nếu bạn muốn thiết lập đơn hàng cho chức năng tải file

```javascript
	//Buy nomal download link
	var name_file="lovestory.epub";
	cr.show_pay("Buy Book","Pay for download ebook file("+name_file+")","3.00","path/"+name_file);

	//Buy Service
	cr.show_pay("Buy Vip","Unlock func download ebooks file","all_ebook","type_user");
```

# show_youtube

Hiện hộp thoại xem video youtube

> `cr`.**show_youtube**(link_ytb,html_extension="",act_done_show=null)

- tham số 
	- `link_ytb` (url) : url link youtube 
	-  `html_extension` : html chèn mở rộng thêm các tính năng cho hộp thoại
	-  `act_done_show` : phương thức được gọi để xử lý khi hộp thoại được bật

```javascript
	//Basic
	cr.show_youtube("https://youtu.be/lj9lCUGAQBY");

	//full
	var html_btn='<div id="all_btn"></div>';
	cr.show_youtube("https://youtu.be/lj9lCUGAQBY",html_btn,()=>{
		$("#all_btn").append('<button>Info</button>');
	});
```
# getYouTubeVideoId

Phương thức lấy ID của liên kết video youtube

# show_donation

# showSearch

Displays the search bar and returns the search key.

> `cr`.**showSearch*(act_done=null)

- Parameters:
	- `act_done` (function): The callback function when the search is done.
		- giả trị trả về (string) : là key tìm kiếm

```javascript
	cr.showSearch((key)=>{
		alert("Xử lý từ khóa "+key);
	});
```
