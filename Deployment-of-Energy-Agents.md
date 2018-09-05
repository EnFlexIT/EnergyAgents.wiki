# Basic Concepts
## Deployment
When deploying Energy Agents from an Agent.Workbench project, an installation package is created, which can be used to execute the deployed agents on designated hardware for testbed or field application. The installation package contains a full version of Agent.Workbench, which is configured to run in Embedded System mode, which means it is started without (or with a very limited) GUI, and at startup immediately starts JADE and the deployed agents. Additionally, all required project data is included, for example a reduced version of the environment model, all OSGI bundles required by the deployed agents, certificates for secure communication etc.
## Deployment Groups
Groups of Energy Agents can be deployed together, to be executed on the same system. A Deployment Group basically consists of an ID specified at deployment time, a list of deployed agents, and some deployment-related settings. If only one Energy Agent, for unified handling still a Deployment Group with one member is created.
## Operating Modes
An Energy Agent can be deployed in one of different operating modes, which influence especially the agent’s I/O behavior towards the technical system it controls, but also if and how it interacts with a simulation environment. The possible Operating Modes are:
* Simulation: Pure simulation. The Energy Agent interacts with a simulated technical system and is directly embedded into the simulation environment. This mode can be used for the initial development and testing of models, strategies etc. It is not relevant for deployment.
* Testbed simulated: The Energy Agent is deployed for execution on separate hardware, but still interacting with a simulated technical system. Within the simulation environment, it is replaced by a Proxy Agent, which handles the interaction with the simulation and communicates with the testbed agent via ACL messages. This mode can be used e.g. to test the performance of the target hardware, communication structures etc.
* Testbed real: The Energy Agent is now connected to a real technical system, but is interacts with a simulation environment via Proxy Agent. This mode can be used to test real hardware against a simulation (hardware-in-a-loop).
* Real system: The Energy Agent is no longer interacting with a simulation, but running “on its own”, possibly interacting with other Energy Agents via ACL. This mode can be used for field tests or real operation.
* Real system IO simulated: The Energy Agent is running without a simulation environment like in the real system mode, but the technical system is simulated again. This mode can be used to simulate additional systems in the context of a field test. Not fully implemented yet!
The first four modes and their position in the Energy Agent development cycle are visualized in the following image
![Energy Agent Operating Modes](https://raw.githubusercontent.com/EnFlexIT/EnergyAgentExample/master/docs/images/deployment/operatingModes.png)



