# Basic Concepts

## Deployment
When deploying Energy Agents from an Agent.Workbench project, an installation package is created, which can be used to execute the deployed agents on designated hardware for testbed or field application. The installation package contains a full version of Agent.Workbench, which is configured to run in Embedded System mode, which means it is started without (or with a very limited) GUI, and at startup immediately starts JADE and the deployed agents. Additionally, all required project data is included, for example a reduced version of the environment model, all OSGI bundles required by the deployed agents, certificates for secure communication etc.

## Deployment Groups
Groups of Energy Agents can be deployed together, to be executed on the same system. A Deployment Group basically consists of an ID specified at deployment time, a list of deployed agents, and some deployment-related settings. If only one Energy Agent, for unified handling still a Deployment Group with one member is created.

## Operating Modes
An Energy Agent can be deployed in one of different operating modes, which influence especially the agent’s I/O behavior towards the technical system it controls, but also if and how it interacts with a simulation environment. The possible Operating Modes are:

* **Simulation**: Pure simulation. The Energy Agent interacts with a simulated technical system and is directly embedded into the simulation environment. This mode can be used for the initial development and testing of models, strategies etc. It is not relevant for deployment.
* **Testbed simulated**: The Energy Agent is deployed for execution on separate hardware, but still interacting with a simulated technical system. Within the simulation environment, it is replaced by a Proxy Agent, which handles the interaction with the simulation and communicates with the testbed agent via ACL messages. This mode can be used e.g. to test the performance of the target hardware, communication structures etc.
* **Testbed real**: The Energy Agent is now connected to a real technical system, but is interacts with a simulation environment via Proxy Agent. This mode can be used to test real hardware against a simulation (hardware-in-a-loop).
* **Real system**: The Energy Agent is no longer interacting with a simulation, but running “on its own”, possibly interacting with other Energy Agents via ACL. This mode can be used for field tests or real operation.
* **Real system IO simulated**: The Energy Agent is running without a simulation environment like in the real system mode, but the technical system is simulated again. This mode can be used to simulate additional systems in the context of a field test. Not fully implemented yet!

The first four modes and their position in the Energy Agent development cycle are visualized in the following image.

