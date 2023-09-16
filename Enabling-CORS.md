# Enabling CORS requests for Azure Quantum storage

The job data for Azure Quantum is stored in Azure Blob Storage. In order to be able to create jobs and read job results from
a browser environment that sends CORS requests (such as VS Code), you will need to enable CORS requests on the storage account
for the workspace, as this is not enabled by default. To do this, follow the 3 steps below.

1. Go to [your Quantum Workspaces in the Azure Portal](https://ms.portal.azure.com/#browse/Microsoft.Quantum%2FWorkspaces). Browse to the workspace you want to add. Towards the top right you should see a link to the storage account similar to the below:

<img width="372" alt="image" src="https://user-images.githubusercontent.com/993909/261116998-82af4640-9212-47bf-a428-8d027fb48569.png">

2. Click the link to navigate to it. Scroll down on the left and navigate to the CORS settings:

<img width="275" alt="image" src="https://user-images.githubusercontent.com/993909/261117292-34fb220c-323c-47f9-9062-5abb2b7c2790.png">

3. Update the CORS settings to allow all domains (`*`), `GET` and `PUT` requests, and `x-ms-*` headers. It should look like the below.

<img width="922" alt="image" src="https://user-images.githubusercontent.com/993909/261116795-3705421f-3be1-4624-99c1-e4fdad27d31e.png">

Save the settings, and you're good to go!