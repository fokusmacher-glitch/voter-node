# Node liveness: Registration liveness

Here is a Node liveness project in JavaScript that handles this case. Checks that someone registering online is physically in front of the camera.

A short live capture, then a liveness verdict. Printed photos and screen replays should fail.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Setup

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

Feel free to copy any of this into your own project.
