# **Kratscoin (KTC) Mining Instruction**

## Mining Krastcoin (KTC) with AntMiner (S7, S9, S9i, T9, T9+, V9), a detailed instruction.

Kratscoin is mined using a cryptographic algorithm (SHA-256). Using Antminer S9 as an example, we will introduce the operation process of mining:

1. Kratscoin pool account registration and configuration

2. Install the miner, connect miner with a network cable and turn on the power (the voltage needs to be around 210v-230v; 1M bandwidth can carry about 200 machines; the local network should be stable) 

3. Get miner’s IP. 

* To download miner IP reporter software please click on the link: https://www.AntPool.com/download.htm?m=tools

* Go to “_Worker IP Configuration Tools V1.0_” to download. Requirement: Miner must be connected with a network cable and powered on; Your computer and your miner need to be in the same IP range (For example, miner’s IP is 192.168.0.2; computer’s IP is 192.168.0.67; Then they are in same IP range). Detailed information please refer to the downloaded manual. (Hint: If a warning pops up by downloading, please close the anti-virus software on the computer. This software is completely safe.)

<a href="https://imgur.com/d4Z0foQ"><img src="https://i.imgur.com/d4Z0foQundefined.png" title="source: imgur.com" /></a>

![](https://imgur.com/Ve6PfZn)

4. Set static IP for miners

* If you own more than three miners, we would like to recommend that you set static IP for your miners to better manage them.

* Static IP setting software and manual please click on the link:
https://www.AntPool.com/download.htm?m=tools

* Go to “Worker IP Configuration Tools V1.0” to download. Follow the manual for detailed operation process (Hint: If a warning pops up by downloading, please close the anti-virus software on the computer. This software is completely safe.)

5. Log in miner backstage

* After you find miner IP using IP reporter tool, open the browser on your computer (recommended browser is Chrome or Firefox, and computer needs to be in the same IP range), enter the found IP into the address bar of the browser, and proceed to login using _root_ for both the username and password:

![](https://imgur.com/bLMvyD4)

* Miner information page after login:

![](https://imgur.com/AhEW7Bl)

6. Connect to Kratscoin pool and set up workers

* stratum server address: 

stratum+tcp://one.kratscoin.org:3008
stratum+tcp://one.kratscoin.org:3032
stratum+tcp://one.kratscoin.org:3256
                  
* Set up workers and connect to kratscoin pool (worker name is sub-account name + suffix, 
for example, sub-account: always; the first worker could be named as: always.01, the second: always.02 and so on)

* Fill in three stratum server addresses to miner backstage (recommended to fill one same worker name for the three server addresses, 123 could be taken as password). Click “Save & Apply” to run the miner.

![](https://imgur.com/PIiDfeN)

* Keep miner running for about 10 minutes; check miner hash rate, temperature and other parameters under miner status from miner information page.

_(Note: As long as one of the three stratum server addresses is Alive, the connection would be ok. For once the primary server is in Dead state, miner will switch to the second address automatically, and this will not impact your earnings.)_

![](https://imgur.com/wXvh9fC)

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


