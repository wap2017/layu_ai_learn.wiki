## 一、LFM什么鬼？可以干嘛
LFM是做矩阵分解用的，就是输入一个大的评分矩阵R

把它分解成两个小矩阵，分别是P 和 Q
![懒得画了，简书复制过来的图片](https://upload-images.jianshu.io/upload_images/7308898-a94581a28d9a735b.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp)

## 二、如何梯度下降求解

公式						
$$ L=\sum_{u=1}^m{\sum_{i=1}^n{(P_u^TQ_i-R_{ui})^2}}+\sum_{u=1}^m{\lambda|P_u|^2}+\sum_{i=1}^n{\lambda|Q_i|^2} $$


## 三、代码实现
见git库中lfm目录