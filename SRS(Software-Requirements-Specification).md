***
# ****Software Requirements Specification****
* ****Canay TAŞAR (c1511057@student.cankaya.edu.tr)****

* ****Hanife Hazel GÜLLER (c1611669@student.cankaya.edu.tr)****

* ****M.Mustafa ERCAN (c1511020@student.cankaya.edu.tr)****

* ****Yağmur Ebrar ÖZYURT (c1611864@student.cankaya.edu.tr)****

***

# Table of Contents
## 1. Introduction
### 1.1 Purpose
### 1.2 Scope of Project
### 1.3 Glossary
### 1.4 Overview of Document
### 2.Overall Description
###  2.1 Product Perspective
###      2.1.1 Development Methodology
### 2.2 User Characteristic
###      2.2.1 User
###      2.2.2.Administrator
### 3.Requirements Specification
### 3.1 External Interface Requirements
###            3.1.1 User interfaces
###            3.1.2 Hardware interfaces
### 3.1.3 Software interfaces
### 3.1.4 Communications interfaces
###  3.2 Functional Requirements
### 3.2.1 Main Page Use Case
### 3.2.2 Login System Page Use Case
### 3.3 Performance Requirements
### 3.4 Software System Attributes
### 3.4.1 Portability
### 3.4.2 Performance
### 3.4.3 Usability
### 3.4.4 Adaptability
### 3.4.5 Scalability
### 3.5 Safety Requirement
### 4.References
### List of Figures
****Figure A Main Page Use Case****

****Figure B Login System Page Use Case****


# 1. INTRODUCTION 

## 1.1 Purpose 
The purpose of this document is to test the behavior of a blockchain consensus simulator consensus algorithm and observe the main blockchain and fork, we have developed a decentralized blockchain network, which makes it possible to generate and simulate the transmission of transaction orders.
This system can also be used to monitor the effects of blockchain based system applications.

## 1.2 Scope of Project
Nowadays, the software used for blockchain based systems is insufficient in many ways.For this reason, having an easy user interface has created the need for an application to modify the basic parameters to create a network and to observe the behavior of the consensus algorithm.
 
This project will benefit from the communication between block chains, it gives permit a reliable entry into the framework through a system. Then the user can access the process and enter the data to perform operations. during these operations, The PoW and PoS algorithms in the background control the security status, the network, and the transfer is completed safely. 

## 1.3 Glossary
### Term / Definition 
 
****Bitcoin:**** The first and most popular is the cryptocurrency

 
****Blockchain:**** Blockchain is a type of distributed ledger, comprised of unchangeable, digitally recorded data in packages called blocks.Each block is then ‘chained’ to the next block, using a cryptographic signature.

****Consensus Algorithm:**** A consensus algorithm ensures that the next block in a blockchain is the one and only version of the truth. It keeps powerful adversaries from derailing the system and successfully forking the chain.The most widespread form of consensus algorithm is Bitcoin’s Proof of Work and involves contributing power in the form of computing capacity measured as hash rate. The most common alternative to POW of Proof of Stake.

****Cryptography:**** Cryptography is the encryption and decryption of data.

****Ethereum:**** Ethereum is an open software platform based on blockchain technology that enables developers to write smart contracts and build and deploy decentralized applications.

****Hash function:**** A function that maps data of an arbitrary size.Used to create a “digital ID” or “digital thumbprint” of an input string.


****P2P(Peer to Peer):**** Denoting or relating to computer networks in which each computer can act as a server for the others, allowing shared access to files and peripherals without the need for a central server.


****Proof of Stake (POS):**** A consensus algorithm that chooses the owner of a new block based on the wealth they have or (Stake). There is not a block reward so the forgers take the transaction free.


****Proof of Work (POW):**** A consensus algorithm which requires a user to “mine” or solve a complex mathematical puzzle in order to verify a transaction. “Miners” are rewarded with Cryptocurrencies based on computational power.


