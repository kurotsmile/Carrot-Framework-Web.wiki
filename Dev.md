# loadJs
`cr`.loadJs(path_js, obj_call, func_call = "show")

Dynamically loads a JavaScript file and executes a specified function. Phương thức này giúp thêm các thư viện , class, function javascript khi cần thiết để tránh quá trình tải lâu và dư thừa dữ liệu nạp lúc khởi tạo

- `path_js`: Path to the JavaScript file.
- `obj_call`: Object to call the function on.
- `func_call`: Name of the function to call (default is "show").

```javascript
cr.loadJs('path/to/script.js', window, 'initialize');
```

# add_btn_top
Adds a button at the top of the web app.

```javascript
    cr.add_btn_top();
```

# paste
Pastes the content.

> `cr`.**paset**(emp)

- Parameters
	- `emp` (string): The element from which the content will be paste.

```javascript
    var emp="#input_val";
    cr.paste(emp);
```

# copy

Copies the content.

> `cr`.**copy**(emp)

- Parameters
	- `emp` (string): The element from which the content will be copied.

```javascript
    cr.copy("#input_va");
```

# share

Shares the specified URL with an optional title and tip.

> `cr`.**share**(url='', title='', tip='Get Now')

- Parameters
	- `url` (string): The URL to share.
	- `title` (string): The title of the share content.
	- `tip` (string): The tip for the share action.

```javascript
//Share url current 
cr.share(); 

//Share link customer 
cr.share('http://example.com');

//Share link extended 
cr.share('http://example.com','Web Example','Visit now');

```


# limitItem

Limits the number of items in an array to the specified length.

> `cr`.**limitItem**(array, length)

- Parameters
	- `array` (Array):  The array to limit.
	- `length` (number): The maximum number of items.

```javascript
	var code=["c#","javascript","java","c++","python","c"];
	cr.limitItem(code,2); //return c#,javascript,java
```

# shuffle

Shuffles the items in an array randomly.

> `cr`.**shuffle**(array)

- Parameters
	- `array` (Array):  The array to zhuffles.

# get_random

Returns a random item from the array.

> `cr`.**get_random**(array)

> `cr`.**random**(array)

- Parameters
	- `array` (Array):  The list from which to get a random item.

# sortKeys

> `cr`.**sortKeys**(obj)

- Tham số
	- `obj` (Object) : Đối tượng hoặc một object json

# arg

Returns `false` if the specified URL parameter does not exist.

> `cr`.**arg**(sParam)

- Parameters:
	- `sParam` (string): The URL parameter to check.

# go_to

Navigates to the specified element with optional start and done actions.

> `cr`.**go_to**(emp, act_start=null, act_done=null)

> `cr`.**goto**(emp, act_start=null, act_done=null)

- Parameters:
	- `emp` (string): The element to navigate to.
	- `act_start` (function): The callback function when the action starts.
	- `act_done` (function): The callback function when the action is done.

# top

Similar to `cr.go_to`, but navigates to the top.

> `cr`.**top**(act_start=null, act_done=null)

- Parameters:
	- `act_start` (function): The callback function when the action starts.
	- `act_done` (function): The callback function when the action is done.

```javascript
	//Basic
	cr.top();

	//Full
	cr.top(()=>{
		alert("Action Start");
	},()=>{
		alert("End Scroll Done");
	});
```

# get
Fetches HTML data from the specified URL with optional done and fail actions.

> `cr`.**get**(url, act_done=null, act_fail=null)

- Parameters:
	- `url` (string) : Địa chỉ hoặt đường dẫn tới trang web , tệp html.
	- `act_done` (function): Phương thức được gọi khi thành công và trả về dữ liệu của trang theo địa chỉ url
		- Giá trị trả về (html) : Dữ liệu trả về là dạng string html
	- `act_fail` (function): Phương thức được gọi khi quá trình tải gặp sự cố

```javascript
	cr.get("data/about.html",(data)=>{
		$("#container").html(data);
	},()=>{
		alert("Không thể tải tệp");
	});
```
# set_color_active

Sets the active color.

> `cr`.**set_color_active**(color)

- Parameters:
	- `color` (string) ; Màu sắc cho các mục nỗi bật 

```javascript
	cr.set_color_active("#FFFFFF");
```

# set_color_btn

