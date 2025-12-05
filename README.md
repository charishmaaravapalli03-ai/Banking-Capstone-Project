# Banking-Capstone-Project

Day-1 Deliverable — Step-by-Step README
1. Created Storage Account (ADLS Gen2 Enabled)

2. Created Azure Function Project Locally (Event Grid Trigger)
Opened VS Code
Install extensions:
Azure Functions
Azure Storage
Python
Created new Function project:
Azure Functions → Python → Event Grid Trigger
Modify the generated Event Grid trigger to:
Log event
Read blob event metadata
Send message to Queue (raw → queue handoff)

3. Created Azure Queue (Storage Queue)
Open Storage Account → Queues
Created a queue: charishmaqueue
Copy Connection String
Added it to local local.settings.json inside VS Code.

4. Added Queue Message Code in VS Code
Inside the EventGrid trigger:
Extracted blob URL from event
Sent message to charishmaqueue
Requirements added in requirements.txt:
azure-storage-queue
azure-storage-blob
azure-functions
All code is tested locally using:
func start

5. Deployed Function to Azure
From VS Code
Select your Function App
After deployment, configure:
Event Grid Subscription
Storage Queue trigger connection

6. Created Service Bus for Future Pipeline Steps
Created a Service Bus Namespace:
charishmaservicebus
Created queue:
charishmaqueue


7. Created Project Folder Structure in VS Code
/EventGridTrigger
/QueueProcessor
/data
/project
requirements.txt
host.json
local.settings.json
README.md

 Day-1 Completion Summary

Today I completed:

Storage Account (ADLS Gen2)

Containers & folders setup (raw/atm, raw/upi, raw/customers)

Function App creation

Event Grid Trigger (local + deployed)

Queue creation

Sending queue messages from Event Grid Function

requirements.txt + folder structure created

Function deployment and validation

GitHub repo initialization
