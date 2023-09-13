# Submitting jobs to Azure Quantum

To submit to real quantum environments, or to use a specific vendor's simulator, you can submit your Q# file to Azure Quantum. Note that **only base-profile-compliant quantum programs can be submitted to Azure Quantum**. In the VS Code status bar, switch the QIR profile to Base before proceeding. 
<img height="40px" alt="image" src="https://github.com/microsoft/qsharp/assets/12157751/1dbba4bb-a592-4f33-bf4f-1c34f0f50ce9">

Follow the following steps to submit your base-profile-compliant Q# file to Azure Quantum:
1. Sign in to an Azure Quantum Workspace.
    1. From the VS Code Command Palette, run the "Q#: Add an Azure Quantum Workspace" command and follow the instructions provided.
2. Select a provider.
    1. Ensure you have a Q# file selected and open.
    2. Find the "Quantum Workspaces" section 
![image](https://github.com/microsoft/qsharp/assets/12157751/18bd7615-91eb-4bb9-92c5-f0de2341e2f4)

    3. Select the provider you want to submit to.
    4. Either click the ⏵︎ (Play) button to the right of the provider, or run the "Q#: Submit current Q# program" command from the Command Palette while a provider is selected.
