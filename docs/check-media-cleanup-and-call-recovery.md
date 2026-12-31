# Check media cleanup and call recovery

## Verify microphone mute

In a connected test call toggle mute twice using an agreed synthetic sound source.

Check the remote audio changes while the video stream continues. Restore the initial state.

## Verify camera toggling

Disable video during a staging call and enable it again.

Check audio continues and the remote client receives one current video stream after recovery.

## Check capture release

End a call with no other capture sessions open and inspect the browser capture indicator.

Check both clients release the media devices after teardown. Record any lingering indicator separately.
