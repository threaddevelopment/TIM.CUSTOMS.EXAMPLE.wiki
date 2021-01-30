**Getting Started with TIM GLOGI**

GLOGI is a web client and communicates with http(s) request and responses. There is no operating system on device, because of that all GLOGI process must work on a RESTFULL API. GLOGI must communicate a middleware which is connected to third party applications depends on development. GLOGI is a STATELESS device because of that developer must store state information on server with a third-party tool. SDK provides REDIS server properties.

**Restrictions**

GLOGI must communicate with a HTTP GET method first. Rest of communication will be HTTP POST. Each method name alias must be same. If there is a WIFI drop problem, device will call HTTP GET method again.

General Class Structure of GLOGI Application Service Response

![](RackMultipart20210130-4-x3llny_html_56be69958c801f6c.jpg)

Whole response object must be created from Display class. Display class includes below.

1. **Display Class**

Display class is full response of service for device. Properties of the class are below.

- Indicator is used to define device physical interaction like vibration, light and buzzer.
- Mode is used for screen format, to avoid barcode scan, capture or lock.
- Sleep is used to make device display as black mode. If it is 0 it never sleeps. (Max 65535 milliseconds)
- Screen is used to show screen elements on device. Max screen rows can be 30 lines. Max screen element count can be 60 elements.

  1. **Indicator Class**

Indicator class is used to control device light, buzzer, and vibration. The class properties below.

- Light is used to control light.
- Buzzer is used to control buzzer.
- Vibration is used to control vibration.

    1. **Light Class**

Light class is used to control light of device. Light class properties below.

- bottom is the light of
- control is used to on / off
- on\_time is used to define on time
- off\_time is used to define off time
- repeat is used to define how many times will be on or off if value is greater than zero. if repeat is 0 means that other values is meaningless

    1. **Buzzer Class**

Buzzer class is used to control buzzer of device. Buzzer class properties below.

- control is used to on / off
- on\_time is used to define on time
- off\_time is used to define off time
- repeat is used to define how many times will be on or off if value is greater than zero. if repeat is 0 means that other values is meaningless

    1. **Vibration Class**

Vibration class is used to control vibration of device. Vibration class properties below.

- control is used to on / off
- on\_time is used to define on time
- off\_time is used to define off time
- repeat is used to define how many times will be on or off if value is greater than zero. if repeat is 0 means that other values is meaningless.

  1. **Screen Class**

Screen class is used to define screen elements like button, input etc. Screen class properties below.

- state is like a form name. Developer can give a name for each response, to retrieve it back on device response.
- header is a label of form and shown on screen.
- body is a list array element list. It is nested list because parent list is for row, child list is for cell elements.
- line is used to pin lines as static.

    1. **ScreenElement Class**

ScreenElement class is used to generate button, icon, input, and text. ScreenElement properties below.

- type input, button, text, icon
- id is mandatory for input and button.
- no is used for icons
- name is mandatory for button
- value is mandatory for text
- fn is used for button and it is not mandatory. Function key could be in 1-9
- font\_no is not mandatory and default size is 2
- align is used to aling elements on row array
- source is a limitation to definekeypad or scanner. Null allows both of them

1. **DisplayFactory**

Display factory is an operation class to manage display, screen, and other properties. Methods are listed below.

- InitializeDisplay
- InitializeScreen
- InitializeIndicator
- CreateLight
- CreateBuzzer
- CreateVibration
- CreateScreenElement
- AddScreenElement

  1. **DisplayFactory.InitializeDisplay**

This method returns Display object. Accepts mode, sleep, screen, and indicator as parameter. Property mode and sleep are mandatory, rest of them are nullable.

  1. **DisplayFactory.InitializeScreen**

This method returns Screen object. Accepts screenid, header, line, body as parameter. Property screenid is mandatory, rest of them are nullable.

  1. **DisplayFactory.InitializeIndicator**

This method returns Indicator object. Accepts light, buzzer, and vibration. All of them are nullable.

  1. **DisplayFactory.CreateLight**

This method returns Light object. Accepts color, control, on\_time, off\_time, and repeat as parameter. All of them are mandatory.

  1. **DisplayFactory.CreateBuzzer**

This method returns Buzzer object. Accepts control, on\_time, off\_time, and repeat as parameter. All of them are mandatory.

  1. **DisplayFactory.CreateVibration**

This method returns Vibration object. Accepts control, on\_time, off\_time, and repeat as parameter. All of them are mandatory.

  1. **DisplayFactory.CreateScreenElement**

