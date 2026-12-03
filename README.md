# Cabin Fit

Your airline's cabin bag allowance, drawn at real size on your floor. Scan your
bag with the camera and see which airlines it passes — at home, instead of at
the gate.

**Live:** https://shivanshnigam123-ai.github.io/cabin-fit/

Built for Android (WebXR + ARCore). Open in Chrome on an Android phone with
Google Play Services for AR installed.

## What it does

- **Airline cage** — a sizer cage at the exact allowance for 12 carriers
  (IndiGo, Air India, Akasa, SpiceJet, AI Express, Emirates, Qatar, Singapore,
  Lufthansa, British Airways, Ryanair, plus a personal item).
- **Live scan** — uses the ARCore depth camera. Points accumulate into a
  world-space voxel grid as you walk around the bag, and a minimum-area
  rectangle is fitted to the footprint. Walking matters: a depth camera only
  sees the faces pointed at it, so one viewpoint under-reads depth.
- **Mark corners** — a four-tap fallback for phones without depth support.
  Two front corners give width and orientation, a third gives depth, and
  aiming at the top front edge gives height.
- **Check all airlines** — one measurement, pass or fail against every allowance.

Dimensions include wheels and handles. Size is only half the rule — weight is
the other half, and no phone can weigh a bag.

## Design

Built on the design system from the Rapido captain-onboarding project:
white-dominant, Poppins, one yellow action per screen at the bottom, and green
reserved for done.

Limits checked November 2026 against airline baggage pages. Airlines change
these, so confirm before flying.
