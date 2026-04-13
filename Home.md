# 观测前准备

1. 准备一组观测源的ra, dec（hms, dms格式），包括若干组有一定优先排序的目标源及它附近的两块Sky观测区域的位置坐标，另外，每个晚上建议选取两颗流量定标星（也要列出它们的坐标），分别适合观测夜开始的时候观测，以及观测夜结束的时候观测。
	* 例如，需要观测NGC4151中心区域，它的坐标为RA: 12:10:32.5812, DEC: +39:24:21.056
	* 一般的CHILI观测目标都是暗弱的面源，相应的sky观测必不可少。因为背景天光随位置和时间都有变化，所以，Sky的位置不宜离目标源太远，而且对暗弱面目标，建议每两次曝光之间都做一次Sky。
	* 流量定标星可从HST、Keck等观测台站上搜索。如果实在不知道怎么选择，可提前和CHILI团队沟通，团队可建议一些CHILI常用的定标星观测。
	* 目标源、sky、标准星都需要进行下面步骤3和4, 获得对应耐焦导星的region文件，指向时需要根据region文件证认位置。
2. 确认目标源在当日满足观测需求 
	* 在[Object Visibility ](https://astro.ing.iac.es/staralt/) 网页中选择丽江观测站，在坐标栏中输入目标源的ra, dec
	* 检查观测条件。例如，是否满足目标源的地平高度>40度，离月亮较远，等等。
3. 获得目标源FITS图像，以便证认目标源的位置。
	* CHILI-IFS与导星之间覆盖约15角分的视场，所以要求证认的FITS图像至少30*30角分以上。
	* [如何获得大视场的FITS图像](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E8%8E%B7%E5%BE%97%E5%A4%A7%E8%A7%86%E5%9C%BA%E7%9A%84FITS%E5%9B%BE%E5%83%8F)
4. 获得CHILI视场、耐焦视场、CHILI导星视场的相对位置关系
	* 下载[chili_offset_2512.py](https://github.com/chili-pub/obs/blob/main/chili_fov.py)程序，输入目标源的ra,dec, 运行程序，生成.reg文件

        >     ra_ifs = '12:10:32.5812'
        >     dec_ifs = '+39:24:21.056'
        >     ifs2others(ra_ifs, dec_ifs, 'NGC4151.reg')

	* 在ds9打开FITS图像，在Region中选择Open Regions, 加载chili_fov所输出的.reg文件。
	* 结果如下图所示。当目标源进入IFS视场时，要求耐焦导星视场内有足够的亮星，便于导星和后期证认坐标。

        <div align=left>
        <img src="https://github.com/chili-pub/obs/blob/main/pictures/Picture2.png">
        </div>
	* 这些图像建议保存在某处，以便观测时随时拿出来对照比较，看指向是否是需要的区域。

5. 准备记录观测的log文件
	* log文件示例 [see the example](https://github.com/chili-pub/obs/blob/main/log_example.xlsx)

# 观测当晚

1. 如果是第一天观测，需要先去圆顶读真空读数，记录，顺便把真空杜规的网线拔出（这样真空杜规就断电了）。然后把CCD controller的电源turn on。观察CCD controller上的灯是否亮起来（此时电脑没有接上，应该是只亮一个绿灯）。

2. 一般一个观测夜的观测安排是这样的：
    * setup电脑，建立当天的观测目录；
    * 打开OWL，并进行相关设置，特别是观测数据的保存目录要改为当天（刚建立）的目录；
    * 打开定标灯页面（通常在计算机另一个desk上）；
    * 如果天是亮的，可以做一下定标灯观测，练习操作熟练度；
    * 如果天已经暗下来了，但正式观测还没开始，就可以take一组bias（0s曝光、open shutter的那个选项不要勾选）
    * 当可以正式观测的时候，视当时天气情况实时调整，一般是：目标源1Sky1-目标源1dither1-目标源1Sky2-目标源1dither2-目标源1Sky1-目标源1dither3-目标源1Sky2-定标星1-定标星sky-目标源2Sky1-目标源2dither1-目标源2Sky2-目标源2dither2-目标源2Sky1-目标源2dither3-目标源2Sky2-定标星1-定标星sky
    * 以上观测都要确保定标灯都关闭，定标灯挡板也关闭（一定要double check！！！），观测选择open shutter（！！！）
    * 在以上观测序列中还要穿插定标观测：
        + 要有11-20组bias（0s，shutter不open（这点很重要！），同时也看看定标灯是否都关好了，定标灯挡板开不开无所谓）。
        + 一系列定标灯操作，详细见下。
	+ 有时间的话（比如卡焦在观测的时候，或者天气不好等待的时候），做一些dark的观测，曝光时长从10s到1800s不等，保持shutter关闭（很重要，不要勾选open shutter），观测出来的图像应该没有fiber的图案。

    * 定标灯的操作可见：（[如何拍摄定标灯谱](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9C%E5%AE%9A%E6%A0%87%E7%81%AF%E8%BF%9B%E8%A1%8C%E5%AE%9A%E6%A0%87%E7%81%AF%E8%A7%82%E6%B5%8B)），一般来说，执行以下定标灯观测：
        + 至少3组连续谱定标（一般9s曝光，选SLS灯，定标灯挡板一定要on），3组Hg灯（一般3s），3组Cd灯（一般4s，Cd灯有个逐渐热起来的过程, 可等待1分钟，发射线强度也会随之发生变化），然后把Cd和Hg灯都打开（如果刚做过Cd灯，就只需要打开Hg灯就行），做3组2s曝光。
	+ 定标灯观测不可以在别人观测的时候进行，一般在夜晚刚开始，望远镜在setup的时候，或者半夜，望远镜从卡焦shift到耐焦的过程中做（大概需要十几分钟，需要提前跟观测助手通气儿，让他告诉你他们在做这个操作了，否则可能他们做完了我们才知道）。
	+ 定标灯观测做完后，一定记得把所有定标灯关掉，挡板也关掉。


2. CHILI电脑的显示器、键盘、鼠标等安置妥当，打开CHILI主机。
    * 在CHILI data目录里先产生一个用于存储当天数据的目录。
    * 可以在这个目录下打开OWL，这样当天owl运行的log应该就在当天的数据目录下（一般情况下并没有太大的参考价值，所以这一步并不要求）。
    * 首次开机需要完成基本设置（[CHILI主机准备](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9CCHILI%E6%8E%A7%E5%88%B6%E8%BD%AF%E4%BB%B6%E2%80%90%E2%80%90OWL#chili%E4%B8%BB%E6%9C%BA%E5%87%86%E5%A4%87)）并熟悉界面。
    * 如果已经是第二天操作，仪器处于待机状态，则可以跳过
    * 打开以后，可以做一个0s曝光的尝试，注意OWL操作
    * 除了OWL，还需要打开定标灯页面(在浏览器上打开10.18.0.93/logon.htm页面, [定标灯操作](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9C%E5%AE%9A%E6%A0%87%E7%81%AF%E8%BF%9B%E8%A1%8C%E5%AE%9A%E6%A0%87%E7%81%AF%E8%A7%82%E6%B5%8B))，以便更方便地操作定标灯观测。


2. 打开CHILI导星电脑
    * 如何操作CHILI导星 [see the manual](https://github.com/chili-pub/obs/blob/main/CHILI_guider_manual_v2.1.docx)

3. 等待观测助手将望远镜设置为耐焦模式（这时一般穿插定标灯观测）。

4. 望远镜到位后，将目标源坐标ra,dec（hms,dms格式）告诉观测助手，进行指向。

5. 解算导星位置，计算此时指向位置与目标位置的偏离量（offset）
    * wifi连接“TEL”, 密码：ljgtoo1@gmg
    * 登陆耐焦导星的服务器：ssh eng@10.18.0.30  密码：ljgtoo1
    * 运行命令：sh ./chili_offset_2512.sh 20250404 66  (需要将20250404修改为当晚的观测日期， 66修改为观测的导星的文件名，在显示屏幕上有)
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

* 确认定标灯是关闭的

* 数据存储和拷贝：

* 数据处理：

    * WCS定标

    * pipeline



