# Teams - Event - Meeting Update

A websocket event received from Teams (server).

This event indicate the current Teams meeting state.

## Body

```json
{
	"meetingUpdate": {
		"meetingPermissions": {
			"canReact": true,
			"canToggleVideo": true,
			"canToggleMute": true,
			"canToggleHand": true,
			"canToggleShareTray": true,
			"canLeave": true,
			"canToggleBlur": true,
			"canStopSharing": true,
			"canPair": true
		},
		"meetingState": {
			"isMuted": false,
			"isRecordingOn": false,
			"isVideoOn": false,
			"hasUnreadMessages": false,
			"isHandRaised": false,
			"isSharing": false,
			"isInMeeting": false,
			"isBackgroundBlurred": false
		}
	}
}
```

### Meeting Permissions

| Property | Description | Type |
| ---------- | ------------ | ----- |
| `canReact` | If the user can perform reactions in the meeting | `boolean` |
| `canToggleVideo` | If the user can activate his camera in the meeting | `boolean` |
| `canToggleMute` | If the user can activate his microphone in the meeting | `boolean` |
| `canToggleHand` | If the user cans raise his hand in the meeting | `boolean` |
| `canToggleShareTray` | If the user can share his screen in the meeting | `boolean` |
| `canLeave` | If the user can leave the meeting or stay for all his live | `boolean` |
| `canToggleBlur` | If the user can toggle the blur effect in his camera background in the meeting | `boolean` |
| `canToggleChat` | If the user can toggle the chat in the meeting | `boolean` |
| `canStopSharing` | If the user can stop sharing his screen in the meeting | `boolean` |
| `canPair` | If the user can pair another device in the meeting | `boolean` |

### Meeting State

| Property | Description | Type |
| ---------- | ------------ | ----- |
| `isMuted` | If the user is currently muted in this meeting | `boolean` |
| `isRecordingOn` | If the user is currently on recording this meeting | `boolean` |
| `isVideoOn` | If the user have currently his webcam enable in this meeting | `boolean` |
| `hasUnreadMessages` | If the user has unread messages in this meeting chat | `boolean` |
| `isHandRaided` | If the user have currently his hand up in this meeting | `boolean` |
| `isSharing` | If the user is currently on sharing his screen in this meeting | `boolean` |
| `isInMeeting` | If the user is currently in a meeting | `boolean` |
| `isBackgroundBlurred` | If the user has a background blur effect applied in this meeting | `boolean` |
