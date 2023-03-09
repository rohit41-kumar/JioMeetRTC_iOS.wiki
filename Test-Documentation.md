# Core SDK Documentation

## Install the SDK

You can install JioMeet Core SDK either via Cocoapods or Swift Package Manager.

### Install Via Cocoapods

Please add `JioMeetCoreSDK_iOS` pod to your podfile and run `pod install --repo-update` command.

```ruby
target 'Your_App_Name' do
  use_frameworks!
  # Other Pods
  pod 'JioMeetCoreSDK_iOS'
end
```

### Install Via Swift Package Manager

Please use `https://github.com/JioMeet/JioMeet-SDK-iOS.git` to add JioMeet SDK as package source.


## Project Settings

### Info.plist Changes

Please add below permissions keys to your `Info.plist` file with proper description.

```swift
<key>NSCameraUsageDescription</key>
<string>Allow access to camera for meetings</string>
<key>NSMicrophoneUsageDescription</key>
<string>Allow access to mic for meetings</string>
```

### Enable Background Mode

Please enable `Background Modes` in your project `Signing & Capibilities` tab. After enabling please check box with option `Audio, Airplay, and Pictures in Pictures`. If you don't enables this setting, your mic will be muted when your app goes to background.


## Join Meeting

### Create Meeting Data

First create `JMJoinMeetingData` type object. Following are the properties of this object.

| Property Name | Type  | Description  |
| ------- | --- | --- |
| meetingId | String | Meeting ID of the meeting user is going to join. |
| meetingPin | String | Meeting PIN of the meeting user is going to join. |
| displayName | String | Display Name with which user is going to join the meeting. |

```swift
let joinMeetingData = JMJoinMeetingData(
    meetingId: "9680763133",
    meetingPin: "1tKzt",
    displayName: "John Appleased"
)
```

### Create Meeting Configuration

Create a `JMJoinMeetingConfig` type object. Following are the properties of this object.

| Property Name | Type  | Description  |
| ------- | --- | --- |
| userRole | JMUserRole | Role of the user in the meeting. Possible values are `.host`, `.speaker`, `.audience`. If you are assigning `.host` value, please pass the token in its argument. |
| isInitialAudioOn | Bool | Initial Audio State of the user when user joins the meeting. If meeting is hard muted by a host, initial audio state will be muted and this setting will not take place. |
| isInitialVideoOn | Bool | Initial Video State of the user when user joins the meeting. |

```swift
let joinMeetingConfig = JMJoinMeetingConfig(
    userRole: .host(hostToken: "MD5hQxGAwjW2"),
    isInitialAudioOn: true,
    isInitialVideoOn: true
)
```

### Join Meeting with data and config

After creating `JMJoinMeetingData` and `JMJoinMeetingConfig` objects, call `joinMeeting` method of `JMClient` instance.

Following are the arguments of `joinMeeting` method.

| Argument Name | Type  | Description  |
| ------- | --- | --- |
| data | JMJoinMeetingData | Meeting Data which include meeting id, pin and user display name. |
| config | JMJoinMeetingConfig | Meeting Configuration which include user role, mic and camera initial states. |
| delegate | JMClientDelegate? | A class conforming to `JMClientDelegate` protocol.  |


```swift
JMClient.instance.joinMeeting(
    data: joinMeetingData,
    config: joinMeetingConfig,
    delegate: self
)
```

## Meeting Controls and Helper Methods

Below All Methods will be called via SDK `JMClient` singleton instance.

### Get Local User

**Summary**

This method returns Local user object in a meeting.

**Declaration**
```swift
func getMeetingLocalUser() -> JMMeetingUser 
```

**Important**

Please call this method only when local user has joined meeting successfully.

### Get Remote Users

**Summary**

This method returns all remote users objects in a meeting.

**Declaration**
```swift
func getMeetingRemoteUsers() -> [JMMeetingUser]
```

**Important**

Please call this method only when local user has joined meeting successfully.


### Get All Users

**Summary**

This method returns all users objects in a meeting.

**Declaration**
```swift
func getMeetingUsers() -> [JMMeetingUser]
```

