# Teams - Event - Action Response

A websocket event received from Teams (server).

That indicate the status of a sent [action](teams-action).

> [!note]
> Field `requestId` is corresponding to the action `requestId`

## Success 

In case of the action was correctly executed on Teams

```json
{
	"requestId": 1,
	"response": "Success"
}
```


## Failed

In case of execution failure of the action

```json
{
	"requestId": 1,
	"response": "Can't perform toggle-mute, no active call"
}
```
or (variation: "UI not ready")
```json
{
	"requestId": 1,
	"response": "Can't perform toggle-mute, UI not ready"
}
```