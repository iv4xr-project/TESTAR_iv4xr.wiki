## iv4XR State
### SUT process
- `LabRecruitsProcess` allows TESTAR to indicate how to connect with the LabRecruits system. This class implements the functionality to run the SUT with graphics or with the server mode, executing the SUT process and loading the environment, level, and test agent.  
- `SpaceEngineersProcess` allows TESTAR to indicate how to connect with the Space Engineers system. This class implements the functionality to launch the game with a desired or connect to an existing running level by using the process name and starting the SE controller.  

### IV4XR Element
- This class represents the properties of the elements that TESTAR will find in the XR systems. The main class contains generic XR properties and a small set of LabRecruits properties.  
- `SeElement` class is an extension that contains a larger set of SE properties.  

### IV4XR Widget Entity
`IV4XRWidgetEntity` class maps the hierarchy between widgets and implements the Taggable setter and getter methods.  

### IV4XR State
- `IV4XRState` class associates the IV4XRtags of the widgets with the IV4XRElement properties. The main class associates the generic XR tags and a small set of LabRecruits tags.  
- `SeState` class is an extension that associates a larger set of SE tags.  

### IV4XR State Fetcher
- `LabStateFetcher` contains the functionality to fetch the LabRecruits State by observing the environment and creating the IV4XR Elements and Widgets.  
- `SeStateFetcher` contains the functionality to fetch the SE agent information and determine if SE needs to fetch the gameplay or terminal information.  
- `SeGamePlayFetcher` fetches the SE blocks information and creates the IV4XR Elements and Widgets.  
- `SeStateFetcher` fetches the SE terminal information and creates the IV4XR Elements and Widgets.  

![TESTAR_iv4xr_state_diagram](https://user-images.githubusercontent.com/32359126/201914470-587391f4-4937-49d4-a090-a8958088e462.png)

## iv4XR Actions

### Action commands


![TESTAR_actions_iv4xr_diagram](https://user-images.githubusercontent.com/32359126/201916922-3e5eece0-5f2f-4086-94bb-2a4ceff67311.png)