Available actions to send throw the websocket to Teams and make actions on in.


## Actions

- **Call Controls**
	-  [`toggle-mute`](teams-action-toggle_mute)
	- [`toggle-video`](teams-action-toggle_video)
	- [`toggle-hand`](teams-action-toggle_hand)
	- [`leave-call`](teams-action-leave_call)
- **Visual Effects**
	- [`toggle-background-blur`](teams-action-toggle_background_blur)
- **Reactions**
	- [`applause`](teams-action-react_applause)
	- [`laugh`](teams-action-react_laugh)
	- [`like`](teams-action-react_like)
	- [`love`](teams-action-react_love)
	- [`Wow`](teams-action-react_wow)
- **UI**
	- [`chat`](teams-action-ui_chat)
	- [`share-tray`](teams-action-ui_share)
- **System**
	- [`query-state`](teams-action-query_state)

## Action body

```json
{
	"action": "name-of-an-action",
	"parameters": {},
	"requestId": 1
}
```

> [!note]
> `requestId` must a **non-null positive integer** number and can be the same for all action sent (but for trace, I recommande to use a different `requestId` for each action).