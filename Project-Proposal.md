Welcome to the Debate-Chatbot wiki! Here you will find information about our project. 

# OUR MISSION
Our team’s objective is to build an AI-powered system which encourages learning about
opinions which differ from your own. The system is a mix of a chatbot a user can debate with, an
interactive real-time generated diagram which highlights takeaways from a live discussion, and
a recommendation system which generates topics that a user may be willing to learn more
about which align with their interests.
   
# BUSINESS PROBLEM:
The technological age has forevermore changed society through its ability to connect and disconnect people. This becomes especially obvious through watching how modern media has the ability to polarize a population by omitting some pieces of information while emphasizing others. 
Today’s world is filled with information and misinformation alike. This can make it difficult for someone to properly inform themselves on an issue that intrigues them. 

A significant portion of human interaction happens through comment replies and threads thanks to the widespread usage of social media, and this format of “conversation” differs greatly from how people interact beyond a screen. This comment-replies-to-comment method of sharing information through online “debates” impacts how people perceive and digest information. 

The aforementioned change in how people may interact with those that have opinions which differ from their own can make a person less inclined to sit with new ideas and facts. 
People that want to learn how to navigate ideas which are different from their own may not have the ability to join a debate team or meet up with peers just to have discussions and share ideas. 

# WHAT WE WANT TO BUILD:

Sophisticated debate simulator that allows a user to learn about ideas which differ from their own through the presentation of different arguments, facts, and fallacies.

Interactive chatbot that can remember its conversations with a user and keep track of what the user is trying to explore. 

Education tool appropriate for anyone that wants to understand a perspective different from their own. 

# PROPOSED TOOLS AND LIBRARIES:
## LLMs
GPT: GPT is a viable LLM to use for our chatbot because it has a streak of generating coherent and engaging responses. It's an excellent conversationalist because it is very versatile and feels human-like to speak to.

LaMDA: LaMDA is an LLM that is specifically tailored for dialogue and conversation. This specification makes it an awesome candidate for our chatbot because it has to maintain natural and flowing conversations over extended interactions. In all cases we would have to work around the memory issue chatbots have in order to keep the debate consistent, but based on what we have found so far perhaps LaMDA could be the best candidate for the short-term memory management. 

BERT:BERT for chatbots excels in conversation contextualization, especially for answering specific questions and understanding the nuances a philosophical debate may pose.
Although it isn’t an LLM, Langchain can be used to manage the memory management problem that a lengthy conversation may pose. 

Overall, as a team we aren’t dead set on using a particular LLM (of course, even these bullet points do not represent an exhaustive list of candidates/options to look into). We are very open to experimenting with different LLMs in order to determine which one best suits our chatbot’s specific needs. 

## User Interface

D3.js: An awesome Javascript library that can produce visualizations which are directly tied to the conversation the user is having with the debate chatbot. The visual representation of the debate could be a summary of text, a web that ties arguments together, or other tools which can further engage a user and help them deconstruct what happens during a discussion in order to better understand the nature of the debate happening in real time. 

React Framework: Used to build a responsive website in Javascript. It is a super popular and versatile framework with heavy industry usage, so being able to implement React for our tool would also be great experience for potential web development projects in the future. (Also, we have an entire class dedicated to learning React this semester.) 

## LIBRARIES (in Python)

Pytorch: Pytorch has an intuitive API and simple interface that is very user-friendly. It also offers performance similar to TensorFlow without its nuanced complexities. Since it is entirely coded in python, it is easy to implement debugging tools which are very important throughout the entire software lifecycle. 

spaCy: Can be used for text parsing/processing in order to analyze user input and extract understanding in order to build counterarguments and stay on topic. 

Chatterbot: Although it is typically used for automated responses based on a user input it can also be trained for contextual awareness, thereby providing a natural flow of conversation during a session with a user. 

NLTK: This python library is very widely used for NLP and semantic analysis. Since it is so popular and versatile, there are many online resources and tutorials available for navigating this library’s functionalities, and these will be especially helpful considering how new we are to this AI world as developers. 


# DELIVERABLES:
## Chatbot Essentials

Develop a basic front-end interface that is straightforward and easy to use.

Implement a robust debate-generating AI model capable of engaging in meaningful and coherent conversations.

Ensure the chatbot has a solid foundation in understanding various topics and can present arguments logically.

## Improvement on AI & UI Development

Continuously refine the AI algorithms to enhance performance, aiming for the chatbot to be a practical tool for users.

Design and develop a user interface that is modern, clean, and simplistic, ensuring it is accessible and user-friendly to a diverse audience.

Focus on creating an intuitive experience that accommodates both novice and advanced users.

## Side-bar Breakdown

Create a sidebar feature in the UI that effectively displays the relationships between different arguments and syllogisms.

This sidebar should help users visualize and understand the structure of debates and the logical flow of conversations.

The design should be intuitive, allowing for easy navigation through complex argument trees or networks.