This method returns ScreenElement object. Accepts type, id, no, name, value, fn, font\_no, align, source as parameter.

  1. **DisplayFactory.AddScreenElement**

This method returns Screen object. Accepts screen, element, and rowNumber. Aim of this method is to add ScreenElement to a Screen object. RowNumber is used to assign row for this element.

  1. **DisplayFactory.CreateException**

This method returns Display object. Accepts, state, header, message and button type. Aim of this method is creating exception directly like a popup error message.

1. **StateFactory\&lt;T\&gt;**

StateFactory class is based on REDIS cache server. Aim of this class is storing, updating or deleting state date for device state. This class is generic and accepts a class template for operational data. Each operation could be different then other, so operation class could be implemented depends on required operation.

  1. **StateFactory\&lt;T\&gt;.InitializeStateMachine**

This method is used for initialization of cache data. Returns StateFactory\&lt;T\&gt; object.

Accepts connection string, uniqueCacheId, cacheExpireDate,deviceId, and CurrentScreenId as parameter.

- ConnectionString is REDIS server connection string.
- UniqueCacheId is used to define cacheKey.
- CatcheExpireDate is used to define expire date of cache data.
- DeviceId is mac address of device.
- CurrentScreenId is currently called state of Display.

  1. **StateFactory\&lt;T\&gt;.SetOpetationData**

Returns StateFactory\&lt;T\&gt; object. This method is used for operational data. In any state of process, Operational data could be change. To update operational data in state developer can use this method.

- ConnectionString is REDIS server connection string.
- UniqueCacheId is used to define cacheKey.
- operationData is used to set operational object based on T template.
- cacheExpireDate is used to define expire date of cache data.

  1. **StateFactory\&lt;T\&gt;.UpdateStateMachine**

Returns StateFactory\&lt;T\&gt; object. This method is used to update state machine data with unique key. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.
- stateMachine is used for required state.
- cacheExpireDate is used to define expire date of cache data.

  1. **StateFactory\&lt;T\&gt;.GetStateMachine**

Returns StateFactory\&lt;T\&gt; object. This method is used to retrieve whole state data with specific cache key. This method accepts parameter below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. **StateFactory\&lt;T\&gt;.GetOpetationData**

Returns T template. This method is used to retrieve operational data. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. **StateFactory\&lt;T\&gt;.AddOrUpdateStateMachineState**

Returns StateFactory\&lt;T\&gt; object. This method is used to add or update a state for currently defined a cache info. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.
- stateModel is the state which is for update or add.
- setAsCurrenScreen assignes current state screened.
- cacheExpireDate is used to define expire date of cache data.

  1. **StateFactory\&lt;T\&gt;.GetFirstState**

Returns StateModel object. This method is used to retrieve first item of state list. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. **StateFactory\&lt;T\&gt;.GetLastState**

Returns StateModel object. This method is used to retrieve last item of state list. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. **StateFactory\&lt;T\&gt;.GetCurrentState**

Returns StateModel object. This method is used to retrieve current state item of state list. This method directly checks CurrentScreenId parameter in state list. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. **StateFactory\&lt;T\&gt;.GetStateWithName**

Returns StateModel object. This method is used to retrieve state item with name from state list. This method directly checks state name from the list. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.
- State is the name of the state which is required.

  1. **StateFactory\&lt;T\&gt;.GetPreviousState**

Returns StateModel object. This method is used to retrieve Previous element of the state list. Note that it checks current state index and finds previous state in the list. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. StateFactory\&lt;T\&gt;.GetNextState

Returns StateModel object. This method is used to retrieve next element of the state list. Note that it checks current state index and finds next state in the list. This method accepts parameters below.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

  1. **StateFactory\&lt;T\&gt;.RemoveStateFactory**

This method is used to remove cache info from the server which is defined with cacheKey.

- ConnectionString is REDIS server connection string

- UniqueCacheId is used to define cacheKey.

1. **APIFactory\&lt;T\&gt;**

API Factory is used for API calling operations and based on RestClient. Aim of this class is simplifying API calls. Accepts T template for deserializing response object.

  1. **APIFactory\&lt;T\&gt;.CallAPI**

CallAPI returns T object. This operation accepts parameters below.

- Url is address of external API.
- httpMethod is used for Http calling method.
- Headers is used for API headers which are required.
- Parameters is used for API parameters which are required.
- jsonBody is object for JsonBody method.
- Cookies is used for required Cookies