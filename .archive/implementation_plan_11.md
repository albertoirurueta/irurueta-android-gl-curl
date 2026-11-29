# Implementation plan: Previous page appears with a delay in the left margin after a forward flip

## Task summary

When a page is flipped right-to-left with a touch gesture, the previous page does not show in the left margin until
`animationDurationTime` (300 ms) after the finger is lifted. Root cause: the touch-up ("finish the curl") animation in
`CurlRenderer.Observer.onDrawFrame` divides elapsed **nanoseconds** (`System.nanoTime()`) by `animationDurationTime`
in **milliseconds**, so the interpolation factor `t` is ~1e24 instead of 0..1. The curl position becomes `NaN`, the
curling mesh ends up with 0 vertices and disappears, nothing animates, and only when the timeout branch runs is the
curled mesh moved to the left page rect. The same code exists in both `CurlTextureView` (used by the demo) and
`CurlGLSurfaceView`, so both are fixed.

Approach chosen (decided here, no user input needed):
- Fix the unit mismatch by normalizing with `millisToNanos(animationDurationTime)`, and harden the surrounding code
  the issue lists: `millisToNanos` Int overflow, `animationDurationTime == 0`, non-finite curl input.
- Pace touch-up renders to the display with `View.postOnAnimation { requestRender() }` (usable from the GL thread,
  unlike `Choreographer.getInstance()`, which needs a Looper) instead of re-requesting a render synchronously from
  inside `onDrawFrame`, and guarantee a render after the mesh swap.
- Add unit tests that exercise the mid-animation branch (the gap that let this bug through) in both views.
- Both views are changed identically; their tests live in separate files, so they can be implemented in parallel.

Source: GitHub issue #11
Base branch: develop
Open clarifications: none

## Acceptance criteria coverage

| # | Criterion | Covered by tasks |
|---|---|---|
| 1 | "Fix the time units in the touch-up animation ... `t` must stay within `[0, 1]`" | Task 1, Task 2 |
| 2 | "Fix `millisToNanos` overflow" | Task 1, Task 2 |
| 3 | "Handle `animationDurationTime == 0`" | Task 1, Task 2 |
| 4 | "Make sure the left page is drawn in the margin for the whole flip" | Task 1, Task 2, Task 4 |
| 5 | "Guard against non-finite curl input" | Task 1, Task 2 |
| 6 | "Pace the touch-up animation and guarantee the final frame is shown" | Task 3, Task 4 |
| 7 | "Tests: add unit tests for both views that run the observer's `onDrawFrame` mid-animation" | Task 1, Task 2 |
| 8 | derived: the unreleased changelog / what's-new docs mention the fix | Task 5 |

## Current code state

Project type: android-library (`lib/` library module, `app/` Compose-free XML demo using `CurlTextureView`).
Gradle Kotlin DSL + version catalog, Robolectric JVM unit tests (JUnit 4, mockk, `getPrivateProperty` /
`setPrivateProperty` reflection helpers from irurueta-test-utils), JaCoCo, Dokka, Antora docs in `docs/`. No UI-quality
config (library, not a UI feature) and no accessibility impact.

- `lib/src/main/java/com/irurueta/android/gl/curl/CurlTextureView.kt` (extends `GLTextureView`) and
  `CurlGLSurfaceView.kt` (extends `GLSurfaceView`) are near-identical.
  - `observer.onDrawFrame()` (CurlTextureView lines ~193-273, CurlGLSurfaceView ~193-273): when `animate` is true it
    computes `currentTime = System.nanoTime()`; ends the animation when
    `currentTime >= animationStartTime + millisToNanos(animationDurationTime)` (swaps `pageCurl`/`pageLeft`/
    `pageRight`, updates `currentIndex`, resets `curlState`, `requestRender()`); otherwise interpolates
    `t = 1.0f - (currentTime - animationStartTime).toFloat() / animationDurationTime.toFloat()` (**bug**, line ~266),
    applies smoothstep, moves `pointerPos.pos` from `animationSource` toward `animationTarget` and calls
    `updateCurlPos(pointerPos)`.
  - `setCurlPos(curlPos, curlDir, radius)` (~line 1226) clamps against the page rect, normalizes `curlDir`,
    calls `pageCurl?.curl(...)` or `pageCurl?.reset()`, then `requestRender()` — this synchronous re-request on the GL
    thread makes the animation loop unthrottled.
  - `companion object`: `MILLIS_TO_NANOS = 1000000` (Int) and `millisToNanos(millis: Int)` =
    `(millis * MILLIS_TO_NANOS).toLong()` (**overflows** above ~2147 ms) — private, one copy per view.
  - `animationDurationTime` setter only requires `>= 0`.
