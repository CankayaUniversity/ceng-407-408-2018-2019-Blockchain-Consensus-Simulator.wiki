***
# ****Software Design Document****
* ****Canay TAŞAR (c1511057@student.cankaya.edu.tr)****

* ****Hanife Hazel GÜLLER (c1611669@student.cankaya.edu.tr)****

* ****M.Mustafa ERCAN (c1511020@student.cankaya.edu.tr)****

* ****Yağmur Ebrar ÖZYURT (c1611864@student.cankaya.edu.tr)****

***

### ****Table of Contents****

**1. INTRODUCTION** 

**1.1 Purpose**

**1.2 Scope**

**1.3 Glossary**

**1.4 Overview of Document** 
 
**1.5 Motivation**

**2. ARCHITECTURE DESIGN**

**2.1 Simulation Design Approach**

**2.1.1 Class Diagram** 

**2.1.2 Work Plan**

**2.2 Architecture Design of Simulation**

**2.2.1 Network Menu**

**2.2.2 Node Menu**

**2.2.3 Simulation Menu**

**2.3 Activity Diagram**

**3. USE CASE REALIZATIONS**

**3.1 Brief Description of Figure**

**3.1.1 GUI Design** 

**3.1.2 Pow Algorithm**

**3.1.3 Pos Algorithm**

**3.1.4 Add Node and Change Speed**

**3.1.5 Characteristic Mechanic Design** 

**4. REFERENCES**

**Appendix**

**Figure 1 Class Diagram**

**Figure 2 Work plan**

**Figure 3 Activity Diagram of Scenario Generator**

**Figure 4 Project Components of Blockchain**

# 1. INTRODUCTION

## 1.1   PURPOSE

The purpose of this document is to test the behavior of a blockchain consensus simulator consensus algorithm, to examine pow pos algorithms closely,  processing speeds and observe the main blockchain and fork, we have developed a decentralized blockchain network, which makes it possible to generate and simulate the transmission of transaction orders. This system can also be used to monitor the effects of blockchain based system applications.

In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.

## 1.2 SCOPE

Nowadays, the software used for blockchain based systems is insufficient in many ways.For this reason, having an easy user interface has created the need for an application to modify the basic parameters to create a network and to observe the behavior of the consensus algorithm.

With this project, we will simulate the blockchain consensus, the POW and POS algorithms used, and how the mining process takes place. We will use the Java language and GUI(Graphical User Interface) to simulate our simulation. The GUI is an interface for visual communication between the program and the user. The Java programming language uses AWT and Swing libraries for GUI. The swing library has all the tools you need to write portable applications that are easy to use. We plan to use the swing libraries for our project.

## 1.3 GLOSSARY
****Term/Definition:****

**BLOCK DIAGRAM :** The type of schema which the components in the system are displayed in blocks.

**SDD :** Software Design Document.

**UML DIAGRAM :** It is a modelling language which is used in Software Engineering.

**POW :** A proof of work is a piece of data which is difficult (costly, time-consuming) to produce but easy for others to verify and which satisfies certain requirements. Producing a proof of work can be a random process with low probability so that a lot of trial and error is required on average before a valid proof of work is generated.

**POS :** Proof of Stake is one of the commonly used consensus protocols within blockchain technology.

## 1.4 OVERVIEW OF DOCUMENT 

This document describes the software design we will use for blockchain consensus simulation. In the architectural design section, we showed the whole structure of the system and how it was installed.

## 1.5 MOTIVATION

We aim to simulate Bitcoin consensus as a group.While doing this project, we will use the Java language and GUI interface.We aim to design an easy-to-understand simulation using what we learned from Java programming.Thanks to this project we have developed, we will simulate how the consensus is formed, how the digging process is realized, and the work of the POW and POS algorithms


# 2. ARCHITECTURE DESIGN

## 2.1 Simulation Design Approach 
For developing the project, we have planned to use Scrum which is an agile software development methodology. The Scrum method offers us a simple but flexible management phase, rather than specifying the steps that need to be followed in detail in the project when developing a project.[1]Particularly, it is possible to change this process while splinters are moving. Scrum is also divided into sprints to complete the time required for the main work to be done.There are tasks for team members in the split.At the end of each splint, the necessary tests are carried out. This allows us to reduce the errors that may occur during the development of the software.For these reasons we decided to develop our project with Scrum which is an agile software development methodology.. We have created a Scrum Board to complete the tasks defined in the project.So that we have made the distribution of tasks and the need to complete the time we have divided the splints.After each period is completed, necessary tests are performed.
Considering all these steps, Scrum was chosen as the most suitable methodology for the project.

