### CHILI主机准备
#### 开机
* 打开计算机，将显示屏换到CHILI显示屏上，按下图中1按钮即可。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture11.png">
        </div>
* 打开终端，输入`owl &`，会弹出一个主窗口和一个log窗口。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture12.png">
        </div>

#### 设置控制器（controller）
* 点击setup按钮，打开设置窗口
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture13.png">
        </div>
* 勾选`Reset Controller`和`TIM Download`两个复选框，点击左上角`APPLY`按钮，这样就加载了tim*.lod文件
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture14.png">
        </div>
* 勾掉`Reset Controller`和`TIM Download`两个复选框，勾选`Power On`和`Image Size`两个复选框，点击左上角`APPLY`按钮，注意要手动输入image size的行列数（如果A和B通道都打开，cols填4200，rows填2100）。这时controller就设置好了。看controller的灯亮的情况，确认它在正常工作。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture14b.png">
        </div>

#### CCD温度控制

* 点击“奔跑的小人”图标，会弹出温度控制窗口如下，记录CCD的温度
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture15.png">
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture16.png">
        </div>

#### CCD读出设置

* 点击`Options` > `Debug`(虫虫图标)，如图9；打开`Debug`窗口，如下图。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture17.png">
        </div>

* 点`Debug`窗口里面的`CMD`标签，然后**拉大**Debug窗口，以便于键入参数。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture18.png">
        </div>

* 在`Command`下面输入`SOS`，在`arg#0`下面输入：`414c4c` （A和B通道都打开）
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture19.png">
        </div>
* 选`Quad CCD`读出模式，如下图
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture20.png">
        </div>

#### CCD光纤排列
* 双通道读出模式下，CCD上的光纤排列情况
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture21.png">
        </div>
* 对应二维图像中的光纤排列如下图所示。1-237号在A罐中，对应CCD下方两块区域；248-494号在B罐中，对应CCD上方两块区域。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture22.png">
        </div>

### 对目标源曝光
  ```diff
  - 曝光前需确定真空度规已关闭！
  ```
* test 



