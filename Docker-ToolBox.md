# Lý do tại sao sử dụng Docker Toolbox ?

Vào 1 ngày đẹp trời , anh Leader nói rằng cty cấp cho mình 1 cái laptop mới , với cấu hình xin hơn cái cũ rất nhiều . Hí hửng xách lap mới về , Nhưng đến lúc setup docker trên windown để bắt đầu làm việc thì hỡi ôi , Docker CE không thể hoạt động trên laptop mới của mình .

Nguyên nhân : 
   Hdh của Laptop cũ là win 10 Pro,
   Hdh của Laptop mới là win 10 Home .
Docker CE (Docker for Windows) chỉ hoạt động trên Windows 10 Pro hoặc Enterprise với công nghệ (Hyper-V) . Các version thấp hơn sẽ ko support .

Sau khi làm đủ trò mà ko dc (Vd : thử nâng cấp win home lên pro). Cùng đường bí lối , cuối cùng mình biết tới Docker Toolbox .

Về khái niệm thì mình thấy docker toolbox ko khác docker ce là mấy :
Cũng setup để sử dụng docker trên môi trường windown . 
Nhưng docker-ce sử dụng Hyper V . Còn docker toolbox sử dụng VirtualBox làm máy ảo .

Cảm nhận cá nhân thì docker-ce thân thiện với người dùng hơn .
Docker toolbox vẫn có 1 số hạn chế nhất định , phải setup lại mới có thể sử dụng dc .(Ex: Share Folder , Localhost ... )

# Cài đặt: 

* Tải và cài đặt phần mềm Docker: https://docs.docker.com/toolbox/toolbox_install_windows/#next-steps
* Sau khi cài đặt Docker xong sẽ hiện ra  2 ứng dụng: Docker Quickstart Terminal (dùng lệnh) và Kitematic(dùng giao diện). Ở phạm vi bài viết này mình dùng Docker Quickstrart Terminal.
* Mở Docker Quickstart Terminal ở lần đầu tiên thì Docker sẽ tạo 1 máy áo ở Virtualbox với tên default (chú ý: đừng xóa nó đi nhé). Đồng thời IP public là 192.168.99.100 (nhớ IP này nhé) nó sẽ thay thế domain : localhost thường dùng . Docker toolbox ko thể sử dụng file host để chỉnh lại domain tới local .

# Share Host: 

Docker Toolbox khi mình cài đặt , mình chỉ có thể sử dụng khi đặt project trong Ổ đĩa cài docker toolbox mà thôi .
Fix như sau :

0. Run Docker Toolbox from shortcut Docker Quickstart Terminal		
1. Shutdown boot2docker docker-machine stop		
2. Open VirtualBox and goto Settings of default machine		
3. At Shared Folders menu, click + icon, Select folder path to drive D: and set folder name is d, checked all options		
4. Create attach-drive-d.sh script to Docker Toolbox folder (C:\Program Files\Docker Toolbox)		
		
```
	#!/bin/bash	
		
	if [ "${VM}" == "default" ]; then	
	  "${DOCKER_MACHINE}" ssh "${VM}" "sudo mkdir -p /d/"	
	  "${DOCKER_MACHINE}" ssh "${VM}" "sudo mount -t vboxsf -o defaults,uid=\$(id -u docker),gid=\$(id -g docker) d /d/"	
	fi	
```	
		
		
5. Edit start.sh add command sh attach-drive-d.sh before finalize step		
6. Run Docker Toolbox from shortcut Docker Quickstart Terminal again		

# DNS
 Hiện nay docker toolbox khi sử dụng sẽ bị lỗi DNS .

# Settup DB or Debug với PHP Storm

![image](https://user-images.githubusercontent.com/38838516/52196828-d5911400-288f-11e9-9dca-b561edca4e83.png)

![image](https://user-images.githubusercontent.com/38838516/52196865-ff4a3b00-288f-11e9-9e56-f6a2a5c4b1e6.png)

