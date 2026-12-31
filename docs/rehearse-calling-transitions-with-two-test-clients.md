# Rehearse calling transitions with two test clients

## Prepare isolated call peers

Use two consenting test accounts in separate browser profiles on a staging instance. Open the same conversation.

Verify the displayed caller and recipient before starting a test call. Use synthetic media where available.

## Observe an audio invitation

Start an audio call between the test profiles and pause before accepting.

Compare outgoing and incoming indicators. Neither client should claim a connected call yet.

## Check a declined invitation

Decline an incoming staging call and observe both clients.

The outgoing ringing state should end. A later invitation should be distinguishable from the declined one.

## Trace successful video setup

Accept a video call on the second client and observe both previews.

Check local and remote video are distinguishable and that the connected state agrees on both peers.

## Check caller cancellation

End a test call before the recipient answers.

Confirm the incoming invitation disappears and a delayed interaction cannot reopen the ended session.
