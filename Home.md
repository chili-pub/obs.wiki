# 观测前准备

* 准备目标源的ra, dec（hms, dms格式）
	* 例如，需要观测NGC4151中心区域，它的坐标为RA: 12:10:32.5812, DEC: +39:24:21.056
	* 如果需要观测对应的sky, 需要准备Sky的坐标
* 确认目标源在当日满足观测需求 
	* 在[Object Visibility ](https://astro.ing.iac.es/staralt/) 网页中选择丽江观测站，在坐标栏中输入目标源的ra, dec
	* 检查观测条件。例如，是否满足目标源的地平高度>40度，离月亮较远，等等。
* 获得目标源FITS图像，以便证认目标源的位置。
	* CHILI-IFS与导星之间覆盖约15角分的视场，所以要求证认的FITS图像至少30*30角分以上。
	* [如何获得大视场的FITS图像](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E8%8E%B7%E5%BE%97%E5%A4%A7%E8%A7%86%E5%9C%BA%E7%9A%84FITS%E5%9B%BE%E5%83%8F)
* 获得CHILI视场、耐焦视场、CHILI导星视场的相对位置关系
	* 下载[chili_fov.py](https://github.com/chili-pub/obs/blob/main/chili_fov.py)程序，输入目标源的ra,dec, 运行程序，生成.reg文件

        >     ra_ifs = '12:10:32.5812'
        >     dec_ifs = '+39:24:21.056'
        >     ifs2others(ra_ifs, dec_ifs, 'NGC4151.reg')

	* 在ds9打开FITS图像，在Region中选择Open Regions, 加载chili_fov所输出的.reg文件。
	* 结果如下图所示。当目标源进入IFS视场时，要求耐焦导星视场内有足够的亮星，便于导星和后期证认坐标。

        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture2.png">
        </div>

* 准备记录观测的log文件
	* log文件示例 [see the example](https://github.com/chili-pub/obs/blob/main/log_example.xlsx)

# 观测当晚

1. 打开CHILI主机。
    * 首次开机需要完成基本设置（[CHILI主机准备](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9CCHILI%E6%8E%A7%E5%88%B6%E8%BD%AF%E4%BB%B6%E2%80%90%E2%80%90OWL#chili%E4%B8%BB%E6%9C%BA%E5%87%86%E5%A4%87)）并熟悉界面。
    * 如果已经是第二天操作，仪器处于待机状态，则可以跳过

2. 打开CHILI导星电脑
    * 如何操作CHILI导星 [see the manual](https://github.com/chili-pub/obs/blob/main/CHILI_guider_manual_v2.1.docx)

3. 等待观测助手将望远镜设置为耐焦模式。

4. 望远镜到位后，将目标源坐标ra,dec（hms,dms格式）告诉观测助手，进行指向。

5. 解算导星位置，计算此时指向位置与目标位置的偏离量（offset）
    * wifi连接“TEL”, 密码：ljgtoo1@gmg
    * 登陆耐焦导星的服务器：ssh eng@10.18.0.30  密码：ljgtoo1
    * 运行命令：chili_fg02.sh 20250404 66  (需要将20250404修改为当晚的观测日期， 66修改为观测的导星的文件名，在显示屏幕上有)
    * 运行后会输出一个offset值，例如下图，将这个offset值报给观测助手，则他将操作望远镜指向你的目标源位置

        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture23.png">
        </div>
6. 检验offset之后指向是否正确
    * 对比此时耐焦导星视场中的星像与准备好的FITS图像中导星视场的位置是否一致
        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture24.png" width="300px">
        </div>
7. 等待观测助手在off之后的位置成功导星。
    * 若视场范围内亮星较少，可采用单星模式进行导星，并延长导星相机的曝光时间。
    * 若无法成功导上，在曝光过程中的星像会被拉长。

8. 导星成功后，操作CHILI主机，进行IFS曝光
    * [如何操作CHILI-IFS曝光](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9CCHILI%E6%8E%A7%E5%88%B6%E8%BD%AF%E4%BB%B6%E2%80%90%E2%80%90OWL#%E5%AF%B9%E7%9B%AE%E6%A0%87%E6%BA%90%E6%9B%9D%E5%85%89)

9. 根据需要，切换目标源对应的sky或者切换至下一个目标源，进行曝光（即重复步骤4-8）。

10. 选择合适的标准星，将ra, dec告知观测助手，再次重复步骤4-8进行曝光。

11. 在观测开始前或后空余的时间，拍摄bias, flat, 及灯谱。
    * [如何拍摄定标灯谱](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9CCHILI%E6%8E%A7%E5%88%B6%E8%BD%AF%E4%BB%B6%E2%80%90%E2%80%90OWL#%E5%AF%B9%E5%AE%9A%E6%A0%87%E7%81%AF%E6%93%8D%E4%BD%9Cflat-lamp)

12. 在观测过程中需要及时记录log文件，反映观测中的信息。
    * 例如，fits文件名、目标源名称、曝光时间、天气情况、导星状况、望远镜状况等等。


### 观测中的快视功能


# 观测结束后

* 数据存储和拷贝：

* 数据处理：

    * WCS定标

    * pipeline



