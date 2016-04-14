# The Definitive Guide to Yii: Console ComandYii and Cronjob

# Console Yii
***
Đây là một thành phần ứng dụng trong Yii, chủ yếu thực hiện các thao tác ẩn (ngầm) đằng sau ứng dụng web. Ví dụ: gửi mail, sinh code tự động...

:one:
**Overview**

Yii cung cấp bộ framework để tạo ra trình giao diện console theo hướng đối tượng. Mỗi một thao tác trên console được xem như là 1 lệnh mà lệnh này sẽ được kế thừa từ lớp CColsoleCommand

Khi chúng ta tạo ra Yii framwork, sẽ sinh ra 2 tập tin trong thư mục protected:

* yiic : Đây là mã lệnh thực thi console được sử dụng trên Linux/Unix

* yii.bat : Đây là mã lệnh thực thi console được sử dụng trên Windows

Trong giao diện console window, chúng ta có thể nhập lệnh dưới đây:

``` cd protected
yiic help ```

Khi thực hiện lệnh phía trên sẽ hỗ trợ hiển thị các lệnh command để chúng ta dễ dàng sử dụng hơn.
Nếu muốn biết cách sử dụng một command nào đó, thực hiện lệnh như sau:

```yiic help <command-name> ```

Để thực thi một command, nhập lệnh như sau:
```yiic <command-name> [parameter...]```

:two:
**Tạo command**

Các command được lưu trữ như các các tập tin class đặt trong đường dẫn protected/commands của Yii

Một console command phải được kế thừa từ CConsoleCommand. Tên class phải được đặt theo cú pháp XyzCommand, ví dụ command có tên là Hello phải sử dụng cú pháp như sau: HelloCommand

Thông thường khi tạo mới một command, một là chúng ta sẽ override hàm command run từ lớp CConsoleCommand (CConsoleCommand::run()) hoặc cách thứ hai là tạo ra action command (sẽ được nói ở mục số 3)

Khi thực thi một console command, phương thức CConsoleCommand::run() sẽ được gọi bởi trình giao diên console:

```ruby 
public function run($args) { ... }
```
* $args: tham số truyền vào để thực thi trong nội bộ hàm (nếu có)

---

:three: 
**Console Command Action**

Là phương thức của class command với cú pháp như sau: actionXyz, trong đó Xyz là tên action (ký tự đầu cần phải viết hoa). Ví dụ: phương thức actionIndex có tên action là index

Để thực thi một action nào đó, thực hiện console command như sau:
 ```yiic <command-name> <action-name> --option1=value1 --option2=value2 ...```
 
Lưu ý:
* --option: tên biến
* value: giá trị của biến

Ví dụ: Khai báo một class HelloCommand với nội dung như sau:
```ruby
class HelloCommand extends CConsoleCommand
{
    public function actionIndex( { ... }
    public function actionCount($count = 1) { ... }
}
```

Sau đó, thực hiện lệnh command để gọi actionCount như sau:

```yiic hello count --count=2```

Nếu biến truyền là một mảng array:

```ruby 
public function actionIndex(array $types) { ... } 
```

Lệnh command tương ứng như sau:

```yiic sitemap index --types=News --types=Article```

---

# Cronjob (Schedule Task)
***
Cron job(LINUX) cũng giống như scheduled task trên hệ điều hành Window, nó dùng để thực thi định kì một hành động nào đó của người quản trị hệ thống trong một khoảng thời gian được xác định trước bởi người quản trị hệ thống hoặc website.

:one:
**Sử dụng cron job trên hệ điều hành LINUX**

Trong thư mục /ect chúng ta sẽ dễ dàng tìm thấy các thư mục con chứa các lệnh cron như cron.hourly, cron.daily, cron.weekly và cron.monthly . Nếu bạn đặt script của mình trong chúng, tương ứng chúng sẽ chạy trong các khoảng thời gian được mặc định trước

```ruby
vagrant@vagrant-centos65# cat /etc/crontab
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
HOME=/

# run-parts
* * * * * root /path/to/orange_base_server/html/core/protected/yiic cron
```

:two:
**Một số đối số sử dụng trong Cron thường gặp**

* minute: Thời điểm tính bằng phút cron job sẽ được thực thi. Giá trị đầu vào là dạng số học và có giá trị từ 0-59 (tương ứng với các thời điểm tính bằng phút của 1 giờ)
* hour: Thời điểm thực thi cron job tính bằng giờ có giá trị từ 0-23
* dom: Day of Month - thời điểm thực thi cron job định kì của ngày trong tháng
* month: Tháng bạn sẽ sử dụng cron job, sử dụng khi bạn thấy rằng không nhất thiết phải chạy cron job thường xuyên mà chỉ cần thực thi trong một số tháng nhất định trong năm. Giá trị tương ứng của nó dạng số (0-12).
* dow: Day of Week: thời điểm sẽ chạt cron trong tuần. Chúng ta có 2 cách sử dụng: dạng số (0-7) hoặc dạng tên rút gọn (ví dụ Sun cho ngày chủ nhật)
* user: User có quyền sử dụng cron này
* cmd: đoạn lệnh sẽ thực thi khi cron được sử dụng

Ví dụ:

```ruby
01 * * * * root echo "This command is run at one min past every hour"
17 8 * * * root echo "This command is run daily at 8:17 am"
17 20 * * * root echo "This command is run daily at 8:17 pm"
00 4 * * 0 root echo "This command is run at 4 am every Sunday"
* 4 * * Sun root echo "So is this"
42 4 1 * * root echo "This command is run 4:42 am every 1st of the month"
01 * 19 07 * root echo "This command is run hourly on the 19th of July"
```
# Crontab
***
:one:
**Cron là gì?**

Cron là một tiện ích cho phép thực hiện các tác vụ một cách tự động theo định kỳ, ở chế độ nền của hệ thống.

Crontab (CRON TABle) là một file chứa đựng bảng biểu (schedule) của các entries được chạy. 

:two:
**Cron làm việc thế nào?**

Một cron schedule đơn giản là một tập tin ASCII. Mỗi người dùng có một Cron riêng, thông thường nằm ở /var/spool/cron . Các Cron không cho phép người dùng tạo hoặc chỉnh sửa trực tiếp với bất kỳ trình biên tập tập tin nào, trừ phi họ dùng lệnh crontab. Một số lệnh thường dùng:

* crontab -e: tạo hoặc chỉnh sửa file crontab
* crontab -l: hiển thị file crontab
* crontab -r: xóa file crontab
* service crond start: khởi động chạy cron
* service crond stop: dừng chạy cron
* service cron restart: khởi động chạy lại cron

:three:
**Cấu trúc của crontab**
Một crontab file có 5 trường xác định thời gian, cuối cùng là lệnh sẽ được chạy định kỳ, cấu trúc như sau:

```minute(0-59) hour(0-23) day(1-31) month(1-12) weekday(0-6) command```

Ví dụ:
```ruby
* * * * * /usr/bin/php /var/www/ecorange/html/core/protected/yiic hello
```
Nếu một cột được gán ký tự *, nó có nghĩa là tác vụ sau đó sẽ được chạy ở mọi giá trị cho cột đó.