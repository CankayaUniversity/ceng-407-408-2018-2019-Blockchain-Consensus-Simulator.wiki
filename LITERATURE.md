*****
# ****BLOCKCHAIN CONSENSUS SIMULATOR****
* ****Canay TAŞAR (c1511057@student.cankaya.edu.tr)****

* ****Hanife Hazel GÜLLER (c1611669@student.cankaya.edu.tr)****

* ****M.Mustafa ERCAN (c1511020@student.cankaya.edu.tr)****

* ****Yağmur Ebrar ÖZYURT (c1611864@student.cankaya.edu.tr)****

***

# ****ABSTRACT****

Blockchain is a concept that has gained popularity thanks to bitcoin.The most important reason for this system to stand out is that it is fast and reliable.Briefly ,blockchain explains the structure of the data blocks with each other hash function combined with the structure.This blockchain is kept in an independent database, which makes the system faster and more secure.It has a network that computers have access to and use of the database.The name of this network is P2P (Peer-to-peer) network.There is no server.Also consensus algorithms are used to ensure the security of networks.

In introduction part ; What is the blockchain? How is the data kept? Why use the consensus algorithm? How do I create network structures? And how can we simulate this system?
detailed information about the questions given.
In the last part of this study, simulation systems and simulation systems are given information about the application.
***
# ****INTRODUCTION****

A pseudonymous software developer going by the name of Satoshi Nakamoto proposed bitcoin in 2008, as an electronic payment system based on mathematical proof [3].The aim here is to create a virtual currency that is not connected to any central authority through the internet.With this virtual currency, we can make all the monetary transactions that we perform with the currencies we use.Therefore, crypto coins are widely used today in many different areas.

Another popular virtual currency is the ethereum.Ethereum is an open platform that enables developers to build and deploy decentralized applications such as smart contracts and other complex legal and financial applications [1].

The blockchain can be thought of as an electronic mail system that enables the transfer of digital coins (bitcoin, ethereum etc.).Details on the subject are explained in the first part of the article.

There are blocks where data is held, and the first block is called "Genesis Block". This block is considered the beginning of the blockchain.

Each block in the block chain is connected cryptographically. They also use hash functions to provide this connection. Hash functions work as an inter-block validation mechanism. The Hash functions encrypt data in a way that's hard to predict, thus providing data security.

The blockchain has a scattered database. The communication between the nodes connected to this database is provided by the P2P (peer to peer) network. Details on the subject are explained in the second part of the article.
Blockchain operations are seen by everyone. This also makes the network vulnerable to attacks. Details on the subject are explained in the third part of the article.
## ****1.WHAT İS THE BLOCKCHAIN?****
The biggest reason why Blockchain technologies are more popular these days is the success of bitcoin. Blockchain, also known distributed ledger, is used in many different areas such as banking, real estate sector and education. 

İmportant steps are being taken to expand its use blockchain. In the past two years, leading financial institutions have taken a quick step and set a new direction to collect blockchain guides and evidence of concepts.

At the same time, they financed software competitions in cooperation with financial technologies, opened innovation labs, participated in the consortium and worked with regulatory institutions to lay the groundwork for blockchains.

Blockchain is a shared, trusted, public ledger of transactions, that everyone can inspect but which no single user controls [2]. The lack of a central authority also creates a safer environment between the sender and the receiver.

Blockchain is a distributed database that has an ever-growing list of data records and maintains these records cryptographically [2].

The ledger is built using a linked list, or chain of blocks, where each block contains a certain number of transactions that were validated by the network in a given timespan [2]. 

Each block on the blockchain keeps information such as time, data, hash and previous hash.

The blocks form a chain with the hash information.The hash information of the blocks has been created according to certain rules.According to these rules, passwords created with hash functions for each block should be fixed length and these passwords must be unique for each block.
 
The crypto-economic rulesets of the blockchain protocol (consensus layer) regulate the behavioral rulesets and incentive mechanism of all stakeholders in the network [2].
## ****2.BLOCKCHAIN NETWORK****
Architectures developed using P2P(peer to peer) networks and block chains contribute to cyber security.

****1)**** A blockchain transactions starts by accepting to send data to one side. These data could be anything. But because the point of a blockchain is to create a permanent, verifiable record of exchange, the data usually represent some valuable asset. Common examples: units of a cryptocurrency or other financial tool; contracts, deeds or records of ownership.

****2)**** The transaction is broadcast for verification to a peer to peer network of computers operating the blockchain. Every node on the network is furnished with a process for verifying whether the transaction is valid or not. (In a Bitcoin transaction, for example, the network would verify whether those paying actually have the amount of Bitcoins they say they do.) Once the network has reached a consensus, algorithms package up the validated transaction with other recent transactions into a block.

****3)**** Software creates a “fingerprint” for the new block by hashing the data inside it, together with two other pieces of information: the fingerprint of the preceding block and a random number called a nonce.   
                                                     
