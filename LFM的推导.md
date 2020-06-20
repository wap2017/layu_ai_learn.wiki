## 一、LFM什么鬼？可以干嘛
LFM是做矩阵分解用的，就是输入一个大的评分矩阵R

把它分解成两个小矩阵，分别是P 和 Q
![懒得画了，简书复制过来的图片](https://upload-images.jianshu.io/upload_images/7308898-a94581a28d9a735b.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp)

## 二、如何梯度下降求解

$$
\mathbf{V}_1 \times \mathbf{V}_2 =  \begin{vmatrix} 
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
\frac{\partial X}{\partial u} &  \frac{\partial Y}{\partial u} & 0 \\
\frac{\partial X}{\partial v} &  \frac{\partial Y}{\partial v} & 0 \\
\end{vmatrix}
$$


## 三、代码实现
见git库中lfm目录