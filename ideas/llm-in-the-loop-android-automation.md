# LLM-in-the-loop Android automation

Status: idea (2026-12-06, mio). Not a plan; a design seed for discussion.

## Problem

Two existing routes for driving Android from an agent are both poor fits:

- **Hierarchy-based automation (uiautomator dump)** is slow. A dump serialises
  the whole accessibility tree to XML on every call; on a complex screen one
  dump can take seconds, and the model is poll-based, so even "did anything
  change?" costs a full fetch. In a step-by-step agent loop, most of the
  wall-clock time becomes dump time.
- **Human-in-the-loop remote operation** (screen sharing over scrcpy/noVNC,
  a human tapping through dialogs and sign-in prompts) works but does not
  scale: it needs the human present for every exception, and the remote
  screen is a poor interface for small targets such as confirmation numbers.

## Idea

Replace the human in the loop with a multimodal LLM, and make the loop
vision-first:

```
screenshot -> perception -> LLM decision -> coordinate action -> screenshot (verify)
```

- **Eyes**: screenshots only, via `adb screencap` or the scrcpy stream.
  No hierarchy dump on the main path.
- **Hands**: coordinate input via adb (tap / swipe / keyevent). This matches
  how a human operates the device and works on screens where no hierarchy
  exists (games, WebViews, system dialogs).
- **Perception layer**: the raw screenshot is not handed to the LLM as-is.
  An OmniParser-style pass detects icons and text (OCR), and produces a
  set-of-marks image (numbered elements) plus an element list. The LLM
  selects an element number instead of guessing raw pixel coordinates,
  which removes the weakest link of vision agents (grounding error).
- **Grounding option**: where numbered marks are not enough, a GUI-specific
  vision model (e.g. UI-TARS) can produce coordinates directly, with the
  general LLM kept for planning.
- **Decision layer**: the multimodal LLM plans, acts one step, then reads
  the next screenshot to verify the result against the expectation. On
  mismatch it replans or recovers instead of blindly continuing. Cheap
  steps can run on a smaller model; the large model is for planning and
  exception handling.
- **Distillation**: once a flow succeeds end-to-end, record it and distil
  the stable parts into deterministic form — OpenCV template matching
  (Airtest-style) or a plain coordinate script. The LLM is then invoked
  only for first encounters and unexpected screens. This is the same
  accumulate-the-tool principle as conductor: first run builds the tool,
  later runs are seconds.

## Candidate parts

- **Airtest** (NetEase): screenshot + OpenCV template matching automation
  for Android; the natural implementation of the distilled fast path.
- **OmniParser** (Microsoft): screenshot parsing into marked elements for
  LLM consumption.
- **UI-TARS** (ByteDance): vision-language model trained for GUI control;
  direct coordinate grounding.
- **Mobile-Agent / AppAgent**: reference implementations of multimodal-LLM
  phone agents (tool-using perception; explore-then-execute).
- **AndroidWorld** (Google): benchmark environment; the yardstick if we
  want to measure loop quality instead of judging by feel.

## Fit with this repo

The interactive Actions sessions in this repo (flutter-interactive-spike,
google-ai-interactive) already provide the substrate: an emulator on a
runner, reachable over SSH/tailnet, with adb available. An LLM-in-the-loop
driver would run on the VM side against that emulator, with no change to
the session workflows themselves. It also complements the Flutter loop:
golden tests verify our own app's screens deterministically, while this
loop handles third-party apps and system UI that no test harness owns.

## Open questions

- Perception: set-of-marks (OmniParser-style) vs dedicated grounding model
  (UI-TARS-style) vs both, and what each costs per step in latency/tokens.
- How much of the accessibility hierarchy to keep as an auxiliary signal
  (e.g. one-shot attribute checks for a known element) without returning
  to dump-driven polling.
- Where the loop lives: a subcommand beside conductor's eyes/hands model,
  or a standalone driver in this repo.
- Evaluation: adopt a subset of AndroidWorld tasks as the regression set,
  or judge on our own recurring flows (sign-in, install, settings).
- Boundaries: sign-in and account prompts stay human-approved; the loop
  prepares and reads screens but does not receive credentials in chat.
