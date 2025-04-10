### CHILI主机准备
#### 开机
* 打开计算机，将显示屏换到CHILI显示屏上，按下图中1按钮即可。

* 打开终端，输入`owl &`，会弹出一个主窗口和一个log窗口。


#### 设置控制器（controller）
* 点击setup按钮，打开设置窗口

* 勾选`Reset Controller`和`TIM Download`两个复选框，点击左上角`APPLY`按钮，这样就加载了tim*.lod文件（如图4中红圈）

* 勾掉`Reset Controller`和`TIM Download`两个复选框，勾选`Power On`和`Image Size`两个复选框，点击左上角`APPLY`按钮，注意要手动输入image size的行列数（如果A和B通道都打开，cols填4200，rows填2100，否则两个空都填2100，参照图4）。这时controller就设置好了。看controller的灯亮的情况，确认它在正常工作（如图5）


#### CCD温度控制

* 点击“奔跑的小人”图标，会弹出温度控制窗口如下，记录CCD的温度




### 对目标源曝光
  ```diff
  - 曝光前需确定真空度规已关闭！
  ```
* test 



