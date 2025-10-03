# PROFILE SIMPLE AGENT
This is a simple demo from one of the demo in The Complete Agentic AI Engineering Course (2025) of Ed Donner (I recommend this course). In the course, the same demo was written in Python, so now I would like to develop in NodeJS.

## DEMO
[https://huggingface.co/spaces/hauvo/hau-vo-chatbot-nodejs](https://huggingface.co/spaces/hauvo/hau-vo-chatbot-nodejs)

![Demo](screenshot.png "Demo")

## HOW IT WORKS
- The agent reads my LinkedIn profile in pdf (/me/linkedin.pdf) and short summary (/me/summary.txt) and answer the user via a chat interface.
- We call OpenAI Chat completion to communicate with the user.
- Communicate between frontend and backend via websocket.