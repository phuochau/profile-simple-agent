# PROFILE SIMPLE AGENT
This is a simple demo for Profile Agent which will read my Linkedin information and answer any your questions about me.

## DEMO
[https://huggingface.co/spaces/hauvo/hau-vo-chatbot-nodejs](https://huggingface.co/spaces/hauvo/hau-vo-chatbot-nodejs)

![Demo](screenshot.png "Demo")

## HOW IT WORKS
- The agent reads my LinkedIn profile in pdf (/me/linkedin.pdf) and short summary (/me/summary.txt) and answer the user via a chat interface.
- We call OpenAI Chat completion to communicate with the user.
- Communicate between frontend and backend via websocket.
