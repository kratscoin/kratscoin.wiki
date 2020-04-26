# **Kratscoin (KTC) Mining Instruction**

## Mining Krastcoin (KTC) with AntMiner (S7, S9, S9i, T9, T9+, V9), a detailed instruction.

Kratscoin is mined using a cryptographic algorithm (SHA-256). Using Antminer S9 as an example, we will introduce the operation process of mining:

1. Kratscoin pool account registration and configuration

2. Install the miner, connect miner with a network cable and turn on the power (the voltage needs to be around 210v-230v; 1M bandwidth can carry about 200 machines; the local network should be stable) 

3. Get miner’s IP. 

* To download miner IP reporter software please click on the link: https://www.AntPool.com/download.htm?m=tools

* Go to “_Worker IP Configuration Tools V1.0_” to download. Requirement: Miner must be connected with a network cable and powered on; Your computer and your miner need to be in the same IP range (For example, miner’s IP is 192.168.0.2; computer’s IP is 192.168.0.67; Then they are in same IP range). Detailed information please refer to the downloaded manual. (Hint: If a warning pops up by downloading, please close the anti-virus software on the computer. This software is completely safe.)

<a href="https://ibb.co/M6g0HSN"><img src="https://i.ibb.co/zJmvgxf/Picture1.png" alt="Picture1" border="0"></a>

<a href="https://ibb.co/SxDgFkV"><img src="https://i.ibb.co/N3gqc0W/Picture2.png" alt="Picture2" border="0"></a>

4. Set static IP for miners

* If you own more than three miners, we would like to recommend that you set static IP for your miners to better manage them.

* Static IP setting software and manual please click on the link:
https://www.AntPool.com/download.htm?m=tools

* Go to “Worker IP Configuration Tools V1.0” to download. Follow the manual for detailed operation process (Hint: If a warning pops up by downloading, please close the anti-virus software on the computer. This software is completely safe.)

5. Log in miner backstage

* After you find miner IP using IP reporter tool, open the browser on your computer (recommended browser is Chrome or Firefox, and computer needs to be in the same IP range), enter the found IP into the address bar of the browser, and proceed to login using _root_ for both the username and password:

<a href="https://ibb.co/0m5zNCc"><img src="https://i.ibb.co/MZdJTcs/Picture5.png" alt="Picture5" border="0"></a>

* Miner information page after login:

<a href="https://ibb.co/ng1VBD4"><img src="https://i.ibb.co/vwdrhJf/Picture6.png" alt="Picture6" border="0"></a>

6. Connect to Kratscoin pool and set up workers

* stratum server address: 

* stratum+tcp://one.kratscoin.org:3008
* stratum+tcp://one.kratscoin.org:3032
* stratum+tcp://one.kratscoin.org:3256
                  
* Set up workers and connect to kratscoin pool (worker name is sub-account name + suffix, 
for example, sub-account: always; the first worker could be named as: always.01, the second: always.02 and so on)

* Fill in three stratum server addresses to miner backstage (recommended to fill one same worker name for the three server addresses, 123 could be taken as password). Click “Save & Apply” to run the miner.

<a href="https://ibb.co/jzyCnmx"><img src="https://i.ibb.co/MfczFrj/Picture7.png" alt="Picture7" border="0"></a>

* Keep miner running for about 10 minutes; check miner hash rate, temperature and other parameters under miner status from miner information page.

_(Note: As long as one of the three stratum server addresses is Alive, the connection would be ok. For once the primary server is in Dead state, miner will switch to the second address automatically, and this will not impact your earnings.)_

<a href="https://ibb.co/8gqsyvQ"><img src="https://i.ibb.co/v4pqNyM/Picture8.png" alt="Picture8" border="0"></a>

Parameters under Miner Status:

* A: Operation time
* B: Miner hash rate
* C: Pool connection status, “Alive” means connected
* D: Error rate, normally lower than 0.03%
* E: Number of Hash boards
* F: Number of chips detected in the chain
* G: ASIC frequency setting
* H: Hash rate of each hash board
* I: Hash board temperature
* J: ASIC temperature
* K: ASIC status, “O” indicates OK; “X” indicates error; “-” indicates dead
* L: Fan speed

