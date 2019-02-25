# Cấu trúc folder Asto Framework

## Giới thiệu

Asto Framework là 1 Framework do công ty tự build . Áp dụng MVC, PDO và smarty . 

## Folder Gốc 
![image](https://user-images.githubusercontent.com/38838516/53332732-67dc8300-3937-11e9-9d23-9f87d5542419.png)

### Folder htdocs 

Thư mục htdocs chứa file index.php, đó là điểm mấu chốt cho tất cả các request vào ứng dụng . Ngoài ra nó còn chứa một số tài nguyên như ảnh, JavaScript, và CSS.


### Folder Config

Thư mục config, đúng như cái tên của nó, chứa tất cả những file cấu hình cho project .

- File Env chứa config connection DB . (chỉ Hoạt động trên local , nếu muốn setup cho stagin hoặc production phải setup trong config/reconfig/Env_{server_name}

- DbConfig.Php : Chứa các config khác của db . Trong đó có 2 field quan trọng . (Research MSql Relication trước khi xem phần này )

![image](https://user-images.githubusercontent.com/38838516/53333540-80e63380-3939-11e9-8346-37c0cfdb8366.png)

Database của NECPC đang được thực hiện theo cơ chế slave-master . 

DbConfig::$MEDIA_MASTERS cho biết những table nào sẽ được nằm trên server slave .

DbConfig::$DB_MASTERS cho biết những table nào sẽ luôn select trên master . Nếu ko define ở đây , thông thường sẽ Select trên slave và Write trên master .

- config/mackerel-config : Chứa các file setup của Mackerel ( Research Mackerel )

- config/media/media_action_config.xml : Factory của logic LoadRecommend . Dựa vào mediaToken để biết sử dụng Action nào

### Folder modules

![image](https://user-images.githubusercontent.com/38838516/53338960-52238980-3948-11e9-88e6-e3a9a9e3e0b3.png)

 - Folder action : controller , xử lý logic ở đây, khi load 1 page nó sẽ vào file trong folder này . 
 - Folder batch : controller nhưng dành cho các job backround
 - Folder common : Các function until sử dụng chung cho Project
 - Folder models : Folder làm việc với DB , Tên file ({table_name}Table , vd : MediaTable ) . Có thể có 1 số function validate cho những field liên quan tới table đó .
 - Folder service : Chứa những logic dùng chung .
 - ConstantsModel : Chứa các constants dc define trong project

### Folder test 

Là nơi viết Php Unit Test

### Folder view
- Tầng view , chủ yếu là html và smarty . Cấu trúc folder này có thể tương ứng với module/action. 

### Folder Khác 

- Các Folder khác chủ yếu là source của hệ thống , ko sửa nhiều nên có thể đề cập sau .





