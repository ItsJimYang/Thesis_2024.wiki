# This page for documenting the progress on the development of the thesis project

## Meeting 1: 2023/09/13
### Meeting Notes
- The idea of the thesis project is to use the existing UI but develop a new structure that guides GPT-4 bot to better perform MI to help people quit smoking.
- Mentioned some key ideas regarding MI (sustain talk vs change talk)
- Understood the goal of the project (Help ambivalent smokers think about quitting smoking)
- Introduced some basic cloud computing terms (Function as a service, Kubernetes, and Docker)
- Added access to GitHub repo for front-end of the chatbot

### Objectives before next meeting
- Read the published paper throughly with notes (metrics, interface, and key ideas)
- Understand how to measure the result (metric)
- Finish the MI course
- Have a basic understanding of the cloud computing ideas
- Check out the UI of the chatbot

## Meeting 2: 2023/09/27
### Meeting Notes
- Discussed and drawn a sketch the abstract of the system architecture to be implemented
- Discussed technical goals of the project
- New jargon
  - Watcher: function responsible for limit the chat within the scope of smoking therapy
  - Guider: function responsible for guiding gpt-4 model to produce better MI output
- Discussed thesis proposal and broke down the components of the proposal 
  - Goal, Objective ... 

### Objectives before next meeting
- Finish thesis proposal 
- Complete a diagram of the system going to be implemented 
- Try to clone the front end to local drive and run it
- <img width="994" alt="Screenshot 2023-10-10 at 10 17 14 PM" src="https://github.com/ItsJimYang/Thesis_2024/assets/56877667/2f8eda15-2d35-4b76-81aa-bbbe08c11ef4">

## Meeting 3: 2023/10/11
### Meeting Notes
- Went over the thesis proposal, and corrected some use of terminologies
- Talked through the general implementation of the first version of chatbot that only uses GPT-4 
  - Two stage state machine (first to start convo, second to end convo)
  - Use frontend to store convo into database in the end
  - Need to create a variable to store context for GPT-4
- Created AWS account, frontend, and backend   

### Objectives before next meeting
- Set up frontend and backend
- Understand the code for the implementation steps 

## Meeting 4: 2023/11/08
### Meeting Notes
- Went over graduate school informations 
- Invited to reading group
- Updated progress on MI-Bot
  - Fixing backend bugs
  - Learning to use AWS

### Objectives before next meeting
- Set up frontend and backend
- Make existing GPT4_Reflection branch work with backend and frontend connected.

## Meeting 8: 2024/01/17
### Meeting Notes
- Went over progress update assignment.
- Took notes on the literature review suggestions


### Objectives before next meeting
- Finish implementing free-flow gpt-4 on the chatbot.

## Meeting 9: 2024/01/31
### Meeting Notes
- Displayed the basic implementation of GPT-4 version of the MIBot. 
- Discussed the future steps for the next meeting
   - Record conversation sessions
   - Generate a metric
   - Improve prompting
   - Test out the new GPT-4 Bot after the prompting and evaluate the performance of the chatbot


### Objectives before next meeting
- Complete the future steps listed in meeting notes


## Meeting 9: 2024/02/28
### Meeting Notes
- Updated progress 
 - fixed bug
 - Described implementation of guide and watcher
- Briefly mentioned the presentation 


### Objectives before next meeting
- Generate Slide
- Come up with evaluation metrics / datas

## Meeting 9: 2024/03/13
### Meeting Notes
- Updae


### Objectives before next meeting
- Implement Guide
  - One GPT to detect if the chatbot response is M.I consistent
  - One GPT to generate suggestion for the chatbot to generate a M.I consistent response if the original output is non M.I consistent  
- Implement Watcher
  - One GPT to check if the user input has went off-topic
- Develop evaluation metric 
- Experiment on the GPT chatbot with the Guide and Watcher
