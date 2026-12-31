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

## Check conversation navigation

Leave the call view during a test and return to the conversation.

Compare the overlay and actual connection state. Look for duplicate incoming handlers or stale previews.

## Repeat a completed call

Complete two short calls in sequence between the same test peers.

Verify the second call has fresh controls and a single remote stream. Ending it should clear both clients again.