****4)**** Specific nodes called miners begin competing with one another for the right to add the new block to the blockchain. Their computers perform a tedious set of hash based calculations over and over again by trial and error, hoping to generate a solution that satisfies an arbitrary rule defined by the network. (On the Bitcoin blockchain, the miners are searching for solutions—or “hash values”—that have a particular number of zeros at the beginning.) Whoever is first to complete this proof of work process and find the matching solution successfully “mines” that block, earning a financial reward.

****5)**** The validated block is added to the blockchain with a digital fingerprint that also mathematically encodes the validated fingerprints of every block preceding it. These nested fingerprints make the blockchain increasingly secure with every new block that gets added because altering a single bit of information anywhere in the blockchain would drastically change not only the fingerprint of that particular block but every subsequent one in the chain as well.
## ****3. BLOCKCHAIN CONSENSUS ALGORITHMS****
The blockchain consensus algorithms are speed, applications, and potential. These algorithms identify issues such as network security and environmental friendliness.
In distributed architecture, they must provide a consensus between the blocks on each node to be the same. Proof of Work (PoW) and Proof of Stake (PoS) approaches are commonly used to provide consensus. 
### POW(Proof of Work ):
Bitcoin and Ethereum use proof-of-work (PoW) consensus algorithm. PoW is primarily a protocol to block cyber attacks on the network. Usually used for comprehensive mining operations.Pow, a consensus algorithm is used to access the same consensus.
The solution to the problem in Pow is easy to confirm but difficult to solve.
In the case of pow algorithms, it is necessary to solve the problems of miners to add blocks to the chain. The problem is first to add the unblocking block to the chain. Significant detail, processing power and number of miners in the Pow algorithm. In theory, this algorithm becomes safer as processor power and number of miners increase. To increase the potential in Proof of Work, mining is required. We can increase the number of devices we are mining, or we need to replace those devices with high performance devices.
### POS(Proof of Stake):
Proof of Stake is the crypto money infrastructure algorithm. Pos is fast and efficient.
PoS coins are produced at the beginning of the system and are sent to the wallets at certain intervals according to the investment made. In our pos electronic wallet we only need to keep the money. Pos is a way of accessing the distributed consensus. It makes less computations in pos studies, so it is less laborious and low cost. With pos, miners can control some of their money by placing them on the process block. If the cost of the coin you buy from the Proof Of Stake system goes down too much, your earnings rate will be reduced.
##**** 4. SIMULATION SYSTEMS****
A simulation is to model and simulate the operation of a real process or system within a certain period of time. It is an animation that allows us to fully see the process in real life without risking our current performance. Simulation enables the generation of the artificial history of a system. It leads to the making of inferences by utilizing the produced system.Today, the behavior of a developing and developing system is developed by developing a simulation model.This model makes a number of assumptions about the operation of the system.

Simulation is a unique approach to making confident, evidence-based decisions that will increase the efficiency and profitability of a product. So how does the simulation work ? Simulation is an effective technique to simulate an existing or proposed system (process). The simulating software allows us to create a visual representation of our process, similar to the flowchart. The activities and resources we add tell the simulation to imitate real life behavior. 

So what can we simulate? Their simulations are often used to experiment in real life. The greatest benefit is to simulate any complex or costly process. These may include ambiguous, complex interactions, or product variants with random variability. Using simulation, we can quickly test our ideas about the product.

The application and design of the simulators is as complex as the simulated program. It has been a concerted effort to implement the latest developments in order to eliminate the increasing complexity. These efforts have led to simulators that are easy to maintain and develop. 

The most important paradigm that is currently used to implement simulators is the generation-oriented paradigms. While we are building Blockchain Consensus Simulator, we are one of the object oriented paradigms.

### ****1.ADVANTAGES OF SIMULATION****
Simulators have many advantages.If we take a look at these advantages, the systems we simulate most provide practical feedback to users. These simulated systems enable us to obtain information about the product and to determine the accuracy and efficiency. One of the main advantages of simulators is that they can provide practical feedback to users when designing real-world systems. Simulators are frequently used in teaching or demonstrating concepts. And this is seen as another effective benefit of simulators. Simulated systems dynamically display their behavior and relationships. Thus, the system is explained to the user in a meaningful way.

If we briefly summarize the main advantages of the simulation; Provides a virtual environment without building a system. The system helps users to find their behavior.

### ****2.DISADVANTAGES OF SIMULATION****

When designing a simulation, measuring how a system affects other system can be expensive to build the model. To be able to simulate a system, all factors on the system must know. Without this information, we cannot create a simulation. Another disadvantage is that the results of some simulations can be complex and difficult to interpret.

### ****3.CLASSIFICATION OF SIMULATION SYSTEMS****

****Discrete System:****  The state variables of the system change at any time of time and take discrete values.

****Continuous System:**** The state variables of the system continuously change over time.

### ****4. SIMULATION MODELS****