- `CurlMesh.curl(...)` with NaN/huge inputs produces `verticesCountFront = 0`, so the page vanishes.
- Tests: `lib/src/test/java/com/irurueta/android/gl/curl/CurlTextureViewTest.kt` (5290 lines) and
  `CurlGLSurfaceViewTest.kt` (5352 lines). Existing `observer_onDrawFrameWhenAnimated...` tests only cover the
  "animation finished" branch (they leave `animationStartTime == 0`); none covers the interpolation branch.
  Pattern: `val observer: CurlRenderer.Observer? = view.getPrivateProperty("observer")`, then
  `view.setPrivateProperty("animate", true)` and `observer.onDrawFrame()`.
- Docs: `docs/modules/ROOT/pages/whats-new.adoc`; `CHANGELOG.md` has an `## [Unreleased]` section (Keep a Changelog).

## Implementation steps

### Group 1 — Core fix in both views (Parallelizable: yes — different source and test files)

- [x] Task 1. Fix the touch-up animation in `CurlTextureView` _(android)_ — CurlTextureView.kt + CurlTextureViewTest.kt; 184 tests pass in CurlTextureViewTest, full suite 419 pass, no new Lint issues (Detekt/Spotless/ktlint not wired); unit-test coverage not measurable (AGP/JaCoCo reports 0% module-wide under Robolectric, tooling fault).
  - [x] Task 1.1. In `lib/src/main/java/com/irurueta/android/gl/curl/CurlTextureView.kt`, change the observer's
    interpolation to use one unit: compute `val durationNanos = millisToNanos(animationDurationTime)` once, treat
    `durationNanos <= 0L` as "animation done" (takes the existing finish branch, avoiding division by zero), and
    use `1.0f - (currentTime - animationStartTime).toFloat() / durationNanos.toFloat()`, coerced to `0f..1f`.
  - [x] Task 1.2. Fix overflow: make `MILLIS_TO_NANOS` a `Long` (`1_000_000L`) and
    `millisToNanos(millis: Int): Long = millis.toLong() * MILLIS_TO_NANOS`.
  - [x] Task 1.3. In `setCurlPos(...)`, before any clamping, return after `pageCurl?.reset()` + `requestRender()`
    when `curlPos.x`, `curlPos.y`, `curlDir.x`, `curlDir.y` or `radius` is not finite (`isFinite()` / `isNaN()`),
    so bad input can never reach `CurlMesh.curl`.
  - [x] Task 1.4. In `CurlTextureViewTest.kt` add tests: (a) `observer_onDrawFrameWhenAnimatedMidAnimation_...` sets
    `animate = true`, `curlState = CURL_RIGHT`, `animationSource`/`animationTarget`, `animationStartTime =
    System.nanoTime() - millisToNanos(animationDurationTime) / 2` (25 %, 50 %, 75 % variants) and asserts after
    `observer.onDrawFrame()` that `pointerPos.pos` is finite and lies between source and target on x, and `animate`
    is still true; (b) `animationDurationTime = 0` finishes immediately with no exception and no NaN; (c) a duration
    above 2147 ms (e.g. 5000) does not finish early (guards the overflow); (d) non-finite input to the curl path
    leaves the mesh reset and does not throw. Delegate the test run to the `iru-gate-runner` agent with
    `Skill({skill: "iru-android-test", args: "CurlTextureViewTest"})`.
