# Problem

Trong quá trình code 1 feature , Bình thường mình sẽ tách 1 feature branch từ master , và commit lên nó rất nhiều lần trước khi hoàn thiện feature . Càng về lâu dài cây trên git của mình cực kì rối, khó nhìn và đau mắt .

![image](https://user-images.githubusercontent.com/38838516/52627795-c726a600-2ee8-11e9-8220-1aaa28d20a4d.png)

Việc comment trên mỗi commit cũng không hiệu quả , Mình ko thể biết được từng logic đang được thay đổi từ task nào ,  ko thể follow chuẩn xác flow của dự án .

Nên nay mình recommend cách merge nhiều commit thành 1 commit duy nhất trước khi merge vào branch master .

# Solution
1. Before

![image](https://user-images.githubusercontent.com/38838516/52628354-16210b00-2eea-11e9-8329-9deb142f3bda.png)

2. git rebase master

![image](https://user-images.githubusercontent.com/38838516/52628457-49fc3080-2eea-11e9-82a6-00761535dfa6.png)

3. Git reset –soft master (We’re currently in nam_branch)

![image](https://user-images.githubusercontent.com/38838516/52628496-5e402d80-2eea-11e9-8b5f-effd618a6a69.png)

4. Git Status

![image](https://user-images.githubusercontent.com/38838516/52628529-757f1b00-2eea-11e9-8d83-bb60dd2adab6.png)

5. Git commit -m “XXX”

![image](https://user-images.githubusercontent.com/38838516/52628592-934c8000-2eea-11e9-80ee-fd84da0613d3.png)

Ps : Khi merge ngược lại vào master 
git merge -no-ff nam_branch


