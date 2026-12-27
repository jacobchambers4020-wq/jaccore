# JACCORE Sunset Edition

Project handoff for Claude. This brief records design goals. Inspect the current branch for actual implementation before making changes. Preserve any existing prototype and artwork.

## Wearable
A slim forearm sleeve with two smooth touchscreens, one on top and one underneath. Use sunset orange and black. Jacci is an original monkey mascot wearing a straw hat. Animate Jacci popping up on wake and offer reduced motion.

The hinged clamshell should include a quick-release latch, sealing gasket and Bluetooth earpiece dock. Treat dimensions, fit, thermal limits, battery runtime and water resistance as unverified until tested. Keep hardware drawings and assumptions separate.

## First software milestone
Build or extend a mobile browser demo with two touch panels sharing one state. Show navigation on top while the underside provides controls. Simulate calls, messages, voice assistant and low battery alerts with fictional data. Label simulations clearly.

Test that accepting a call from either panel updates both, ending the call restores navigation, and dismissing a battery alert clears it on both panels. Document launch and test steps.

## Camera and accessibility
Add camera capture and photo import, text recognition, multilingual read-aloud and optional object lookup. Handle denied permissions and unavailable languages. Keep captures local by default and ask before sending images to an external service. Never commit credentials or personal data.