- [x] Task 2. Apply the same fix to `CurlGLSurfaceView` _(android)_ — CurlGLSurfaceView.kt + CurlGLSurfaceViewTest.kt; 184 tests pass in CurlGLSurfaceViewTest, full suite 419 pass, no new Lint issues; unit-test coverage not measurable (same JaCoCo/Robolectric fault).
  - [x] Task 2.1. Repeat Tasks 1.1-1.3 in `lib/src/main/java/com/irurueta/android/gl/curl/CurlGLSurfaceView.kt`
    (interpolation ~line 267, `MILLIS_TO_NANOS` / `millisToNanos` ~line 1673-1683, `setCurlPos` ~line 1226).
  - [x] Task 2.2. Add the Task 1.4 tests to `CurlGLSurfaceViewTest.kt`, then delegate the run to `iru-gate-runner`
    with `Skill({skill: "iru-android-test", args: "CurlGLSurfaceViewTest"})`.

### Group 2 — Render pacing and final frame (Parallelizable: no — edits the same files as Group 1 and depends on its fix)

- [x] Task 3. Pace touch-up renders to the display and guarantee the final frame _(android)_
  - [x] Task 3.1. In both views, replace the synchronous `requestRender()` at the end of `setCurlPos` with a helper
    `requestRenderPaced()`: when `animate` is true call `postOnAnimation { requestRender() }` (safe from the GL
    thread, ties rendering to the next display frame); otherwise keep a direct `requestRender()` so drag-follow
    stays immediate.
  - [x] Task 3.2. In the observer's finish branch, after swapping meshes and resetting state, request a render
    through `postOnAnimation` as well as the existing direct request, so the frame containing the swapped left page
    is always produced after the loop stops.
  - [x] Task 3.3. Update existing tests that assert `requestRender()` behaviour if they break (use
    `Shadows`/`mockk spyk` the way neighbouring tests do), and add a test that during an animation frame the paced
    path is used (verify `postOnAnimation`-based request does not render synchronously). Run both test classes via
    `iru-gate-runner` (`iru-android-test`).
    - Done: CurlTextureView.kt, CurlGLSurfaceView.kt (requestRenderPaced used for all renders in setCurlPos; finish branch also posts via postOnAnimation); tests in CurlTextureViewTest/CurlGLSurfaceViewTest (426 lib tests pass). Coverage not measurable (JaCoCo reports 0% under Robolectric); Lint: 0 issues in scope, Detekt/ktlint not wired.

### Group 3 — Verification and documentation (Parallelizable: yes — independent of each other, both need Groups 1-2)

- [x] Task 4. Verify the left margin fills continuously on a device/emulator _(android)_
  - [x] Task 4.1. Install the demo (`./gradlew :app:installDebug`), swipe right-to-left on page 0 and then page 1
    while screen-recording (`adb shell screenrecord`), and confirm frame by frame that the previous page is in the
    left margin from the end of the flip, with no empty/stale frames (issue #11 measured ~282 ms gaps before the fix).
  - [x] Task 4.2. Repeat a left-to-right flip and a `setSmoothCurrentIndex` page jump to check there is no
    regression; record the result in the PR description.
    - Result (2026-11-29, screen recordings analysed frame by frame): Pixel 7a and Pixel_10 emulator, two forward
      flips and one backward flip. The left margin fills during the fold and stays filled; no empty or stale frames
      (before the fix: ~282 ms gaps on the Pixel 7a, final frame never shown on the emulator). Backward flip is
      unaffected. The `setSmoothCurrentIndex` page jump was not exercised on a device (the demo has no control for
      it); it is covered by unit tests only.
- [x] Task 5. Update changelog and docs
  - [x] Task 5.1. Add a `### Fixed` entry under `## [Unreleased]` in `CHANGELOG.md`: the previous page now appears in
    the left margin immediately after a forward flip (touch-up animation time units, overflow, zero duration,
    non-finite input, paced rendering).
  - [x] Task 5.2. Mirror it in `docs/modules/ROOT/pages/whats-new.adoc` (Unreleased/next section) via
    `/iru-update-docs`, and run the Antora build check if the docs pipeline is available.
