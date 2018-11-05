# Define SDK api for communications between apps

## Desired methods

### **Behavior** methods:

| Method | Description |
| ------ | ----------- |
| getAppSettings   | Obtain the appSettings configuration. |
| setAppSettings   | Set the appSettings configuration. |
| openApp | Open an app. |
| removeApp | Remove an app from the window (grid/position). |
| callChatApi    | Use Chat JS API.
| isAvailable | Check if the app is available to be displayed

### **Subscribe** methods:
I want to be notified on different events of the App lifecycle:

| Method | Description |
| ------ | ----------- |
| appSettingsLoaded   | Callback to know when app settings where loaded. |
| appContentLoaded   | Callback to know when an app
| appClosed   | Callback to know when an app is closed


(Possible handle by subscriptions to some sort of 
EventBus / Stream / Dom Native Event

## Posible Methods specification

- ***getAppSettings*** Obtain the appSettings configuration.

This because either I want to get a markdown payload to display or get an iframe source to show some embeded content.

This function signature could be something like:

```typescript
getAppSettings(appId: string): Promise
```

- ***openApp*** Add an app

This is because I want to be able to open an App that follow my flow before I close myself.

This function signature could be something like:

```typescript
openApp(appId: string): Promise
```

- ***removeApp*** Remove an app from the window (grid/position)

This is because I want to be able to close myself or close other apps when some actions/events ocurrs.

This function signature could be something like:

```typescript
removeApp(appId: string): Promise
```

- ***callChatApi*** Use Chat JS API

This is because I want to be able to use the Chat API to effectively use its public methods.

This function signature could be something like:

```typescript
callChatApi(method: string, params: object[]): Promise
```

# Example of mount and App if some client_values is present

### Register event phase:

1. The init method (in the launcher) is called and it returns a list of launcher_rules:

```json
{
  "id": 30,
  "lisp_rule": "{
     "rule": "(if (and (client_values_matches \"lt.chat-add.client.RUT\" \"26250339-9\" \"i\") (url_matches \"saso\" \"i\")) (open) (open_nothing))", 
     "triggers": [
      { "type": "on-demand-event", "name": "lt.sdk.{appName}.{eventName}"}
    ]
  },
  "name": "Open survey when we got the custom key_values",
  "widget_app_id": 12
}
```

2. We call setupTrigger. This is for registering  this rule (attaching a customEvent to the document)

3. **Pedro suggestion (or idea)**: At this point, we should be able to return a Promise, then when this promise resolves. --- 

### Trigger event phase:

1. Application chat-widget starts, and fires the custom dom event _lt.sdk.{appName}.{eventName}_ when it determines that data is available.
This should be done using the SDK calling the method notify(_"lt.sdk.{appName}.{eventName}"_, data)

2. This nofity is converted by the SDK in a call to postRobot that the launcher hanldes, and it knows what
to do (this is fire the domEvent with the right name). 

3. When this dom Event is fired the registered launcher rule will be evaluated using the defined function in the rule definition _client_values_matches_, and will get the values from the event response data. Custom event details.

**Required changes for Event format**

1. The event format should contain a way of idenfity who is telling something (i.e appName, or eventSource)

**Required changes for backend**

1. App name should be unique and the identifier of an app. The backend should slugify the app name.
2. Init should return the list of available apps.
