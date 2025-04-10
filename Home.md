Welcome to the obs wiki!


### 观测前准备

* 准备目标源的ra, dec 
	* 例如，需要观测NGC4151中心区域，它的坐标为RA: 12:10:32.5812, DEC: +39:24:21.056
* 确认目标源在当日满足观测需求 
	* 在[Object Visibility ](https://astro.ing.iac.es/staralt/) 网页中选择丽江观测站，在坐标栏中输入目标源的ra, dec
	* 检查观测条件。例如，是否满足目标源的地平高度>40度，离月亮较远，等等。
* 获得目标源FITS图像，以便证认目标源的位置。
	* [获得大视场的FITS图像](https://github.com/chili-pub/obs/wiki/%E5%A6%82%E4%BD%95%E8%8E%B7%E5%BE%97%E5%A4%A7%E8%A7%86%E5%9C%BA%E7%9A%84FITS%E5%9B%BE%E5%83%8F)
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
	* [log文件示例](https://github.com/chili-pub/obs/blob/main/log_example.xlsx)

### 观测当晚

###### 操作CHILI曝光

###### 操作耐焦导星

###### 操作CHILI导星

###### 观测中的快视功能


### 观测结束后

数据存储和拷贝：

数据处理：

WCS定标

pipeline