**Important**

Please call this method only when local user has joined meeting successfully.


### Subscribe/Unsubscribe Remote User Audio

**Summary**

This method subscribe or unsubscribe a remote User's audio Stream

**Declaration**
```swift
func subscribeRemoteUserAudio(uid: String, isSubscribe: Bool)
```

**Important**

When a remote user joins the meeting, by default you will not be able to hear his audio. You need to subscribe his audio by calling above method with `isSubscribe` value as `true`.

**Parameters**
| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| uid | String | UID of remote user. |
| isSubscribe | Bool | Wether to Subscribe Remote User's Audio or not. | 


### Subscribe/Unsubscribe Remote User Video

**Summary**

This method subscribe or unsubscribe a remote User's Video Stream

**Declaration**
```swift
func subscribeRemoteUserVideo(uid: String, isSubscribe: Bool)
```

**Important**

When a remote user joins the meeting, by default you will not be able to observe his video stream. You need to subscribe his video stream by calling above method with `isSubscribe` value as `true`. This methos is helpful in scenarios when there are lot of users in meeting but you want to display video tiles of only few users. It will reduce app resource utilisation and network bandwidth also.

**Parameters**
| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| uid | String | UID of remote user. |
| isSubscribe | Bool | Wether to Subscribe Remote User's Video or not. | 


### Mute/Unmute Local Audio

**Summary**

This method mute or unmute local user Audio.

**Declaration**
```swift
func muteLocalAudio(isMute: Bool)
```

**Important**

Please not if you are a normal user and host has done hard audio mute, you will not be able to unmute yourself. Please check wether room is hard muted or not before unmuting yourself.

**Parameters**
| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| isMute | Bool | Mute or Unmute Audio. |

**Usage Example**
```swift
JMClient.instance.muteLocalAudio(isMute: true)
```

### Mute/Unmute Local Video

**Summary**

This method mute or unmute local user Video.

**Declaration**
```swift
func muteLocalVideo(isMute: Bool)
```

**Parameters**
| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| isMute | Bool | Mute or Unmute Video. |

**Usage Example**
```swift
JMClient.instance.muteLocalVideo(isMute: false)
```

### Switch Camera

**Summary**

Switches between front and rear cameras.

**Declaration**
```swift
func switchCamera()
```

**Usage Example**
```swift
JMClient.instance.switchCamera()
```

### Raise Hand

**Summary**

Raise Local user hand in meeting.

**Declaration**
```swift
func raiseHand()
```

**Usage Example**
```swift
JMClient.instance.raiseHand()
```

### Lower Hand

**Summary**

Lower Local user hand in meeting.

**Declaration**
```swift
func lowerHand()
```

**Usage Example**
```swift
JMClient.instance.lowerHand()
```

### Hard Mute/Unmute User's Audio

**Summary**

This method do hard audio mute of all participants in meeting.

**Important**

This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is hard audio muted, only host and co-host will be able to unmute themselves.

**Declaration**
```swift
func hardMuteUnmuteParticipantsAudio(isMute: Bool)
```

**Parameters**
| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| isMute | Bool | Wether hard mute is enabled or not. |

**Usage Example**
```swift
JMClient.instance.hardMuteUnmuteParticipantsAudio(isMute: true)
```

### Soft Mute Users Audio

**Summary**

This method do soft audio mute of all participants in meeting.

**Important**

This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is soft audio muted, all participants audio will be muted. Users can unmute themselves.

**Declaration**
```swift
func softMuteParticipantsAudio()
```

**Usage Example**
```swift
JMClient.instance.softMuteParticipantsAudio()
```

### Lowers All Users Hands

**Summary**

This method lowers all raised hands in the meeting.

**Important**

This method should be called only by Host or Co-host. If any normal user try to perform this you will get error.

**Declaration**
```swift
func lowerAllParticipantsHands()
```

**Usage Example**
```swift
JMClient.instance.lowerAllParticipantsHands()
```


## Observe Meeting Events

The methods of `JMClientDelegate` will be triggered by JioMeet SDK to notify updates happening in the meeting like user join/leave meeting, mic/video status updates of local and remote users, etc.

