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

3. **Pedro suggestion (or idea)**: At this point, we should be able to return a Promise, then when this promise resolves. 

### Trigger event phase:

1. Application chat-widget starts, and fires the custom dom event _lt.sdk.{appName}.{eventName}_ (using the SDK this should be a call to notify(_"lt.sdk.{appName}.{eventName}"_))

2. At some point in the future someone fires the custom dom event _openSurveyOnCustomEvent_
 