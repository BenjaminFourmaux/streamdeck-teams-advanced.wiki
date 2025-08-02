# Teams - Connection

The Teams LAPI websocket listen on :
- `ws://127.0.0.1`
- on port `8124`

## URI parameters
To be authenticated by Teams, you must provide the following URI parameters to the websocket URI

| Parameter | Description | 
| --------- | ----------- |
| `token` | (Legacy) API Key, not used. Can be blank |
| `protocol-version` | Version of the Teams API. Must be `2.0.0` |
| `manufacturer` | Name of the manufacturer of the device. For Stream Deck plugin, is set to `Elgato` |
| `device` | Name/model of the device. For Stream Deck plugin, is set to `Stream Deck` |
| `app` | Name of the application. For Stream Deck plugin, is set to `Stream Deck` (imo I prefer `Teams plugin`) |
| `app-version` | App version |

> [!Note]
> All URI parameters must be escape (`" "` => `"%20"`)

This informations, are used to pair your app with Teams.
You can set whatever you want, this doesn't seem important for Teams (expected for `protocol-version`.

Complete URI must look like to :
```url
ws://127.0.0.1:8124?token=&protocol-version=2.0.0&manufacturer=Elgato&device=Stream%20Deck&app=Teams%20Advanced%20Plugin&app-version=1.0.0
```

## After connect
After you successfully initialize the websocket client connection, you received instantly [meetingUpdate events](teams-event-meeting_update). That confirm your are correctly connected.

But your app registration is not complete yet.
In a meeting, send a first [action](teams-action) to trigger a register popup.

![](./assets/teams-allow_device.png)

Authorize your app and now, you can send actions to Teams

## Response
When connection is successfully, you receive an [action response event](teams-event-action_response).

```json
{
	"requestId": 0,
	"response": "Success"
}
```