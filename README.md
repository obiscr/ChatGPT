# ChatGPT

[ChatGPT](https://chat.openai.com/chat) is a language model trained
by OpenAI and can be used for a variety of tasks, including dialogue
and text generation. ChatGPT is a neural network-based model that is
trained on large amounts of human language data and is able to generate
natural language text that is meaningful in a given context. The model
can be used for many applications, such as natural language processing
(NLP) and dialogue systems.

[简体中文](https://github.com/obiscr/ChatGPT/blob/main/README_CN.md) | 
[English](https://github.com/obiscr/ChatGPT/blob/main/README.md)
<br/>

# About this project

This project is a plugin that supports ChatGPT running on JetBrains series IDE.

# What's new

## ⌥(Alt) D in editor to switch to diff mode

![cmdd](https://github.com/user-attachments/assets/2893feb2-bbef-451d-8c93-571b47839cb7)

## ⌥⏎（Alt Enter）to quick fix errors

![quick-fix](https://github.com/user-attachments/assets/c15cc39d-7f99-4a24-b34f-35b1c793a65d)

## Explain & fix runtime errors

![explain-and-fix-exceptions](https://github.com/user-attachments/assets/0a0ee912-283c-4cb5-8d2c-fcdef793a2f0)

## Ask with codebase

![ask-codebase](https://github.com/user-attachments/assets/8d65b288-30c5-4701-8be3-1497b08b3916)

## Type `@` to include specific files

![at-file-system](https://github.com/user-attachments/assets/8942eaef-530e-4d26-8f68-6869c9366ccc)

# Installation

- Install using the IDE's built-in plugin system:

  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "ChatGPT"</kbd> >
  <kbd>Install Plugin</kbd>

# Which tab should you use?

The ChatGPT tool window has three tabs — ChatGPT, GPT-3.5-Turbo and Online ChatGPT
(`MyToolWindowFactory`) — and they differ in how you authenticate (asked for in #248):

- **ChatGPT**: authenticates with the `accessToken` of your logged-in chat.openai.com
  web account (Settings > Tools > OpenAI > ChatGPT, then the "Get Token" flow) and
  keeps the conversation history in the IDE via `ConversationManager`. Choose this if
  you have a ChatGPT web account (email/password login).
- **GPT-3.5-Turbo**: authenticates with the `apiKey` of your OpenAI platform account
  (Settings > Tools > OpenAI > GPT 3.5 Turbo) and posts to the official OpenAI API
  endpoint `https://api.openai.com/v1/chat/completions`; no web login is involved.
  This tab is defined by that access type, not by a model version: the plain request
  defaults to `gpt-3.5-turbo`, and the settings page offers a model combo box
  (`gpt35Model`) used for the context-enabled request.
- **Online ChatGPT**: opens the real chat.openai.com page inside the IDE (embedded
  JCEF browser). You sign in on the embedded web page itself; no access token or API
  key is configured here. It requires an IDE whose JVM supports JCEF.

# Getting Started

Please see the document: [https://chatgpt.gold/getting-started/](https://chatgpt.gold/getting-started/)

# License

This project uses the "GNU General Public License Agreement V2". and additional restrictions: it is forbidden to use the code of this project to build other plug-in products of JetBrains Marketplace. Offenders will be punished.

# Disclaimers

This is not an official OpenAI product, and I am not responsible for any damage caused by the use of this plugin.
