## 一、LFM什么鬼？可以干嘛
LFM是做矩阵分解用的，就是输入一个大的评分矩阵R

把它分解成两个小矩阵，分别是P 和 Q
![懒得画了，简书复制过来的图片](https://upload-images.jianshu.io/upload_images/7308898-a94581a28d9a735b.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp)

## 二、如何梯度下降求解

公式						
$$ L=\sum_{u=1}^m{\sum_{i=1}^n{(P_u^TQ_i-R_{ui})^2}}+\sum_{u=1}^m{\lambda|P_u|^2}+\sum_{i=1}^n{\lambda|Q_i|^2} $$

% Options for packages loaded elsewhere
\PassOptionsToPackage{unicode}{hyperref}
\PassOptionsToPackage{hyphens}{url}
%
\documentclass[
]{article}
\usepackage{lmodern}
\usepackage{amssymb,amsmath}
\usepackage{ifxetex,ifluatex}
\ifnum 0\ifxetex 1\fi\ifluatex 1\fi=0 % if pdftex
  \usepackage[T1]{fontenc}
  \usepackage[utf8]{inputenc}
  \usepackage{textcomp} % provide euro and other symbols
\else % if luatex or xetex
  \usepackage{unicode-math}
  \defaultfontfeatures{Scale=MatchLowercase}
  \defaultfontfeatures[\rmfamily]{Ligatures=TeX,Scale=1}
\fi
% Use upquote if available, for straight quotes in verbatim environments
\IfFileExists{upquote.sty}{\usepackage{upquote}}{}
\IfFileExists{microtype.sty}{% use microtype if available
  \usepackage[]{microtype}
  \UseMicrotypeSet[protrusion]{basicmath} % disable protrusion for tt fonts
}{}
\makeatletter
\@ifundefined{KOMAClassName}{% if non-KOMA class
  \IfFileExists{parskip.sty}{%
    \usepackage{parskip}
  }{% else
    \setlength{\parindent}{0pt}
    \setlength{\parskip}{6pt plus 2pt minus 1pt}}
}{% if KOMA class
  \KOMAoptions{parskip=half}}
\makeatother
\usepackage{xcolor}
\IfFileExists{xurl.sty}{\usepackage{xurl}}{} % add URL line breaks if available
\IfFileExists{bookmark.sty}{\usepackage{bookmark}}{\usepackage{hyperref}}
\hypersetup{
  hidelinks,
  pdfcreator={LaTeX via pandoc}}
\urlstyle{same} % disable monospaced font for URLs
\usepackage{graphicx}
\makeatletter
\def\maxwidth{\ifdim\Gin@nat@width>\linewidth\linewidth\else\Gin@nat@width\fi}
\def\maxheight{\ifdim\Gin@nat@height>\textheight\textheight\else\Gin@nat@height\fi}
\makeatother
% Scale images if necessary, so that they will not overflow the page
% margins by default, and it is still possible to overwrite the defaults
% using explicit options in \includegraphics[width, height, ...]{}
\setkeys{Gin}{width=\maxwidth,height=\maxheight,keepaspectratio}
% Set default figure placement to htbp
\makeatletter
\def\fps@figure{htbp}
\makeatother
\setlength{\emergencystretch}{3em} % prevent overfull lines
\providecommand{\tightlist}{%
  \setlength{\itemsep}{0pt}\setlength{\parskip}{0pt}}
\setcounter{secnumdepth}{-\maxdimen} % remove section numbering

\author{}
\date{}

\begin{document}

LFM推导

\begin{figure}
\centering
\includegraphics{https://upload-images.jianshu.io/upload_images/7308898-a94581a28d9a735b.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp}
\caption{}
\end{figure}

\[L=\sum_{u=1}^m{\sum_{i=1}^n{(P_u^TQ_i-R_{ui})^2}}+\sum_{u=1}^m{\lambda|P_u|^2}+\sum_{i=1}^n{\lambda|Q_i|^2}\]

因为我们认为用户之间是相互独立的，也就是说可以求出P1的增量，P2的增量

再把这些Pu给拼起来，成为一个矩阵P。所以有

\[L_u=\sum_{i=1}^n{(P_u^TQ_i-R_{ui})^2}+\lambda|P_u|^2+\sum_{i=1}^n{\lambda|Q_i|^2}\]

两个未知数怎么办? P 和Q

思路：先固定Q，求P；再反过来，固定P，求Q；

循环反复，交替进行，直到达到要求或者一定批次

想最小化损失函数？ 求导数、负梯度方向走

\[P_u=P_u-\alpha \frac{\partial L_u}{\partial P_u}\]

\begin{aligned}
&\frac{\partial{L_u}}{\partial{P_u}} \\
&= \sum_{i=1}^n 2(P_u^TQ_i-R_{ui})Q_i+2\lambda P_u \\

&= 2\left[\sum_{i=1}^n (P_u^TQ_i-R_{ui})Q_i+\lambda P_u\right] \\
&=2\left[(P_u^TQ_1-R_{u1})\left[\begin{matrix}Q_{11} \\ Q_{12} \\ ... \\ Q_{1K} \end{matrix}\right]+(P_u^TQ_2-R_{u2})\left[\begin{matrix}Q_{21} \\ Q_{22} \\ ... \\ Q_{2K} \end{matrix}\right]+...+(P_u^TQ_n-R_{un})\left[\begin{matrix}Q_{n1} \\ Q_{n2} \\ ... \\ Q_{nK} \end{matrix}\right]+\lambda \left[\begin{matrix}P_{11} \\ P_{12} \\ ... \\ P_{1K} \end{matrix}\right]\right] 
\end{aligned}

所以，有

\[P_u=P_u-\alpha \frac{\partial L_u}{\partial P_u} \\

\left[\begin{matrix}P_{11} \\ P_{12} \\ ... \\ P_{1K} \end{matrix}\right]  - \alpha *2\left[(P_u^TQ_1-R_{u1})\left[\begin{matrix}Q_{11} \\ Q_{12} \\ ... \\ Q_{1K} \end{matrix}\right]+(P_u^TQ_2-R_{u2})\left[\begin{matrix}Q_{21} \\ Q_{22} \\ ... \\ Q_{2K} \end{matrix}\right]+...+(P_u^TQ_n-R_{un})\left[\begin{matrix}Q_{n1} \\ Q_{n2} \\ ... \\ Q_{nK} \end{matrix}\right]+\lambda \left[\begin{matrix}P_{11} \\ P_{12} \\ ... \\ P_{1K} \end{matrix}\right]\right]\]

所以

\[P_{uk}=P_{uk}-\alpha * \sum_{i=1}^n (P_{u}^TQ_{i}-R_{ui})Q_{ik}\]

推出这条公式，我们就去写代码啦

\end{document}

## 三、代码实现
见git库中lfm目录