## 1.4 Overview of Document
The second part of the document shows the functions of our system and the usage status of each function.Requirement Specification chapter is written for software developers and explained details of the functionality of the blockchain simulation system.
# 2. Over All Description
## 2.1 Product Perspective
The purpose of the blockchain consensus simulation is to simulate the operations on the block chain structure.
User is not authorized to change the system after logging in.The administrator is also responsible for the transfer manipulations in the system.
This project is a desktop application developed using java language.
### 2.1.1. Development Methodology
For developing the project, we have planned to use Scrum which is an agile software development methodology.
The Scrum method offers us a simple but flexible management phase, rather than specifying the steps that need to be followed in detail in the project when developing a project.[1]Particularly, it is possible to change this process while splinters are moving.
Scrum is also divided into sprints to complete the time required for the main work to be done.There are tasks for team members in the split.At the end of each splint, the necessary tests are carried out. This allows us to reduce the errors that may occur during the development of the software.For these reasons we decided to develop our project with Scrum which is an agile software development methodology..
We have created a Scrum Board to complete the tasks defined in the project.So that we have made the distribution of tasks and the need to complete the time we have divided the splints.After each period is completed, necessary tests are performed.
## 2.2 User Characteristic
### 2.2.1.****User****
### 2.2.1.1.
User must read and understand Turkish language due to simulation system  language is Turkish.
### 2.2.1.2.
User must know how to use a computer.

### 2.2.2.****Administrator****
### 2.2.2.1. 
Administrator must read and understand Turkish language due to simulation system  language is Turkish.
### 2.2.2.2. 
Administrator must be know simulation system structure and working principle.

# 3. Requirements Specification
## 3.1 External Interface Requirements
### 3.1.1. User interfaces
The user interface will be worked on Windows.
### 3.1.2. Hardware interfaces
The blockchain consensus simulation work with java language. So requires necessary drivers installed within the operating system in PC. 
### 3.1.3. Software interfaces
There are no external software interface requirements.
### 3.1.4. Communications interfaces
There are no external communications interface requirements.
## 3.2 Functional Requirements
### 3.2.1. Administrator Signing Control Page
****Use Case:****
* Administrator
* Session
* Process
* Network
* Pın verification
* IP Routing  
* PoS Algorithm
* PoW Algorithm
* Cryptology   
 
 ****Diagram:****

<img src="https://github.com/CankayaUniversity/ceng-407-408-Blockchain-Consensus-Simulator/blob/master/administrator%20use%20case%20diagram.PNG" width="600" height="350">


****Figure A Main Page Use Case Diagram****

****Brief Description:****

The Main Page Diagram (Figure A) The use case diagram showing the background operations. 
The administrator is signing in when logging in. The administrator is signing in when logging in. The Pin is controlled by the network. The Pin is controlled by IP Routing and logged in. At the session to be used in pow and pos algorithms and cryptology for security.

****Initial Step by Step Description:****

1. Administrator shall start system with session.
2. Administrator should access process.
3. The administrator can control algorithms and cryptography through the process.
4. The administrator can access network information in the session.
5. The truth of the IP routing is tested.
6. Pin validation via IP routing.
 
### 3.2.2. User Login System Page
****Use Case:****

* User
* Sign in
* Transaction
* Data
* Unsuitable Pin
* Sign out

****Diagram:****

<img src="https://github.com/CankayaUniversity/ceng-407-408-Blockchain-Consensus-Simulator/blob/master/user%20use%20case%20diagram.PNG" width="600" height="350">


***Figure B Main Login System Page Use Case Diagram***

****Brief Description:****

The User Login System Page Diagram (Figure B) User Login System Page of the application. User can access transaction when logged in. Then enters the data. If the user has entered an unsuitable pin, the sign out is output .

****Initial Step by Step Description:****
 
1. User shall start system with login.
2. User should access transaction.
3. The user must entered the an suitable pin.
4. If the user has entered an unsuitable pin, the sign out.

## 3.3 Performance Requirement
The simulation system should run smoothly without any delay.Therefore, the features of the user's computer affect the speed of the system.
1. GPU: 2.30 Ghz 

2. CPU: Intel i5-6200U / Intel Core or better

3. RAM: 4 GB or more

6. Operating system: Windows 7 , Windows 8.1 or later, Windows 10

## 3.4 Software System Attributes
### 3.4.1 Portability
Blockchain consensus simulator is designed for using Java Language.
This project system is running on all computers with windows operating system.
### 3.4.2 Performance
With the application developed in this project, using the tools in the system can quickly create the system and test the system it creates.
### 3.4.3 Usability
In this system, which has a simple interface, the user can see the results of the changes he made in the system as a message.
### 3.4.4 Adaptability
This system is no adaptability requirement.
### 3.4.5 Scalability
This system is no scalability requirement.
### 3.5 Safety Requirement
This system is no safety requirement.
# 4.References

[1]ACMSoftware.(2018).ScrumNedir?.[online]Availableat: http://www.acm-software.com/scrum/ [Accessed 23 Nov. 2018].

