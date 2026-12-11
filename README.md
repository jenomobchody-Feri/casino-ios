# iOS example: self-exclusion check

Here is a iOS project in Swift that handles this case. Checks guests at the door against the self-exclusion list.

Entry capture, one match, and the probe image is deleted straight after the call.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Gotchas

The engine calls are slow enough that they should never run on the main queue.

Fixes and questions are welcome. Open an issue if something breaks.
