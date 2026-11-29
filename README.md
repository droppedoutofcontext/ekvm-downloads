# ekvm

Switch a Samsung Smart Monitor between a Mac and a Windows PC with **Control–Option–3** on the Mac. Video input changes go over HDMI-CEC.

[Download the macOS beta](https://github.com/droppedoutofcontext/ekvm-downloads/releases/tag/v0.2.0-beta.1) · [Report compatibility or request support](https://github.com/droppedoutofcontext/ekvm-downloads/issues/new)

The beta is built for Apple silicon with macOS 14.4 or later and a CEC-capable HDMI connection. The tested setup is a MacBook Pro M4 Pro on macOS 26.2 and Samsung M7 LS32AM700UIXCI. Other Mac and display combinations may behave differently.

1. Open the DMG and drag **ekvm** into **Applications**.
2. Connect the Mac and PC to HDMI 1 and 2 and enable HDMI-CEC on the display (Anynet+ on Samsung).
3. Open **ekvm**, choose the Mac's HDMI input, and press **Control–Option–3** twice to check both directions.

The beta is ad hoc signed. If macOS stops the first launch, [Apple documents how to allow this individual app](https://support.apple.com/en-us/102445). Python is bundled.

When reporting results, include the Mac model, macOS version, display model, HDMI connection or adapter and whether each direction worked.
