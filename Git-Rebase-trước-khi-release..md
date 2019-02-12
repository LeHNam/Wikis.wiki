# Problem

Trong quá trình code 1 feature , Bình thường mình sẽ tách 1 feature branch từ master , và commit lên nó rất nhiều lần trước khi hoàn thiện feature . Càng về lâu dài cây trên git của mình cực kì rối, khó nhìn và đau mắt .

![image](https://user-images.githubusercontent.com/38838516/52627795-c726a600-2ee8-11e9-8220-1aaa28d20a4d.png)

Việc comment trên mỗi commit cũng không hiệu quả , Mình ko thể biết được từng logic đang được thay đổi từ task nào ,  ko thể follow chuẩn xác flow của dự án .

Nên nay mình recommend cách merge nhiều commit thành 1 commit duy nhất trước khi merge vào branch master .