Sets the button color.

> `cr`.**set_color_btn**(color)

 - Parameters:
	- `color` (string) ; Màu sắc cho các nút và các công cụ điều khiển 

```javascript
	cr.set_color_btn("#00FF00");
```
# setColor
Sets the color.

> `cr`.**setColor**(color)

Phương thức này tương tự `cr`.**set_color_btn**

```javascript
	cr.setColor("#00FFFF");
```

# cr.setSiteName(name)

Sets the site name.

> `cr`.**setSiteName**(name)

- Tham số
	- `name` (string) : Tên của web app, tham số này được áp dụng trong các trang pp và tos

```javascript
	cr.setSiteName("Music Store");
```

# cr.setSiteUrl(url)
Sets the site URL. giá trị này có thể áp dụng trong chức năng show_pp và show_tos

- Tham số
	- `url` (string) : url của website hoặt web app

```javascript
	cr.setSiteUrl("https://example.com");
```
# setVer
Sets the version to avoid cache memory issues.

> `cr`.***setVer***(ver)

- Tham số 
	- `ver` (stirng) : số phiên bản các file để tải lại các file trên trình duyện tránh sự lưu trữ tạm

```javascript
	cr.setVer("0.0.1");
```

# download

> `cr`.***download**(data,file_name,type_file='application/json');

- Tham số
	- `data` (string) : Dữ liệu cho file tải xuống. dữ liệu này sẽ được tự động chuyển đổi định dạng cho phù hợp với tham số `type_file`
	- `file_name` (string) : Tên tệp tải xuống
	- `type_file` (string) : Loại định dạng của file tải xuống
		- Text Media Types:
			- text/plain: Văn bản thuần (plain text)
			- text/html: HTML
			- text/css: CSS
			- text/javascript: JavaScript (có thể dùng application/javascript)
		- Image Media Types:

			- image/jpeg: JPEG hình ảnh
			- image/png: PNG hình ảnh
			- image/gif: GIF hình ảnh
			- image/webp: WebP hình ảnh
			- image/svg+xml: SVG hình ảnh
		- Audio Media Types:
			- audio/mpeg: MP3 âm thanh
			- audio/wav: WAV âm thanh
			- audio/ogg: Ogg âm thanh
			- audio/aac: AAC âm thanh
		- Video Media Types:
			- video/mp4: MP4 video
			- video/webm: WebM video
			- video/ogg: Ogg video
		- Application Media Types:
			- application/json: JSON dữ liệu
			- application/xml: XML dữ liệu
			- application/x-www-form-urlencoded: Dữ liệu biểu mẫu URL-encoded
			- application/octet-stream: Dữ liệu nhị phân
			- application/pdf: PDF tài liệu
			- application/zip: ZIP tập tin
		- Font Media Types:
			- font/woff: Web Open Font Format (WOFF)
			- font/woff2: Web Open Font Format 2 (WOFF2)
			- font/ttf: TrueType Font (TTF)
			- font/otf: OpenType Font (OTF)

# get_json

Phương thức tải dữ liệu json từ một địa chỉ url, nếu tải thành công thì trả về data với kiểu json, nếu không thành công hàm act_fail sẽ được gọi

> `cr`.**get_json**(url, act_done, act_fail = null) 

- Tham số 
  -  `url` (string) : Địa chỉ url dẫn tới dữ liệu json

# containsHTMLTags

Kiểm trang sem chuỗi dữ liệu có phải là định dạng html không

> `cr`.**containsHTMLTags**(str)
- Tham số
  - `str` (string) : Chuỗi ký tự kiểm tra

# msg

> `cr`.**msg**(msg='',title='',icon='')
- Tham số
  - `msg` (string) : Nội dung hộp thoại bao gồm cả định dạng html
  - `title` (string) : Tiêu đề hộp thoại
  - `icon` (string) : Biểu tượng hộp thoại
    - `success` (string) : Dấu tích thành công
    - `error` (string) : Biểu tượng thông báo lỗi
    - `info` (string) : Biểu tượng thông tin

```javascript
 //Basic
 cr.msg("Add object success");

 //Nomal
 cr.msg("Add object success","Add");

 //Full
 cr.msg("Add object success","Add","success");
```

# get_json

> `cr`.**get_json**(url, act_done, act_fail = null)
