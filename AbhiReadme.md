Step 1:

In this project we will create one web application endpoint like uber , that will help users to book and confirm rides . Once a successful booking is completed , this will create a individual event and gradulally will be stored in microsoft event hubs

step 1.1: create a new eventhubs namespace in azure portal as : Uber-Abhi-Events
make pricing : standard

 step 1.2 : now create Event hubs
 (this event hub will allow to receive the events from producer like uber api endpoint here and will store the event for 24 hours. In order to do that producer needs to be validated through authorization policies)
 
  event name : ubertopic
  retention period: 24 hours (after 24 hours , the event will be deleted)
  partition : 1 

  Step 1.3: Access Policies 

  Policies are required to  authenticate sending  events coming from Procucer --> event hubs (send Policy)
  Policies are required to  authenticate  reading events coming from event hubs  --> subscriber(Listen Policy). in our case here the subscriber is databricks. 

  step 1.4 : install uv in vscode using command : pip install uv
  once installed initialize using command : uv init 

 then clone the git repo : git clone https://github.com/anshlambagit/Uber_Data_Engineer_Project.git

 then open the git repo as root folder

 step 1.5: create a vitual environment inside the repo
 python -m venv .venv

 once done activate it : .venv/scripts/activate