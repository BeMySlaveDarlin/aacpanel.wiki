# Dictation into the composer

It is **off** until it is turned on for the device, in **Settings → This
device**. The microphone
belongs to a browser and not to an account, so a phone that dictates and a desk
that does not is an ordinary arrangement. The switch asks for the microphone
once, at the moment it goes on, rather than in the middle of the first press.

## There is no second button

With nothing to send, the send button is a switch: one press starts listening,
the next stops it, and what was heard stays in the field to be read over before
it goes.

With words already in the field it is the send button — a press sends, and only
a press **held** talks, until the finger comes off.

Either way what is heard lands after what is already written.

## Where the sound goes

The recognition is the browser's own, and in Chrome that means the recording
goes to Google. It is the one thing a page of the panel sends off the machine,
the switch says so before it is flipped, and nothing turns it on for you. The
panel's own traffic out is the push service carrying notifications, the model
catalogue of each account, read from the Anthropic API with that account's
token, and the probes of the external services it watches — liveness checks
without a login.

Recognition is not done on the host because that is a model running on the
machine the panel is watching — a different feature with a different price.
Where such a model runs in a container of its own, the panel takes its words
over a socket of its own — see
[Network and access](Network-and-access#a-socket-for-voice-input).