Following are the methods of `JMClientDelegate` protocol

### User Failed to join the meeting

**Summary**

Triggered when Local User Failed to join a meeting due to some error.

**Declaration**

```swift
func didUserFailedToJoinMeeting(error: JMMeetingJoinError)
```

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| error | JMMeetingJoinError | Error Occurred when user try to join a meeting. |


### User Joined Meeting Successfully

**Summary**

Triggered when Local User Successfully joined a meeting.

**Declaration**

```swift
func didUserJoinedMeeting(meeting: JMMeeting, user: JMMeetingUser)
```

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Meeting Object which User joined. |
| user | JMMeetingUser | User information like display name, mic state, video state, video track view, etc. |


### Local User Audio Status Update

**Summary**

Triggered when Local User Audio State is changed.

**Declaration**

```swift
func didUserMicStatusChanged(meeting: JMMeeting, user: JMMeetingUser, isMuted: Bool)
```

**Discussion**

Update your UI and properties either on the basis of isMuted property or isAudioMuted of user parameter.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Local User Information. |
| isMuted | Bool | Audio Muted or not. |


### Local User Video Status Update

**Summary**

Triggered when Local User Video State is changed.

**Declaration**

```swift
func didUserVideoStatusChanged(meeting: JMMeeting, user: JMMeetingUser, isMuted: Bool)
```

**Discussion**

Update your UI and properties either on the basis of isMuted property or isVideoMuted of user parameter.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Local User Information. |
| isMuted | Bool | Video Muted or not. |


### Local User Hand Raise Status Update

**Summary**

Triggered when Local User Hand Raise State is changed.

**Declaration**

```swift
func didUserHandRaiseStatusChanged(meeting: JMMeeting, user: JMMeetingUser, isRaised: Bool)
```

**Discussion**

Update your UI and properties either on the basis of isRaised property or isHandRaised of user parameter.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Local User Information. |
| isRaised | Bool | Hand Raised or not. |


### Remote User Joined Meeting

**Summary**

Triggered when a remote Users Joined a meeting.

**Declaration**

```swift
func didRemoteUserJoinMeeting(meeting: JMMeeting, user: JMMeetingUser)
```

**Discussion**

By default, remote user’s video and audio will be muted for local user. You need to subscibe his audio and video streams by calling `subscribeParticipantAudio` and `subscribeParticipantVideo` methods of `JMClient` instance.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Remote User Information. |


### Remote User Audio Status Update

**Summary**

Triggered when a remote Users Mic state is updated.

**Declaration**

```swift
func didRemoteUserMicStatusChanged(meeting: JMMeeting, user: JMMeetingUser, isMuted: Bool)
```

**Discussion**

This event, will be triggered when either remote user mute/unmute his audio or when local user subscribe or unsubscribe respective remote user audio stream

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Remote User Information. |
| isMuted | Bool | Audio Muted or not. |


### Remote User Video Status Update

**Summary**

Triggered when a remote Users Video state is updated.

**Declaration**

```swift
func didRemoteUserVideoStatusChanged(meeting: JMMeeting, user: JMMeetingUser, isMuted: Bool)
```

**Discussion**

This event, will be triggered when either remote user mute/unmute his video or when local user subscribe or unsubscribe respective remote user video stream.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Remote User Information. |
| isMuted | Bool | Video Muted or not. |


### Remote User Hand Raise Status Update

**Summary**

Triggered when a remote Users Hand Raised State is updated.

**Declaration**

```swift
func didRemoteUserHandRaiseStatusChanged(meeting: JMMeeting, user: JMMeetingUser, isRaised: Bool)
```

**Discussion**

This event, will be triggered when either remote user lowers his hand or a host/co-host lowered participant hand

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Remote User Information. |
| isRaised | Bool | Hand Raised or not. |


### Remote User Left Meeting

**Summary**

Triggered when a remote Users leaves the meeting.

**Declaration**

```swift
func didRemoteUserLeftMeeting(meeting: JMMeeting, user: JMMeetingUser)
```

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| user | JMMeetingUser | Remote User who left meeting. |


