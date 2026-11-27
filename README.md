# TataGo_Release
#### My own Go AI program 
I built a policy network similar to the one used in AlphaGo. I didn't train value network and I didn't use MCTS, which is something that could have been improved but there is nothing I can do about it due to hardware and time constraints, since the value network takes an awful lot of time to generate data. 

But I've managed to RL the policy network by using the policy network itself to generate data. But I don't think there is much improvement. This is also due to the fact that I couldn't generate a lot of data in a short period of time. 

The program uses tensorflow 2.8. 

# 獭獭狗

#### 介绍
自建围棋策略网络

使用Tensorflow的函数，没有用Keras。我用了Tensorflow 2.8。

采用SL+RL。单步策略权重无MCTS。

训练这个的初衷是因为作者对于围棋人菜瘾大。写一个神经网络超越作者的围棋水平是作者的梦想。仅供娱乐。

水平目前不是很清楚，初测应该在野狐1d左右（毕竟没有价值网络和MCTS做支撑，只有策略网络，其实也挺菜的，完全比不上Leela这些大神级别的程序）

作者知乎网站，私信会看
https://www.zhihu.com/people/Ming-X423/

之后会在知乎上介绍这个神经网络以及作者的踩坑过程。

#### 软件架构
软件架构说明

UI：用户界面，开狗运行这个即可，打开后会有弹窗。打开后就可以当成棋盘来用。包含悔棋，计分，停一手，和神经网络下棋（召唤小狗）
Board：围棋规则软件，负责判断落子是否符合规则，提子，数子（仅限终局），打劫等 
Player_Conv：神经网络：采用AlphaGo的结构：12层19*19*in*256+1层19*19*in*1的卷积神经网络
w_RL：numpy数组储存的权重数据 