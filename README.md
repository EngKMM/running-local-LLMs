<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Run Ollama On Your Own Machine

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-ollama-setup)

**Author:** Kareem Gohary  
**Email:** karimgohary.gohary@gmail.com

---

![Image](http://learn.nextwork.org/confident_white_wise_huckleberry/uploads/ai-ollama-setup_n1p5r9t3)

---

## Introducing Today's Project!

In this project, I'm going to be running a local Ollama AI model on a 2012 sony VAIO running Ubuntu, This will help me better understand how to launch AI models on limited hardware and I'm interested in this because I'm interested in learning how to deploy AI models with maximum efficiency without wasting resources.

### Key tools and concepts

The key tools I used include Ollama, and ZSH Terminal Key concepts I learnt include how to run AI models locally, system prompts for models to act according to instructions and produce more satisfying results even with a lesser number of parameters.

### Challenges and wins

This project took me approximately one hour. The most challenging part was the constraint required in order not to run a huge 70b parameter model and melt my CPU

---

## Installing Ollama for Local AI

In this step, I'm going to be installing Ollama on my machine.  Ollama is an open-source tool which streamlines the process of running AI models locally on your machine for more privacy and offline access.

![Image](http://learn.nextwork.org/confident_white_wise_huckleberry/uploads/ai-ollama-setup_h4n8k2m6)

### Verifying the installation

I verified Ollama is running by curling the local host at port 11434 where the Ollama local server listens. The response I saw was 'Ollama is running' printed on my terminal screen indicating that my Ollama instance is running.

---

## Pulling My First AI Model

In this step, I'm going to be downloading a model from the Ollama list for local use on my underpowered machine. The model I'm using is Qwen2.5:0.5b which is the lightest qwen model, just to test how our hardware will perform, and if there's any possibility of moving on to a stronger model.

![Image](http://learn.nextwork.org/confident_white_wise_huckleberry/uploads/ai-ollama-setup_b5c9d3f7)

### Understanding model sizes

I pulled the model using the 'Ollama pull' command. qwen2.5 is is a model developed by Alibaba. We chose it because it's free, lightweight, and great for testing the waters on our hardware. The 0.5b means that it has 0.5 billion parameters. Parameters are the patterns picked up during the model training

---

## Chatting with My Local AI

I chatted with my local AI by greeting it and asking what it can do. It responded that it can help me with a variety of tasks or answer questions. This is different from cloud AI like Chatgpt, Gemini, etc. Because this is running on my own machine's hardware without sending or receiving any data online, which means total privacy and freedom of usage.

![Image](http://learn.nextwork.org/confident_white_wise_huckleberry/uploads/ai-ollama-setup_n1p5r9t3)

---

## Exploring Local AI Limitations

In this step, I'm going to ask my Ollama what my name is. Local AI models can't know anything about you that you didn't explicitly 'tell' them through a RAG (Retrieval-Augmented Generation).

![Image](http://learn.nextwork.org/confident_white_wise_huckleberry/uploads/ai-ollama-setup_d8r4t6w1)

### Understanding RAG

The AI couldn't answer because I haven't established a RAG pipline for personal information  RAG gives a way for AI to access your own personal data.

---

## Creating a Custom AI Persona

In this project extension, I created a persona called L0K1. It behaves differently because it is instructed to explain cybersecurity concepts in a simple and easy way for beginners using analogies and encouraging the learners!

![Image](http://learn.nextwork.org/confident_white_wise_huckleberry/uploads/ai-ollama-setup_j3k7m2n8)

---

## Wrapping Up

I did this project today to learn how to utilize local LLMs for smaller tasks and conserve token usage and be more environmentally aware. Another skill I want to learn is how to build more complex and usable models for less than optimal hardware.

---

---
