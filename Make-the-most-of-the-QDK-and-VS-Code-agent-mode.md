The Quantum Development Kit VS Code Extension works great with [agent mode in VS Code](https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode). Agent mode is an AI-assisted coding experience, powered by GitHub Copilot, that has powerful capabilities for writing code and performing a variety of other development tasks.

Agent mode works great out of the box, but we can optimize it to work even better with the QDK and Azure Quantum. Here are some tips for a seamless experience:

1. [Add Copilot instructions for Q# and OpenQASM](#tip-1-add-copilot-instructions-for-q-and-openqasm)
2. [Use the QDK tools](#tip-2-use-the-qdk-tools)
3. [Try different models](#tip-3-try-different-models)

## Tip 1: Add Copilot instructions for Q# and OpenQASM

**Add Copilot instructions to your workspace by invoking the command "QDK: Add Copilot instructions file for Q# and OpenQASM".**

GitHub Copilot can be configured to look for [instruction files](https://code.visualstudio.com/docs/copilot/copilot-customization#_instruction-files). These files provide instructions to customize Copilot for your development flow. Luckily, when it comes to working with the QDK, you don't need to write your own instructions - the QDK includes a prepared set of instructions for Copilot, that include best practices for Q#, OpenQASM and Azure Quantum.

When you first install the extension, you will see a prompt to add these instructions to your settings. 

<img width="465" height="163" alt="image" src="https://github.com/user-attachments/assets/27400727-4bbf-4199-98d1-e07b47be0cc5" />

You can also manually add the instructions at any time by opening the command palette (ctrl+shift+p or cmd+shift+p) and choosing "QDK: Add Copilot instructions file for Q# and OpenQASM".

<img width="612" height="73" alt="image" src="https://github.com/user-attachments/assets/a9393472-77f0-4fad-a2d3-8435e0879d1e" />

You will see a confirmation prompt before your user configuration gets updated. 

<img width="269" height="365" alt="image" src="https://github.com/user-attachments/assets/c7380a50-2a1c-485e-a683-4719d1422c95" />

Now, whenever you use GitHub Copilot Chat to work in Q# and OpenQASM files, these instructions will be added to your context. You can always manually configure this setting in `chat.instructionsFilesLocations`.

In the following screenshot, you can see that a Q# file is in the current context.

## Tip 2: Use the QDK tools

**Make sure Azure Quantum Development Kit (QDK) tools are enabled in the agent mode tools shown at the bottom of the chat input box.**

What makes agent mode so powerful is its ability to call specialized [tools](https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode#_agent-mode-tools) that perform specific development tasks.

The QDK extension includes a set of tools to allow working with Q# and Azure Quantum. You can simulate Q#, show circuit diagrams, and perform resource estimation directly from the Copilot chat view. You can also connect to your Azure Quantum workspace, submit jobs, see their status and results, etc.

Make sure these tools are enabled by clicking the Tools icon at the bottom of the chat input box.

![image](https://github.com/user-attachments/assets/d2d501b0-29b3-46c8-aaa9-4246b326a5ff)

This will bring up a list showing all the enabled tools - you'll want to make sure that all the tools under "Azure Quantum Development Kit (QDK)" are enabled.

![image](https://github.com/user-attachments/assets/e7f147d9-7c89-464e-bd28-eb2408a1491e)

## Tip 3: Try different models

**Choose a model that works best for your workflow, such as Claude 3.7 Sonnet for Q# development.**

Copilot will let you use different [language models](https://code.visualstudio.com/docs/copilot/language-models). Different models have different strengths, so it's worth exploring how they perform at the specific tasks you want to do. Take a look at the selections in the drop down at the bottom of the chat input box.

![image](https://github.com/user-attachments/assets/bc4f3adf-04b2-4a91-b52f-76bfb8f28273)

At the time of writing, we've been impressed with Claude 3.7 Sonnet's ability to write and understand Q# code, and to integrate with the Azure Quantum tools - but models change quickly, so do experiment!

## That's it!

You're all set up to explore quantum computing, Q#, OpenQASM and Azure Quantum.

For starters, here are a few prompts you can throw at it - but go ahead and challenge agent mode with your own specific requests and advanced scenarios!

> Simulate this program for 1000 shots and show me a histogram.

> Submit this Q# program to Azure Quantum.

> Add tests for this Q# code.

> Show me my recent jobs on Azure Quantum.

> Hey, I've been meaning to learn a bit about quantum computing but I have no clue where to even start. Can you just help me write a very simple program, understand it, and maybe even run it on a real quantum computer?