### 2.1.1. Class Diagram

<img src="https://github.com/CankayaUniversity/ceng-407-408-Blockchain-Consensus-Simulator/blob/master/class.PNG" width="500" height="400">

****Figure 1. Class Diagram****

### 2.1.2. Work Plan 
<img src="https://github.com/CankayaUniversity/ceng-407-408-Blockchain-Consensus-Simulator/blob/master/Untitled%20Diagram.png" width="400" height="200">

**Figure 2. Work Plan**

Figure 2 shows the work plan. Tasks to be performed are divided into weeks. Each stage has completed the tasks of team members as well as individually.


## 2.2. Architecture Design of Simulation 
### 2.2.1  Network Menu

**Summary:**  This system is used by user. The user can create random network , select pow or pos algorithm, add a new node, select node and delete network.

**Actor:** User

**Precondition:** User must run the program.

**Basic Sequence:**

1. The user can create a random network. To do this, it has to select one of the POW or POS algorithms.

2. The user can add node or edge to create a network.

3. The user can choose to make changes to the node.

4. The user has to choose which of the POW or POS algorithms to use on the network.

5. The user can delete the entire network.

**Exception:** None.

**Post Conditions:** None

**Priority:** High

### 2.2.2 Node Menu

**Summary:** This system is used by user.  The user can delete node, add transaction, change transaction fee, set transaction speed, change hash rate and change stake.

**Actor**: User

**Precondition:** User must create edge successfully.

**Basic Sequence:**

1. The user can delete the node.

2. The user can change the node's hashrate.

3. The user can add transaction. To do this, you must enter transaction fee.

4. The user can delete the edge to which the node is attached.

5. The user must enter hashrate for the POW algorithm or stake for the POS algorithm.

6. The user must enter the fee range of the transactions.

7. The user can enter or change the production speed of transactions.

**Exception:** None

**Post Conditions:** None

**Priority:** Medium

**Basic Sequence:**

1. The user can forward simulation to 1 ms.

2. The user simulation can be reduced to 1 ms.

3. The user can play the simulation.

4. The user can stop the simulation.

**Exception:** None

**Post Conditions:** None

**Priority:** Medium


### 2.2.2 Simulation Menu

**Summary:** This system is used by user.  The user can see next step, previous step, play all and stop simulation.

**Actor:** User

**Precondition:** User must create system successfully.

## 2.3 Activity Diagram
<img src="https://github.com/CankayaUniversity/ceng-407-408-Blockchain-Consensus-Simulator/blob/master/Activity_diagram.PNG" width="600" height="400">

**Figure 3. Activity Diagram of Scenario Generator**
 
 Figure 3 shows how the scenario generation works as an activity diagram.

# 3. USE CASE REALIZATIONS 
<img src="https://github.com/CankayaUniversity/ceng-407-408-Blockchain-Consensus-Simulator/blob/master/flowchart.jpeg" width="500" height="300">

**Figure 4. Project Components of Blockchain**

## 3.1 Brief Description of Figure 

Components of the Blockchain Project are shown in the Figure 3 All designed systems of the simulation are displayed in the block diagram in the figure. There are five main components of the system which have their own sub-systems.   

### 3.1.1 GUI Design

GUI design is responsible for interaction between the users and the system. Users select the type of algorithm they want and proceeds to the process by using the algorithm. Users can add nodes and operate on nodes. Users can make changes to the system's speed.

### 3.1.2 PoW Algorithm

The user select pow algorithm .

### 3.1.3 PoS Algorithm

The user selects pos algorithm to use.

### 3.1.4 Add

User adds nodes and they are randomly generate.

### 3.1.5 Change speed

User can see the speed and change the speed
# 4. REFERENCES

[1]ACMSoftware.(2018).ScrumNedir?.[online]Availableat:http://www.acm-software.com/scrum/ [Accessed 23 Nov. 2018].