### Host Enable Hard Audio Mute

**Summary**

Triggered When a Host/Co-Host Enables Hard Audio Mute

**Declaration**

```swift
func didHostEnableHardAudioMute(meeting: JMMeeting, host: JMMeetingUser?)
```

**Discussion**

When a room is hard audio muted, all participants audio will be muted. Only Host or Co-hosts can unmute themselves. If any participants who is not a host or co-host try to unmute himself when hard mute is enabled, Error Delegate method will be triggered.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| host | JMMeetingUser | Host user who perform this action. |


### Host Disable Hard Audio Mute

**Summary**

Triggered When a Host/Co-Host Disable Hard Audio Mute.

**Declaration**

```swift
func didHostDisabledHardAudioMute(meeting: JMMeeting, host: JMMeetingUser?)
```

**Discussion**

Once hard audio mute is disabled, participants can unmute themselves.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| host | JMMeetingUser | Host user who perform this action. |


### Host Enable Soft Audio Mute

**Summary**

Triggered When a Host/Co-Host Enable Soft Audio Mute.

**Declaration**

```swift
func didHostEnableSoftAudioMute(meeting: JMMeeting, host: JMMeetingUser?)
```

**Discussion**

When a room is soft audio muted, all participants audio will be muted. Participants can unmute themselves.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| host | JMMeetingUser | Host user who perform this action. |


### Host Lowers all Raised Hands

**Summary**

Triggered When a Host/Co-Host lower all raised hands.

**Declaration**

```swift
func didHostLowerAllRaisedHands(meeting: JMMeeting, host: JMMeetingUser?)
```

**Discussion**

When this event occurs, all participants hands will be lowered.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |
| host | JMMeetingUser | Host user who perform this action. |


### Meeting Data Refreshed

**Summary**

Triggered Periodically after 25 Seconds or When App switch state from inactive to active state or When your connection is restored if it was disconnected.

**Declaration**

```swift
func didMeetingDataRefreshed(meeting: JMMeeting)
```

**Discussion**

Use this to Refresh your current local meeting data and Update UI.

**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| meeting | JMMeeting | Current Joined Meeting Object. |


### Local User Leaves Meeting

**Summary**

Triggered when Local User leaves a meeting

**Declaration**

```swift
func didUserLeaveMeeting()
```

**Discussion**

Once local user left meeting, no more events will be notified by the SDK to your app. Please call below method to release all resources used by SDK.

```swift
JMClient.instance.delegate = nil
```


## Classes, Structs and Enums

Below is lists of all the definitions of Classes, Structs and the enums for iOS.

### JMJoinMeetingData

**Description** 

Meeting Join Data

**Declaration** 
```swift
public struct JMJoinMeetingData {
    public init(meetingId: String, meetingPin: String, displayName: String)
}
```
**Properties**

| Property Name | Type  | Description  |
| ------- | --- | --- |
| meetingId | String | Meeting ID of the meeting user is going to join. |
| meetingPin | String | Meeting PIN of the meeting user is going to join. |
| displayName | String | Display Name with which user is going to join the meeting. |


### JMUserRole

**Description** 

User Role in meeting.

**Declaration** 
```swift
public enum JMUserRole {
    case host(hostToken: String)
    case speaker
    case audience
}
```

**Values**

| Value Name  | Description  |
| ------- | --- |
| host(hostToken: String) | User role is Host. Please pass token in associated Value. |
| speaker | User Role is Speaker. User can send his Audio+Video Streams and also can see Remote Users Streams.  |
| audience | User Role is Audience. User cannot send his Audio+Video Streams. He can only see Remote Users Streams. |


### JMJoinMeetingConfig

**Description** 

Meeting Join Configurations like user role, initial audio and video state, etc.

**Declaration** 
```swift
public struct JMJoinMeetingConfig {
    public init(userRole: JioMeetCoreSDK.JMUserRole, isInitialAudioOn: Bool, isInitialVideoOn: Bool)
}
```

**Properties**