![Energy Agent Operating Modes](https://raw.githubusercontent.com/EnFlexIT/EnergyAgentExample/master/docs/images/deployment/operatingModes.png)

## Central Executive Agent (CEA)
The Central Executive Agent plays an important administrative role for deployed agents. It establishes the connection between a deployed testbed agent and its’ proxy agent in the simulation, and provides a central “phone book”, from which the AID of any other agent in the system can be requested. For field tests and real application in isolated networks, it is the connection point to the outer world, providing updates for the isolated Energy Agents and monitoring and maintenance access for the user. To make this possible, every deployed agent must be able to reach the CEA, therefore its’ AID must be provided to the Energy Agent at deployment time.

# Deploying Agents
## 1. Selecting components
On the environment model panel, select one or more network components to deploy the corresponding agents. This is just an initial selection, you will be able to add or remove components later. Passive components like cables with no assigned agent class will automatically be ignored. After selecting components, click on the deployment button (the green box at the bottom of the tool bar).

![The deployment button](https://raw.githubusercontent.com/EnFlexIT/EnergyAgentExample/master/docs/images/deployment/deploymentButton.png)

## 2. The deplyoment dialog
For correct execution of the deployed agents, several settings must be specified. A set of default settings can be defined using the Deployment Settings panel in the project window. When clicking on the deployment button, a deployment dialog will be shown and initialized with these default settings, which can be modified for the individual deployment. All relevant settings will be explained in the following.

![The deployment dialog](https://raw.githubusercontent.com/EnFlexIT/EnergyAgentExample/master/docs/images/deployment/deploymentDialog.png)

### Central Agent Settings
From these settings, the AID for communication with the CEA will be derived. Set the IP Address, Ports and MTP according to the JADE platform on which your CEA will be running. In testbed cases, this will usually be the one hosting the simulation.

### Target System Settings
These settings are relevant for the system on which the deployed agents will be executed. The OS is needed to choose the right Agent.Workbench version. The IP and port settings specify how the JADE platform on that system will be started. If you are running a simulation and a testbed agent on the same machine, make sure not to use the default ports for both JADE instances! The IP auto detection is fine if your target system has only one network interface, otherwise it is strongly recommended to explicitly specify which address should be used.

The Version Tag can freely be chosen, but it will be used as the ID of the created deployment group, so something describing the purpose of the deployed agents, their location etc. would make sense. The host name field is for documentation purposes only, it has no effect on the execution of the agents and is not required.

### Update Repositories
These settings can be used to specify alternative repositories for p2 and project updates. This is mainly relevant when executing deployed agents in an isolated network without access to the internet, so they have to get updates from the mirrors provided by the CEA. If disabled, the deployed agents will use the same repositories as the Agent.Workbench instance you are deploying from, which is usually fine if you are not deploying to an isolated network.

### Deployment Target
If you choose full deployment, a complete installation package is generated, which contains all required project data and an Agent.Workbench version for the chosen operating system. This is the right version for an initial deployment, or if you are making fundamental changes, like adding of removing agents to/from the group.

If you choose update deployment, just the project data will be exported, which is basically a project update for the deployment group. This is the right choice for example if you made some changes in the project settings, the environment model or the code of the project’s OSGI bundles. However, if you don’t need to change the deployment settings, it is highly recommended to use the update button in the deployment groups window instead (see below), which will reuse the deployment settings from the initial deployment.

Update deployments will be exported to the project repository location specified in the Agent.Workbench settings, and the deployed groups will automatically be updated if they have access to this repository. The correct update for a group is identified by the version tag, so make sure to choose it correctly when using the dialog for update deployments.

### Database settings
Logging data from the Energy Agents can be stored in a database via hibernate. If you want to use this feature for your deployed agents, install a database system on the target machine first. Currently only MySQL is supported, but other DBMS can easily be added by implementing prepared interfaces.

Configure the settings on the database settings panel according to your local database instance. If a database connection can be established, the Energy Agents will automatically use it for their data logging, otherwise a file will be used instead.

## 3. The deployment groups window
The deployment groups window can be used to view and manage deployed agents. It can be opened using the corresponding button at the bottom of the left toolbar on the environment model panel, as shown in the following figure. In a tree structure with the environment setup at the root, the IDs of all deployment groups and the contained agents are shown.

![The deployment groups window](https://raw.githubusercontent.com/EnFlexIT/EnergyAgentExample/master/docs/images/deployment/deploymentGroups.png)

Above the tree, the previously mentioned update button can be found. Using this button, selected or all groups will be updated, using the settings from the initial deployment. The updates will be stored in the repository and provided to the deployed agents. Updates are only possible group wise. If an agent or a group is selected when clicking the button, the corresponding group will be updates. With the root selected or no selection at all, all groups will be updated.

The minus button can be used to delete deployment groups from the environment setup. The plus button is currently not operational, please use the deployment dialog to create new deployment groups. Adding or removing agents to/from an existing group is currently not possible, this requires a new full deployment.

Using the checkboxes in the tree, you can temporary disable deployment groups in the simulation. To understand what that means, a short explanation of what happens when starting a simulation is necessary. Usually, when starting a simulation in Agent.Workbench, an Energy Agent is started for every active network component (i.e. an agent class has been assigned to its’ component type). After an agent has been deployed, the simulation assumes it is in one of the testbed operating modes, and starts a proxy agent instead. The simulation will wait until all testbed agents are connected to their proxy agents before starting. By unchecking a group in the tree, this can temporary be disabled, so the simulation will start the Energy Agents instead of the proxies again. Of course you can achieve the same permanently by simply removing the group, but then a new full deployment is required if you want to go back to testbed mode again.