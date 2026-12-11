# 非专业Android开发人员
### 一边看官方文档，一边查资料，手动撸代码。。。。。。

一款简单的观看[漫画柜](https://www.manhuagui.com)漫画APP，没有性能测试，没有兼容性测试。  
  
站点不能访问，需要自备代理。

手头上只有两台机子：android8、android11。在android11上功能还算正常，在android8上有点问题，基于能用就行的原则，不太影响使用的问题，懒得修了。

#### 在android8上发现的问题：
~~1. 看图时，进入全屏，隐藏状态栏。切换后台，再切回来，状态栏会显示。~~  
2. 导出观看记录时，不能直接选择下载目录保存，应用会崩掉退出。需要选择一个子目录才能正常保存。
   
   
### 不能保证在其它机子也能正常使用!!!  
  
## 关于“阅读方向”设置  

### 从左往右、从右往左  
适用于观看大部分漫画作品。  
　　
### 上下滑动  
适用于观看大部分漫画作品＋被分割成多张长图(如:800x10000像素)的长条漫，如：拥抱星星的剑士。  
　　
### Webtoon  
适用于观看被分割成很多张小图片的长条漫，如：我独自升级、最强暗杀者异世界转移。
   
　　
### 在长滚动列表，双击TAG可以快速回到顶部
### 在观看漫画时，双击中间区域，可以放大图片，再次双击还原。在放大图片时，可以单指拖动图片、双指缩小(放大)图片
### 在观看漫画时，当阅读方向设置为“从左往右（从右往左）”时，点击屏幕左、右两侧，可返回上一页(如果不是第一章节的第1页，则是返回上一章节)，或进入下一页(如果不是最后章节的最后1页，则是进入下一章节)。当阅读方向设置为“上下滑动”时，点击屏幕的顶部（不显示跳页、设置情况下）、底部，如果不是第一章节的第1页，则是返回上一章节，如果不是最后章节的最后1页，则是进入下一章节。  
  
### APP是没有嵌入任何广告内容的！  
  
### 请不要相信视频中出现的任何广告内容，也不要用浏览器去打开浏览！！！
   
   
### 更新记录  
##### 20261211  
1. "设置"界面，漫画来源新增一项：Rawkuma。看生肉漫画。
2. 漫画详情，章节界面改版：手风琴吸顶分类，实现定位、排序、超过100话可按关键字搜索。
3. 因路漫漫多次更改域名，在应用启动时，后台发起请求，从路漫漫的发布页获取最新的网站地址。
4. 因路漫漫、AGE动漫更新了网站代码，对一些问题进行修复。

说明：  
a. 只有在应用被完全杀掉(从任务栏中划掉)的情况下，启动应用，才会发起请求。
b. 在系统设置允许应用通知的情况下，如果获取的最新网址与当前使用的网址不一致，更新成功，会收到通知。
c. Rawkuma漫画有avif格式的图片，因此引入`io.github.awxkee:avif-coder-coil`依赖，导致APK体积变大。

<img src="screenshots/v1.0.7/01.jpg" width="47%" style="margin-right: 10px;"  />
<img src="screenshots/v1.0.7/02.jpg" width="47%" />
<img src="screenshots/v1.0.7/03.jpg" width="47%" style="margin-right: 10px;" />
<img src="screenshots/v1.0.7/04.jpg" width="47%" />
<img src="screenshots/v1.0.7/05.jpg" width="47%" />

##### 20261017
1. 在"我的"新增一个观看动漫入口。
2. 一些小问题修复。

##### 20260518
1. 修改动漫详情中的“话集”分页方式，对几百集、上千集的操作友好一些，如：海贼王、名侦探柯南。
2. AGE动漫详情增加“查看评论”、“相关动画/推荐动画”。
3. 樱花动漫增加了“今日更新”、“热榜”。

说明：
对于AGE动漫的VIP播放源，尝试几次还是观看不了，那就切换其它非VIP源观看吧。  
  
<img src="https://images2.imgbox.com/62/33/q9Yk9N8i_o.png" width="49%"><img src="https://images2.imgbox.com/d1/60/Eb4ClImk_o.png" width="49%">  
<img src="https://images2.imgbox.com/ef/71/oFJDImvD_o.png" width="49%">  
<img src="https://images2.imgbox.com/69/29/Df9GvnaC_o.png" width="49%"><img src="https://images2.imgbox.com/cd/9e/cW70hhZ7_o.png" width="49%">  
  
##### 20260514
1. 在"我的"新增观看动漫入口。
2. 简单实现动漫列表查询展示、搜索、查看详情、观看视频等功能。
3. 在"观看记录"可查询动漫观看历史记录。
4. 设置阅读方向新增加一项：Webtoon。该项主要用于观看被分割成很多张小图片的长条漫，如：我独自升级、最强暗杀者异世界转移。
  
说明：  
a. 从旧版本升级时，建议先导出观看记录备份。  
b. 不能观看动漫视频的，可尝试将相关域名加入代理名单中。  
c. 樱花动漫源站点的搜索功能不好用，直接复制作品标题去搜索，也有可能搜索不到结果。直接用拼音去搜索，可能会有搜索结果。  
d. 樱花动漫观看动漫视频时，大概在5分钟，会有广告内容出现，时长大概20秒、30秒。这是站点视频源问题，它的视频都是嵌入了广告内容的。有一些长视频，在中间或者结尾，也有可能嵌入了广告内容。  
e. AGE动漫的VIP播放源，大概率观看不了，网站有加密，js逆向不好搞。其它非VIP路线，视频源估计也是了嵌入了广告内容的。
  
![](https://images2.imgbox.com/f4/2e/hi3esRV1_o.jpg)![](https://images2.imgbox.com/00/83/cTDiMkfF_o.jpg)
![](https://images2.imgbox.com/16/58/dpA0fmV4_o.jpg)
![](https://images2.imgbox.com/c5/06/XyINvamf_o.jpg)![](https://images2.imgbox.com/99/5a/bZRzcTBT_o.jpg) 
![](https://images2.imgbox.com/92/f0/o3xG2p4k_o.jpg)![](https://images2.imgbox.com/d5/0c/LqSnw14d_o.jpg) 
![](https://images2.imgbox.com/c0/97/SLgPfy9U_o.jpg)![](https://images2.imgbox.com/0a/d7/X3cUhKpz_o.jpg) 
    
##### 20260502
1. 整合拷贝漫画，在设置里切换。
2. 观看记录的“列表展示”、“全部删除”这两功能会根据来源站过滤数据。
3. 在观看漫画时，点击顶部的数字区域，在右上角会显示一个设置按钮，可对阅读方向进行设置。

说明：
在观看拷贝漫画时，可能会碰到被站点阻断的情况，说“你或周边的人使用破解版，需要去站点下载正版”，这时APP是获取不到数据的，只能等待一段时间。  
(有能力的，可以去站点下载正版支持一下^_^)
   
##### 20260424
1. 在观看漫画时，在第1张、最后1张图片，点击左右两侧区域，根据阅读方向，可以返回阅读上一章节内容(非第1章节)、继续阅读下一章节内容(非最后1章节)。
2. 删除没有用到的依赖包，减少apk大小。
3. 解决“在沉浸式全屏观看漫画时，从前台切换到后台，再切换回到前台，沉浸式不生效”的问题。
4. 在观看漫画时，点击顶部的数字区域，显示跳页输入框，输入数字后，点击按钮，进行页面跳转。
   
#### 首页
![](https://images2.imgbox.com/96/fc/a4JFGmUB_o.png)
   
   

#### 漫画大全
![](https://images2.imgbox.com/4f/2b/wWbvBvEi_o.png)
![](https://images2.imgbox.com/01/b6/9fwhLx56_o.png)
   
   

#### 排行榜
![](https://images2.imgbox.com/df/6d/MFEVZrtn_o.png)
   
   

#### 漫画详情
![](https://images2.imgbox.com/ef/c6/x9GGHr83_o.png)
![](https://images2.imgbox.com/81/2a/qKbODyFr_o.png)
![](https://images2.imgbox.com/3b/e1/Z8WMkRf8_o.png)
   
   

#### 我的
![](https://images2.imgbox.com/e6/fd/H9a6EkvL_o.png)
   
   

#### 观看记录
![](https://images2.imgbox.com/63/78/wRZN0Z1J_o.png)