# **Kratscoin（KTC）挖矿说明**

## 使用AntMiner（S7，S9，S9i，T9，T9 +，V9）挖矿 Krastcoin（KTC），详细说明

Kratscoin使用加密算法（SHA-256）进行开采。以Antminer S9为例，我们将介绍挖矿的操作过程

1. Kratscoin 矿池账户的注册和认证

2. 安装好矿机，用网线连接矿机，接通电源(电压需要在210V-230V左右;1M带宽 可以承载200台左右的机器;本地网络线路要稳定) 

3. 获取矿工的IP 

* 下载矿工IP报告软件请点击链接: https://www.AntPool.com/download.htm? m=tools & 下载 “ Worker IP Configuration Tools V1.0”

* 你的电脑和你的矿工需要在同一个IP范围内(例如: 矿工的IP是 192.168.0.2，电脑的IP是 192.168.0.67，那么它们在同一个IP范围内)。详细的信息请参考下载的手册。(提示:如果下载 后弹出警告，请关闭电脑上的杀 毒软件。该软件是完全安全的。)

<a href="https://ibb.co/M6g0HSN"><img src="https://i.ibb.co/zJmvgxf/Picture1.png" alt="Picture1" border="0"></a>

<a href="https://ibb.co/SxDgFkV"><img src="https://i.ibb.co/N3gqc0W/Picture2.png" alt="Picture2" border="0"></a>

4. 设置静态IP

* 注意:如果你拥有三个以上的矿机，我们建议你为你的矿机 设置静态IP，以便更好的管理。

* 静态IP设置软件和手册，请单击以下链接：
https://www.AntPool.com/download.htm?m=tools

* 下载 “Worker IP Configuration Tools V1.0”. 详细的信息请参考下载的手册。(提示:如果下载 后弹出警告，请关闭电脑上的杀 毒软件。该软件是完全安全的。)

5. 登录矿工后台

* 使用IP举报工具找到矿工IP后，打开电脑上的浏览器(推荐浏览器为Chrome或 Firefox，且电脑需要在同一IP范围内)。在浏览器的地址栏中输入找到的IP。

<a href="https://ibb.co/0m5zNCc"><img src="https://i.ibb.co/MZdJTcs/Picture5.png" alt="Picture5" border="0"></a>

* 你应该会看到这个:

<a href="https://ibb.co/ng1VBD4"><img src="https://i.ibb.co/vwdrhJf/Picture6.png" alt="Picture6" border="0"></a>

6. 连接到Kratscoin矿池并设置工人

* stratum server address: 

* stratum+tcp://one.kratscoin.org:3008
* stratum+tcp://one.kratscoin.org:3032
* stratum+tcp://one.kratscoin.org:3256
                  
* Set up workers and connect to kratscoin pool (worker name is sub-account name + suffix, 
for example, sub-account: always; the first worker could be named as: always.01, the second: always.02 and so on)

* Fill in three stratum server addresses to miner backstage (recommended to fill one same worker name for the three server addresses, 123 could be taken as password). Click “Save & Apply” to run the miner.

<a href="https://ibb.co/jzyCnmx"><img src="https://i.ibb.co/MfczFrj/Picture7.png" alt="Picture7" border="0"></a>

* 保持挖矿机运行10分钟左右;从挖矿机信息页面检查挖矿机状 态下的哈希率、温度等参数

_(Note: As long as one of the three stratum server addresses is Alive, the connection would be ok. For once the primary server is in Dead state, miner will switch to the second address automatically, and this will not impact your earnings.)_

<a href="https://ibb.co/8gqsyvQ"><img src="https://i.ibb.co/v4pqNyM/Picture8.png" alt="Picture8" border="0"></a>

Parameters under Miner Status:

* A: 操作时间
* B: 矿工哈希率
* C: 矿池连接状态， "Alive "表示 已连接完毕
* D: 误差率，通 常低于0.03%
* E: 哈希板的数量
* F: 链中检测到的芯片数量
* G: ASIC 频率设定
* H: 每个散列板的散列率
* I: 散列板温度
* J: ASIC温度
* K: ASIC状态， 'O' 表示OK; 'X' 表示错误; '-' 表示死机
* L: 风机转速

