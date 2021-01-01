*This should be copy of the CONCEPTS.md file*

# Concepts
IVIS framework has been designed around several concepts, namely:
 - for data visualization
    - workspace
    - panel
    - template
 - for data storage
    - signal set
    - signal
 - for data processing
    - job
    - task
 - for security management:
    - namespace

Collectively, they are called entities.

## Data visualization

### Workspace
A workspace is a top-level container which groups related panels. The framework provides UI elements to navigate to the workspace and to the panels it defines. The framework cannot display any data without a workspace with panels.
### Panel
A panel is an element that provides a particular view of the data in a particular workspace. Technically, a panel holds configuration parameters (if any) for an instance of a visualization template, which does the actual rendering. Each panels belongs to some workspace. A workspace without panels does not display anything. 
### Template
A template is the element of the visualization framework that does the actual rendering. A template defines how to display data with a particular structure.

## Data storage
Master data are kept in a MySQL database, but the framework mostly works only with data in a temporary storage provided by the ElasticSearch. IVIS framework uses concepts of signal set and signals to categorize data. 

### SignalSet (Sensor)
A signal set is a container which groups related signals together.

### Signals
A signal is an element representing a piece of information. For example, should we set up two sensors in an office, humidity sensor and temperature sensor, incoming data could be stored in one signal set with two signals, each representing data of one sensor.

## Data processing
IVIS framework utilizes concepts of tasks and jobs for additional data processing. With them it is possible to write custom programs to process existing data or gather additional data from other resources. The framework provides UI for coding and mechanism for running jobs when given conditions are met. Such conditions include:
- Periodic trigger - run job once every set period of time
- Signal set trigger - run if new data are added to selected signal set
- Minimal interval - on execution command job runs only if set interval has passed since the last run
- Delay - on execution command job waits given period of time before running

### Task
A task is the element containing code, files and definition of parameters. Each task has a type. Based on its type it is handled accordingly. For example two different types may have just different libraries available or they may use completely different programming languages. A task can't be run by itself. To run a task we need to create a Job.

### Job
A job holds configuration parameters for a task. There can be multiple jobs for the same task each with their own settings and parameters. A job can be run and we can set conditions, mentioned previously,  when it should happen automatically.

## Security management 
IVIS framework utilizes namespace concept along with sharing mechanism for security management. 

### Namespace
Namespace is a concept for management of security and access control. Each entity belongs to some namespace. Namespaces have hierarchical order that is used for access control.

### Sharing
 Each share is basically a triplet of user, entity and role. Role determines set of permissions allowed for that shared entity. Roles are defined in the yaml config file `default.yaml` under the key `roles`.  
 ```yaml
 roles:
   global:
     master:
       name: "Master"
       admin: true
       description: "All permissions"
       permissions:
       - rebuildPermissions
       - manageSettings
       rootNamespaceRole: master
 
   namespace:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "share", "createNamespace", "createTemplate", "createJob", "createTask", "createWorkspace", "createPanel", "createSignal", "createSignalSet", "manageUsers"]
       children:
         namespace: ["view", "edit", "delete", "share", "createNamespace", "createTemplate", "createJob", "createTask", "createWorkspace", "createPanel", "createSignal", "createSignalSet", "manageUsers"]
         template: ["view", "edit", "delete", "share", "execute", "viewFiles", "manageFiles"]
         job: ["view", "edit", "delete", "share", "execute", "viewFiles", "manageFiles"]
         task: ["view", "edit", "delete", "share", "execute", "viewFiles", "manageFiles"]
         workspace: ["view", "edit", "delete", "share", "createPanel"]
         panel: ["view", "edit", "delete", "share"]
         signal: ["view", "edit", "delete", "query", "share"]
         signalSet: ["view", "edit", "delete", "insertRecord", "editRecord", "deleteRecord", "query", "share", "reindex", "createSignal", "manageScripts"]
 
   template:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "share", "execute", "viewFiles", "manageFiles"]
 
   job:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "share", "execute", "viewFiles", "manageFiles"]
 
   task:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "share", "execute", "viewFiles", "manageFiles"]
 
   workspace:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "share", "createPanel"]
 
   panel:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "share"]
 
   signal:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "query", "share"]
 
   signalSet:
     master:
       name: "Master"
       description: "All permissions"
       permissions: ["view", "edit", "delete", "insertRecord", "editRecord", "deleteRecord", "query", "share", "reindex", "createSignal", "manageScripts"]
 ```
Under `roles` are all the entities and a special key `global`. For each of those we can define permissions under role's name, here are all roles named `master`.
 
Under `roles.global` are defined roles not connected to any particular entity that can be assigned directly to a user. Here we have some special possibilities for a role definition:
- `admin` if true user has all permissions in the Root namespace by default
- `rootNamespaceRole` sets user's role in the Root namespace
- `ownNamespaceRole` sets user's role in his own namespace

Permissions for given role and entity are therefore defined here on the path `roles -> entity type -> role's name -> permissions`, e.g. `roles.panel.master.permissions`. What permission names are available is not strictly defined. Extensions of the framework may create new permissions as they need. Developers decide what functionality should be available under what permission and those permissions can be then assigned to the roles as needed.

For namespace we can also define permissions for entities in it and its subtree. Meaning if the namespace is shared under a role with defined `children` with a user, that user also receives permissions defined here on all the entities in the namespace and namespaces in the subtree. Definition are under `children` key, e.g. `roles.namespace.master.children`. There we use entity type as a key and define set of allowed permissions.

## IVIS Extension for Domain-Specific Applications
IVIS-CORE can be extended thourgh IVIS extensions mechanism, and plug-ins in order to develop Domain-Specific Applications. For that, we need to create another project in another repository for the Domain-Specific Application, where we include the core as a git submodule and add domain-specific modules, and components, import/management components and possibly some branding.
