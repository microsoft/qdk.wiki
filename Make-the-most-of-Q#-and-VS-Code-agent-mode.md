The QDK VS Code Extension works great with [agent mode in VS Code](https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode). Agent mode is an AI-assisted coding experience, powered by GitHub Copilot, that has powerful capabilities for writing code and performing a variety of other development tasks.

Agent mode works great out of the box, but we can optimize it to work even better with Q# and Azure Quantum. Here are some tips for a seamless experience:

1. [Update your `copilot-instructions.md` file](#tip-1-update-your-copilot-instructionsmd-file)
2. [Use the Azure Quantum tools](#tip-2-use-the-azure-quantum-tools)
3. [Try different models](#tip-3-try-different-models)

## Tip 1: Update your `copilot-instructions.md` file

**Add Copilot instructions to your workspace by invoking the command "Q#: Update Copilot instructions file for Q#".**

GitHub Copilot looks for a file called `.github/copilot-instructions.md` in your workspace. These files provide custom instructions, written in natural language, to customize Copilot for your workspace and development flow. Luckily, when it comes to working with Q#, you don't need to write your own instructions - the QDK includes a prepared set of instructions for Copilot, that include best practices for Q# and Azure Quantum.

Add these instructions to your workspace by opening the command palette (ctrl+shift+p or cmd+shift+p) and choosing "Q#: Update Copilot instructions file for Q#".

![image](https://github.com/user-attachments/assets/febb1471-bf02-49be-8869-ef8044558f7e)

You will see a confirmation prompt before your workspace gets updated with a new file under `.github/copilot-instructions.md`.

![image](https://github.com/user-attachments/assets/b33790cb-382a-4dc3-8ece-227ec3ddfcb6)

Since Copilot instructions are workspace-specific, remember to do this for every new folder you open in VS Code.

## Tip 2: Use the Azure Quantum tools

**Make sure Azure Quantum tools are enabled in the agent mode tools shown at the bottom of the chat input box.**

What makes agent mode so powerful is its ability to call specialized [tools](https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode#_agent-mode-tools) that perform specific development tasks.

The QDK extension includes a set of tools to allow working with your Azure Quantum workspace. You can connect to your workspace, submit jobs, see their status and results, etc.

Make sure these tools are enabled by clicking the Tools icon at the bottom of the chat input box.

![image](https://github.com/user-attachments/assets/000824ad-f24a-4734-bc53-52ecee1c2aeb)

This will bring up a list showing all the enabled tools - you'll want to make sure that all the tools under "Azure Quantum Development Kit (QDK)" are enabled.

![image](https://github.com/user-attachments/assets/2e024cc4-d109-46ab-88b2-684a0cbf8667)

## Tip 3: Try different models

**Choose a model that works best for for your workflow, such as Claude 3.7 Sonnet for Q# development.**

Copilot will let you use different [language models](https://code.visualstudio.com/docs/copilot/language-models). Different models have different strengths, so it's worth exploring how they perform at the specific tasks you want to do. Take a look at the selections in the drop down at the bottom of the chat input box.

![image](https://github.com/user-attachments/assets/bc4f3adf-04b2-4a91-b52f-76bfb8f28273)

At the time of writing, we've been impressed with Claude 3.7 Sonnet's ability to write and understand Q# code, and to integrate with the Azure Quantum tools - but models change quickly, so do experiment!

## That's it!

You're all set up to explore quantum computing, Q# and Azure Quantum.

For starters, here are a few prompts you can throw at it - but go ahead and challenge agent mode with your own specific requests and advanced scenarios!

> Submit this Q# program to Azure Quantum.

> Add tests for this Q# code.

> Show me my recent jobs on Azure Quantum.

> Hey, I've been meaning to learn a bit about quantum computing but I have no clue where to even start. Can you just help me write a very simple program, understand it, and maybe even run it on a real quantum computer?