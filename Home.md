# ThinkEngine
**ThinkEngine** is a [Unity](https://unity.com/) asset that provides an easy integration of an [ASP](https://en.wikipedia.org/wiki/Answer_set_programming) solver in a videogame or whatever other kind of software developed in Unity. 

ThinkEngine’s goal is to make transparent the integration of a declarative formalism within the videogame lifecycle from the point of view of a game developer. ThinkEngine provides smooth ways for easily dealing with data mapping issues, threads synchronization and reasoning event triggering. 

The asset is released as a bunch of .dll files collecting a number of C# scripts. We currently support both Windows and macOS videogames.

# How to cite ThinkEngine
[<img src="https://magentaorg.com/wp-content/uploads/2019/05/cropped-Pink-Square@20x-250x250.png" alt title="Conference and Workshop Papers" width="12" height="12"/>](https://dblp.org/rec/conf/aiia/AngilicaIP19.html)
[<img src="https://dblp.org/img/paper.dark.hollow.16x16.png" alt title="Download Article" />](https://doi.org/10.1007/978-3-030-35166-3_1) [<img src="https://dblp.org/img/download.dark.hollow.16x16.png" alt title="Export Citation" />](https://dblp.org/rec/conf/aiia/AngilicaIP19.html?view=bibtex) [Denise Angilica, Giovambattista Ianni, Francesco Pacenza: Tight Integration of Rule-Based Tools in Game Development. AI*IA 2019: 3-17](https://doi.org/10.1007/978-3-030-35166-3_1)
# Implemented Games
A first demo of a videogame using ThinkEngine can be found here: [Tower Defence](https://github.com/DeMaCS-UNICAL/ThinkEngine/blob/main/TowerDefenceBuild.zip).
# Usage

## How to add ThinkEngine to an existing project 
* For Windows users:
    *  Download and extract the file [ThinkEnginePlugin.zip for Windows](https://github.com/DeMaCS-UNICAL/ThinkEngine/blob/7168fd19fe1530a58caa56f56da03ef251e28690/ThinkEnginePlugin.zip) in the root folder of your Unity project (the one containing the Assets, Library, Packages, etc... folders).
* For macOS users:
    *  Download and extract the file [ThinkEnginePlugin.zip for macOS](https://github.com/DeMaCS-UNICAL/ThinkEngine/blob/7168fd19fe1530a58caa56f56da03ef251e28690/ThinkEnginePlugin.zip) in the root folder of your Unity project (the one containing the Assets, Library, Packages, etc... folders).
> Note that the ThinkEngine.dll in the "Assets/Plugins" folder will be used by Unity when building the game, while the one in the "Assets/Plugins/ThinkEngineDLL" folder will be used at design-time. The .meta files in the ThinkEngine .zip archive already specify that.
* Make sure that the dlv2 binary in the "Assets/StreamingAssets/lib" folder has executability access rights.

You can then use _ThinkEngine_ for adding AI capabilities to your game objects. Among the available scripts you will now find
the _SensorConfiguration_ script, the _ActuatorConfiguration_ script, the _Actuator Brain_ script and the _Planner Brain_ script.

# General Architecture

![ThinkEngine's Architecture](https://github.com/FabioBarrese/thinkEngineWiki/blob/f414ff2b6dd083b6340b84c4162fbc7bbfd4ad41/ThinkEngineArchitecture.png)

The main component of the framework are the **Brain(s)**. 
#### There are two kinds of brain:
* Reactive Brains 
* Planner Brains

Reactive Brains and Planner Brains differ in the way they think, indeed the reasoning activity of the Reactive Brains generate **reactive actions** which can have immediate impact on the game scene, while the reasoning activity of the Planner Brains generate **Plans**, which, in the terminology of the ThinkEngine, are generic sets of actions to be executed in a programmable order. To better understand thinkEngine let's consider an analogy with the real world. The main character of the following example is Bob.
#### Example:
Bob is at home and wants to drink a cup of coffe. There is a bottle of water on the table (let's call it water_1) and another one on the chair (let's call it water_2), the coffee machine is on the sink. The purpose of Bob is to make the coffe, walking as little as possibile.

Bob knows his own position, the position of water_1, the position of water_2 and the position of the coffe machine. the brain of Bob use these informations to find the best solution of the problem. Let's go back to Unity, we can see Bob as a game character and the house of Bob as the game world populated by game objects (e.g. water_1, water_2, coffe machine). The position of each object is an information that the relative sensor gives to the Bob's brain as input to think. The output of the thinking can be a Plan, for example: 
1. take a step forward.
2. take a step to the right.
3. take a step to the right.
4. move the chair.
5. take the bottle of water.

(in this case we can say that the brain of Bob is a Planner Brain) or it can be a reactive action, for example "take a step forward" (in this case we can say that the brain of Bob is a Reactive Brain). This means that both Reactive Brains and Planner Brains use sensors to take informations from the game world as input of the reasoning activity, but their output is different: the first ones generate reactive Actions, the second ones produce Plans.


## Reactive Brains
A Reactive Brain is associated with a number of **sensors** and **actuators**, has one or more ASP encoding files and a triggering event for the reasoning task. 
Each brain is coupled with an auxiliary thread running a **Solver Executor**. When a trigger condition is met, a Solver Executor, requests the brain's sensors data and feeds them in the ASP solver together with the encoding file(s). 
Both sensors and actuators are generated (at run-time) based on their configurations defined at design-time. 
**Sensors** read data from the game world (in the [*LateUpdate*](https://docs.unity3d.com/Manual/ExecutionOrder.html) event!) every *X* frames.  In order to guarantee a constant hardware load, the ThinkEngine can possibly adapt the value of *X* during the game depending on the amount of sensors instantiated and on the frame rate.
In particular, *X* is computed at each frame by the **Sensors Manager**. The manager is also in charge of retrieving the sensors’ ASP mappings and of returning these values to some requesting brain. 
**Actuators** are provided by the **Actuators Manager** with the decisions coming from the _reasoner_ layer. At some point a **Solver Executor** notifies the manager that an Answer Set A is available. Roughly speaking, A is the output of a reasoning job, and contains a set of logical assertions which encode actions to be executed. The actions appearing in A which are triggerable, depending on the Actuator configurations are then converted into modifications of property values in the game.

> For ThinkEngine developers: in practice the manager checks which actuator of the corresponding brain can be triggered (this is done by checking the action triggering function chosen at design-time); the actuators that can be applied are provided with this AS; each actuator checks if the AS contains some literal corresponding to its properties; if there is some of them, the actual value of the logical assertion is set on the game logic. Both sensors and actuators managers run in the main Unity thread. 
When a Solver Executor (running in an auxiliary thread) needs input facts, it requests these information first to the sensors manager and later to the actuators one. At each request the Solver Executor WAITS on a queue to receive what it needs. The two managers (Sensor and Actuator Manager) reply to these requests in the *Update* event.  Since sensors are updated in the *LateUpdate* event, while the Sensors Manager retrieves the sensors’ mapping in the *Update* one, there is an automatic synchronization of the main thread and the auxiliary ones.

## Planner Brains
A Planner Brain is associated with a number of **sensors** and **actuators**, has one or more ASP encoding files and a triggering event for the reasoning task. 
Each brain is coupled with an auxiliary thread running a **Solver Executor**. When a trigger condition is met, a Solver Executor, requests the brain's sensors data and feeds them in the ASP solver together with the encoding file(s). 
Both sensors and actuators are generated (at run-time) based on their configurations defined at design-time. 
**Sensors** read data from the game world (in the [*LateUpdate*](https://docs.unity3d.com/Manual/ExecutionOrder.html) event!) every *X* frames.  In order to guarantee a constant hardware load, the ThinkEngine can possibly adapt the value of *X* during the game depending on the amount of sensors instantiated and on the frame rate.
In particular, *X* is computed at each frame by the **Sensors Manager**. The manager is also in charge of retrieving the sensors’ ASP mappings and of returning these values to some requesting brain. 
**Actuators** are provided by the **Actuators Manager** with the decisions coming from the _reasoner_ layer. At some point a **Solver Executor** notifies the manager that an Answer Set A is available. Roughly speaking, A is the output of a reasoning job, and contains a set of logical assertions which encode actions to be executed. The actions appearing in A which are triggerable, depending on the Actuator configurations are then converted into modifications of property values in the game.

> For ThinkEngine developers: in practice the manager checks which actuator of the corresponding brain can be triggered (this is done by checking the action triggering function chosen at design-time); the actuators that can be applied are provided with this AS; each actuator checks if the AS contains some literal corresponding to its properties; if there is some of them, the actual value of the logical assertion is set on the game logic. Both sensors and actuators managers run in the main Unity thread. 
When a Solver Executor (running in an auxiliary thread) needs input facts, it requests these information first to the sensors manager and later to the actuators one. At each request the Solver Executor WAITS on a queue to receive what it needs. The two managers (Sensor and Actuator Manager) reply to these requests in the *Update* event.  Since sensors are updated in the *LateUpdate* event, while the Sensors Manager retrieves the sensors’ mapping in the *Update* one, there is an automatic synchronization of the main thread and the auxiliary ones.

## Reflection Layer
This layer is in charge of translating back and forth from object data structure to logical assertion. Both Sensors and Actuators need to be configured at desig-time via a configuration component. Once that the configuration has been saved, it can be associated to some **Brain**. A brain is associated with a some sensor and actuator configurations, an ASP encoding file and a triggering condition for the reasoning task (more details will be given in next paragraphs). It is worth noting that sensors, actuators and brains can be configured even on GameObject that will be only instantiated at run-time. This is possibile only for Prefabs listed in the *Resources/Prefabs* folder.

### Sensors
Principal involved class: SensorConfiguration, MonoBehaviourSensorsManager, MonoBehaviourSensor
#### SensorConfiguration
When some information of a GameObject are needed as input facts of an ASP program, you need to add, at design-time, a SensorConfiguration component to the GameObject. Once you choose the name of the configuration (that HAS to be UNIQUE in the game), you can graphically explore the properties hierarchy of the GameObject and you can choose the properties you want to feed in input of the solver. For each property, the ThinkEngine stores the last 100 read values. While configuring the sensor, you can choose which aggregation function has to be applied when generating the logical assertion (e.g. min, max, avg, newest value, oldest value). For what concerns complex data structures, at the moment, we support only **List** and **Bidimensional Arrays** of (non basic but non generics) objects.

#### MonoBehaviourSensorsManager
At design-time, when a sensor configuration is saved, a **MonoBehaviourSensorsManager** component is automatically added to the GameObject. 
At design-time, the manager is in charge of notifing the active brains of all the updates the occurs to the configuration of its owner GameObject.
At run-time, instead, it manages the actual instantiation of the sensors. For each configuration, it instantiates a sensor for each simple property and a sensor for each element of a complex data structure. During the game, if the size of a complex data structure increases, the manager instantiates as many sensors as many new elements are added to the data structure. 

#### MonoBehaviourSensor
Sensors are implemented as MonoBehaviour. In the *LateUpdate* event, each sensor checks if it has to read the current value of the property to which it is attached. If it is a sensor attached to an element of a complex data structure and if when it is going to read the current value the corresponding data structure has less elements than the exepected, the sensor destroys itself.

### Actuators
Principal involved class: ActuatorConfiguration, MonoBehaviourActuatorsManager, MonoBehaviourActuator
#### ActuatorConfiguration
When you want to change some property of a GameObject according to an Answer Set of an ASP program, you need to add, at design-time, an ActuatorConfiguration component to the GameObject. Once you choose the name of the configuration (that HAS to be UNIQUE in the game), you can graphically explore the properties hierarchy of the GameObject and you can choose the properties you want to manage whit the reasoner. At the moment, only basic object property are supported.

#### MonoBehaviourActuatorsManager
At design-time, when an actuator configuration is saved, a **MonoBehaviourActuatorsManager** component is automatically added to the GameObject. 
At design-time, the manager is in charge of notifing the active brains of all the updates the occurs to the configuration of its owner GameObject.
At run-time, instead, it manages the actual instantiation of the actuators. 

#### MonoBehaviourActuator
Actuators are implemented as MonoBehaviour. When an actuator is notified of the existence of an Answer Set coming from the brain to which the actuator is attached, it checks if the Answer Set contains a literal matching its logical assertion mapping. If this is the case, it updates the value of the property to which it is attached.

## Reasoning Layer
This layer is the part of the framework that runs in auxiliar threads. Indeed, at run-time each brain instantiates a new thread in which a *solver executor* runs. A solver executor starts a loop in which, as soon as the triggering condition is met, it gathers the input facts with a request to the **SensorsManager**. It also requests to the **ActuatorsManager** which are the actual instantiations of the actuators associated whit the invoking brain. This is needed since a brain could have an actuator associated to a Prefab that has not been instantiated in the game yet.
Once that the executor has the needed information, it invoke the ASP solver and waits for the Answer Set. Once that the solver return from the execution, the solver executor notifies the **ActuatorsManager** with the Answer Set that has been computed.

## Information Passing Layer
This layer is in charge of exchanging information between the **Reasoning Layer** and the **Reflection Layer**. 
### Sensors Manager
At run-time, during the *Update* event the **SensorsManager** decides at which frame the sensors must be updated. Moreover, in the same event, it checks if some *brain* is waiting for some input facts. If this is the case and if the sensors have been updated, it requests to the interested sensors their ASP mapping. Then it sets a field of the requesting brain with a string collecting all the logical assertions it needs.

### Actuators Manager
At run-time, during the *Update* event the **ActuatorsManager** provides the requesting brain with the information reguarding the actual instantiated GameObject. Moroever, when there are new Answer Sets coming from some *solver executor* it checks if the involved actuators have to be notified (checking the appling trigger chosen at design-time).

## Brain
Brains can be configured both for GameObject existing at design-time and for GameObject instantiated from a Prefab a run-time. When configured for the latter type of GameObject, a brain has a limitation on the actuators to which it can be assigned. Indeed, a Prefab brain can act only on the actuators configured on the same Prefab to which the brain is attached. Moreover, for Prefabs you can choose if the each brain instantiated from the Prefab has to be associated with the same ASP encoding file or if each instatiation has its own file. When choosing the last option, make sure to name the ASP file after the name you will assign to the GameObject instantiation (do not use the default name of the GameObject!).

# Quick start

* ThinkEngine works by wiring _Brains_ to _Sensors_ and _Actuators_;
* How to wire Sensors: just add a **Sensor Configuration** script to a GameObject (or a Prefab) of choice, and configure it by selecting which properties of the game object at hand need to be mapped to a sensor; 
* How to wire Actuators: just add an **Actuator Configuration** script to a GameObject (or a Prefab) of choice, and configure it by selecting which properties of the game object at hand need to be mapped to an actuator; one can also decide when action execution is triggered (see below). 
* Both Sensor and Actuator configurations currently need to name and save the configuration at hand;
* How to wire a Brain: select a GameObject or Prefab and add a **Brain** script;
* You can now select in the Brain properties as many SensorConfiguration(s) and ActuatorConfiguration(s) as you like; 
* If needed one can generate the template of logical assertions that will represent input sensors, and logical assertions representing actions that a Brain will prescribe to be executed;
* The brain script will show you a predefined path in which to save one or more .asp files. All the .asp files matching the pattern in the _ASP Files Pattern_ field will be executed together when a reasoning task is triggered;
* In the _Choose when to run the reasoner_ one can specify when a Brain activates, i.e. when reasoning is triggered (see below on how to program custom triggers). 

You can give a look to the configuration demo available [here](https://github.com/DeMaCS-UNICAL/ThinkEngine/blob/main/TowerDefence_ConfigurationDemo.mp4).

_**N.B.**_ Prefabs should be placed in some folder located in "Assets/Resources/Prefabs". 
If you want to check the run-time generated ASP facts files, check the box "Maintain fact file" in the Brain component and look for the folder "ThinkEngineFacts" in you "Temp" system folder.

For further clarification, you may send an email to angilica[at]mat.unical.it
## Program custom triggers.
The ThinkEngine generates a C# script, named "Trigger", in the folder "Assets/Scripts". You can add to this script as many boolean functions (with no parameters) as you want. When configuring Actuators and Brains you will be provided with a drop-down list in which all those functions are listed: you can choose one of these as "reasoning task trigger" (for the brains) and "apply actuator trigger" (for the actuators). Note that there is always a default trigger event: "When sensors are ready" for brains and "Always" for actuators.
