# CHILI主机准备
### 到达圆顶后
* 在圆顶内，记录CHILI的真空计读数，一般为10^-6。确认情况正常后，可拔下网线接口。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture10.png" width="500px">
        </div>
* 在圆顶内，打开CHILI CCD controller的硬件开关。
    * controller位于两个CCD之间，正常工作时右下角会有六个绿灯。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture10b.png" width="500px">
        </div>
* 到4楼拿CHILI主机的屏幕和键盘

### CHILI电脑开机
* 打开终端，输入`owl &`，会弹出一个主窗口和一个log窗口。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture12.png">
        </div>

### 设置控制器（controller）
* 点击setup按钮，打开设置窗口
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture13.png">
        </div>
* 勾选`Reset Controller`和`TIM Download`两个复选框，点击左上角`APPLY`按钮，这样就加载了tim*.lod文件
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture14.png" width="700px">
        </div>
* 勾掉`Reset Controller`和`TIM Download`两个复选框，勾选`Power On`和`Image Size`两个复选框，点击左上角`APPLY`按钮，注意要手动输入image size的行列数（如果A和B通道都打开，cols填4200，rows填2100）。这时controller就设置好了。看controller的灯亮的情况，确认它在正常工作。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture14b.png" width="700px">
        </div>

### CCD读出设置

* 点击`Options` > `Debug`(虫虫图标)，如图9；打开`Debug`窗口，如下图。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture17.png">
        </div>

* 点`Debug`窗口里面的`CMD`标签，然后**拉大**Debug窗口，以便于键入参数。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture18.png">
        </div>

* 在`Command`下面输入`SOS`，在`arg#0`下面输入：`414c4c` （A和B通道都打开），左上角按`RUN`
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture19.png">
        </div>
* 选`Quad CCD`读出模式，如下图
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture20.png">
        </div>

### CCD温度控制

* 点击“奔跑的小人”图标，会弹出温度控制窗口如下，记录CCD的温度
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture15.png">
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture16.png">
        </div>

### CCD光纤排列
* 双通道读出模式下，CCD上的光纤排列情况
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture21.png">
        </div>
* 对应二维图像中的光纤排列如下图所示。1-237号在A罐中，对应CCD下方两块区域；248-494号在B罐中，对应CCD上方两块区域。
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture22.png" width="700px">
        </div>

# 对目标源曝光

* 在桌面chili文件夹下面建一个对应本次观测的新文件夹（可能需额外开一个终端窗口完成这个任务）。

* 在曝光界面的`Dir`框内更改目录名，命名为刚生成的放数据的目录名。（见下图）， 在`File`写上要存数据的文件名（如初始输入test0.fits，会自动+1，即每次曝光会自动将下面的文件命名为test1.fits, test2.fits, test3.fits…）

* **检查真空计读数的网线是否拔掉了，否则会影响本底数据过强，引入额外噪声。**

* 曝光设置如下：
    * 手动输入曝光时长
    * 如果需要一次点击左上角`**EXPOSE**`进行多次曝光可以勾上`Multiple Exposures`复选框，并选择要曝光的次数。
    * `Open Shutter`，勾选代表曝光时打开快门，勾掉代表不开快门曝光（如做本底曝光时使用）。
    * `Beep`: 勾选代表曝光完成时报警
    * `Save`: 勾选代表图像将被保存
    * `Increment Filename`: 勾选代表自动为下一个曝光对应的图像文件名+1，无需手动重新起名。
    * `Dir`: 存数据的位置
    * `File`: 重复的文件名会覆盖上一个同名文件。

        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture25.png" width="700px">
        </div>

# 对定标灯操作（Flat, Lamp）
[如何操作定标灯进行定标灯观测](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9C%E5%AE%9A%E6%A0%87%E7%81%AF%E8%BF%9B%E8%A1%8C%E5%AE%9A%E6%A0%87%E7%81%AF%E8%A7%82%E6%B5%8B)