- Static or dynamic, (by time)
- Deterministic or stochastic, (According to Variable type)
- Discrete or continuous (depending on state variables)
can be grouped into three main groups.

****4.1 Static Simulation Model;****
- Represents the system at a specific moment.
 *  Dynamic Simulation Model:
- Modeling based on the operating time of the system (during an interval or the entire runtime).

****4.2 Deterministic Simulation Model;****
-  It is a random variable simulation model.
- There is an OUTPUT set for the INPUT set given in these models.
 *  The Stochastic Simulation Model;
-  A simulation model with one or more random variables.
- The output obtained using the stochastic simulation model is random and an estimate of the characteristics of the model.
- In the stochastic simulation model of the bank, the time interval and service times are random.

****4.3 Discrete and Continuous Simulation Model;****
- These models can be defined similar to the definitions of discrete and continuous systems.
- In discrete systems, state variables change at any time of time and take intermittent values.
- In continuous systems, state variables vary over time and receive continuous values.

A discrete simulation model is not always used to simulate a discrete system.
The decision to use a discrete or continuous model for a particular system depends on the purpose of the study.

### ****5. STEPS OF SIMULATION OPERATION****

****1. Description of the Problem and Work Plan:****
- Simulation study, the purpose of the study and clear definition of the problem is made.
- Criteria are determined to evaluate the alternative system designs and the effectiveness of these alternatives.
- Plans are made in terms of work, cost, desired time at each stage and personnel to work.

****2. Data Collection and Model Definition:****
- Information and data are collected from the system.
- This data is used for the probability distributions for the variables used in the model.
- System performance measurement data should be collected.
- The installed model must have sufficient detail to identify the system.

****3. Is it valid ? :****
- It is important for the model installer to work with people who are familiar with the operation of the system at the stage of setting up the model.
- At the same time, the model founder must be in contact with the decision maker.
- This is important to ensure the validity of the model and to increase the reliability of the decision maker to the model.
- In addition, the adequacy of the probability distributions for the production of input random variables must be tested using compliance-goodness tests.

****4. Computer Program and Verification:****
- The program of the installed model is coded using a general purpose language or one of the simulation languages.
- The program is tested using a variety of methods that work correctly.

****5. Pilot Test of the Program:****
- The trials of the verified program are used for the validity test in Step 6.

****6. Is it valid ? :****
- Pilot experiments can be used to test the sensitivity of the output of the model in minor changes in an input parameter.
- If the change in the model's output is too much, a better estimate of the input parameter should be obtained.
- The results obtained by the pilot experiments are compared with the data collected from the real system and the statistical methods.
- If the result is good, it can be said that this model accurately reflects the simulated system. If not, necessary arrangements should be made on the model.

****7. Experiment Design:****
- After the model is established, the alternative scenarios whose performances will be monitored are determined in detail. The number of experiments, model run time, number of repetitions of the experiment should be determined.

****8. Experiments:****
- Experimenting in accordance with the experimental design.

****9. Output Analysis:****
- Outputs from the experiments performed in step 8 are analyzed by statistical techniques. Objectives in output analysis;
- Create a confidence interval of the performance measure for a system
- Identify the alternative system for multiple systems with the best performance measure.

****10. Reports, Results:****
- Submission of the collected information and the conclusions reached to the decision-maker after the model study and its results are obtained.
***
# ****CONCLUSION****

In this CENG 407 project, we talk about the blockchain consensus simulator. Based on the preliminary findings within this Literature review , our aim is to model and simulate Blockchain to work within a certain time period of a real process or system. Blockchain is a shared, trusted, public ledger of transactions, that everyone can inspect but which no single user controls.Blockchain, also known as the distributed book, is used in many different fields such as banking, real estate and education. A blockchain consensus mechanism is a fault-tolerant mechanism that is used in computer and blockchain systems to achieve the necessary agreement on a single data value or a single state of the network among distributed processes or multi-agent systems. We have examined the most popular consensus mechanisms POW and POS algorithms and we find out that none of them is absolutely perfect but they each have their strengths.That’s why algorithms are being continuously updated and complemented. Sometimes the approaches from even different consensuses mix together forming hybrids. 
***
# ****REFERENCES****

[1] M. S. Paul, “Hyperledger - Chapter 1 | Blockchain Foundation – The Startup – Medium,” Medium, 23-Apr-2018. [Online]. Available: https://medium.com/swlh/hyperledger-chapter-1-foundation-7ad5bd94d452. [Accessed: 08-Nov-2018].

[2] Ethos, “What is Ethereum ETH? What is the Ethereum Blockchain?,” Ethos, 24-Oct-2018. [Online]. Available: https://www.ethos.io/what-is-ethereum/. [Accessed: 30-Oct-2018].

[3] N. Acheson, “What is bitcoin?,” CoinDesk, 29-Jan-2018. [Online]. Available: https://www.coindesk.com/information/what-is-bitcoin/. [Accessed: 30-Oct-2018].


*****