| Property Name | Type  | Description  |
| ------- | --- | --- |
| userRole | JMUserRole | Role of the user in the meeting.|
| isInitialAudioOn | Bool | Initial Audio State of the user when user joins the meeting. If meeting is hard muted by a host, initial audio state will be muted and this setting will not take place. |
| isInitialVideoOn | Bool | Initial Video State of the user when user joins the meeting. |


### JMMeetingJoinError

**Description** 

Error while joining meeting.

**Declaration** 

```swift
public enum JMMeetingJoinError {
    case invalidConfiguration
    case invalidMeetingDetails
    case meetingExpired
    case failedToRegisterUser
    case failedToJoinCall(errorMessage: String)
    case other(errorMessage: String)
}
```

**Values**

| Value Name  | Description  |
| ------- | --- |
| invalidConfiguration | SDK got Error in getting configurations. |
| invalidMeetingDetails | Providing Meeting ID or Pin is invalid.  |
| meetingExpired | Meeting has expired. |
| failedToRegisterUser | SDK Fails to register User for meeting due to some issue. |
| failedToJoinCall(errorMessage: String) | User fails to join call with some issue. Please check associated value for error message. |
| other(errorMessage: String) | Some Unknown issues occurred while joining meeting. Please check associated value for error message. |


### JMMeeting

**Description** 

Current Meeting Object

**Declaration** 
```swift
public struct JMMeeting {

    public let meetingID: String

    public let participants: [JioMeetCoreSDK.JMMeetingUser]

    public let localParticipant: JioMeetCoreSDK.JMMeetingUser

    public let remoteParticipants: [JioMeetCoreSDK.JMMeetingUser]

    public let isHardAudioMute: Bool
}
```

**Properties**

| Property | Type  | Description  |
| ------- | --- | --- |
| meetingID | String | Meeting ID. |
| participants | [JMMeetingUser] | All Users in meeting (Local + Remote). |
| localParticipant | JMMeetingUser | Local User Object. |
| remoteParticipants | [JMMeetingUser] | Remote Users Objects. |
| isHardAudioMute | Bool | Is Current Meeting Hard Audio Muted. |


### JMMeetingUser

**Description** 

Meeting User Object

**Declaration** 
```swift
public class JMMeetingUser {

    public let uid: String

    public var userId: String

    public var displayName: String

    public var isHost: Bool

    public var isCohost: Bool

    public var isSpeaker: Bool

    public var isAudioMuted: Bool

    public var isVideoMuted: Bool

    public var isHandRaised: Bool

    public var isLoudest: Bool

    public var isHardAudioMuted: Bool

    public var isSharingScreen: Bool

    public var videoStreamView: UIView?
}
```

**Properties**

| Property | Type  | Description  |
| ------- | --- | --- |
| uid | String | User Uid. |
| userId | String | User's user id. |
| displayName | String | Display Name of the User. |
| videoStreamView | UIView? | User's Video Stream View. Add this view to your screen View. For e.g in CollectionView Cell |
| isHost | Bool | Is User is host in meeting. |
| isCohost | Bool | Is User is a co-host in meeting. |
| isSpeaker | Bool | Is User is a speaker or Audience. |
| isAudioMuted | Bool | Is User's Audio Muted or Not. |
| isVideoMuted | Bool | Is User's Video Muted or Not. |
| isHandRaised | Bool | Is User's Hand Raised or Not.. |
| isLoudest | Bool | Is User's Volume is highest in meeting. |
| isHardAudioMuted | Bool | Is User's Audio is Hard Muted. |
| isSharingScreen | Bool | Is User is Sharing Screen. |


### JMNetworkQuality

**Description**

Network quality in meeting

**Declaration**
```swift
public enum JMNetworkQuality : Int {
    case goodExperience
    case lowQuality
    case audioOnly
    case detecting
}
```

**Values**

| Value Name  | Description  |
| ------- | --- |
| goodExperience | Network quality is good and stable. |
| lowQuality | Network quality is not good. User will get low resolution video streams of remote users.  |
| audioOnly | Network quality is very bad. User can unsubscribe all remote video streams and only subscibe remote audio streams until network got restored to good.  |
| detecting | Network quality in unknown |