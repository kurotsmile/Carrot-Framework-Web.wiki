Những phương thức xử lý và xây Dữ liệu cho web app bạn có thể gọi các phương thức liên quan để việc xử lý,xây dựng các biểu mẫu dữ liệu và hiển thị dữ liệu ở hai biến toàn cục này:

 > `cr_data` or `cr.data`

# icon

Trả về biểu tượng tương ứng liên quan với từ tham số từ khóa

> `cr_data`.**icon**(key);

> `cr_data`.**getIconBykey**(key);

- Tham số 
	- `key` (string) : tên từ khóa hoặc tên trường dữ liệu

```javascript
	var icon_file_mp3=cr_data.icon('mp3');
	$("#title").append(icon_file_mp3+" Love You");
```
# convertISOToLocalDatetime

Dùng để chuyển đổi thời gian ISO thành định dạng thời giang phù hợp với kiểu DateTime javascript

> `cr_data`.**convertISOToLocalDatetime**(isoString)

```javascript
	var date_loca=cr_data.convertISOToLocalDatetime('2022-12-12T13:00:09Z');
	console.loger(date_loca);
	//out: 12/12/2022 00:09PM
```
# convertLocalDatetimeToISO

> `cr_data`.**convertLocalDatetimeToISO**(datetimeLocalString)

Trái ngược với phương thức convertISOToLocalDatetime dùng để chuyển đổi định dạng thời giang dữ liệu cục bộ thành định dạng thời gian theo chứng chỉ ISO quốc tế

```javascript
var date_pub=cr_data.convertLocalDatetimeToISO('12/12/2022 00:09PM');
	console.loger(date_pub);
	//out: 2022-12-12T13:00:09Z
```
# clear_value

Trả về một object mới với các key của object và xóa đi các giá trị

> `cr_data`.**clear_value(obj)**

```javascript
 var obj_car={
   "color":"red",
   "price":"4000dolar"
 };
 cr_data.clear_value(obj_car);
 // out: car{"color":"","price":""}
```
