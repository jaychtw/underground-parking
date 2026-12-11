# Game Design Document & Build Prompt: Underground Parking Lot Maze (`地下停車場：路考`)

Copy and paste the specification below directly into Neon to generate the playable single-file web prototype.

---

## 1. Build Prompt & Technical Architecture

Build a complete, self-contained, single-file HTML5 3D browser game (`index.html`) using **Three.js** (via CDN) and the **Web Audio API** for procedural sound synthesis. Do not rely on external image, 3D model, or audio URLs—generate all signage, floor markings, decals, and sound effects procedurally via HTML5 `<canvas>` textures and Web Audio oscillators/noise buffers.

### Core Design & UI Constraints
* **Bilingual Support (`EN | 繁體中文`):** Include an instant language toggle on the title overlay and pause/HUD corner. Switching languages updates all UI labels, PA subtitles, and end-screen text dynamically. Keep physical environmental textures (road stencils, wall signs, pillar codes) in authentic Taiwanese Traditional Chinese (`停`, `出口`, `速限 15`, `請開大燈`, `B1`–`B4`) regardless of UI language.
* **Diegetic & Minimalist UI:** Avoid generic dark-mode dashboard cards, rounded SaaS boxes, or emoji icons. Keep HUD elements minimal and integrated with the driving experience: a compact top-center PA subtitle bar, a subtle active-test countdown timer when a test window is open, and small minimalist keybind prompts.
* **First-Person Cockpit View:** Render the interior frame of a sedan—windshield with A-pillars, hood edge, animated steering wheel, dashboard speedometer (`km/h`), blinking left/right turn-signal indicators, headlight status icon, and functional rearview and side mirrors (using secondary low-res render targets or planar reflections so the player can see behind the car).
* **Controls:**
  * `W` / `Up Arrow`: Accelerate
  * `S` / `Down Arrow`: Brake / Reverse
  * `A` / `D` or `Left` / `Right Arrow`: Steer (tuned for responsive low-speed garage maneuvering at 10–25 km/h)
  * `Q` / `Z`: Left Turn Signal (`左方向燈`)
  * `E` / `X`: Right Turn Signal (`右方向燈`)
  * `L` / `F`: Toggle Headlights (`大燈`)
  * `R`: Manual reposition to current test start

---

## 2. Setting, Atmosphere & Environmental Landmarks

The game takes place inside a dimly lit Taiwanese multi-level concrete basement parking garage (`地下停車場`).

* **Architectural Details:**
  * **Flooring:** Dark green epoxy coating with subtle specular reflection, painted white parking bay lines, directional lane arrows, and speed-bump strips.
  * **Columns:** Square concrete pillars wrapped in yellow-and-black diagonal hazard stripes (`防撞條`) with floor/bay stencils (`B1-01`, `B1-02`, etc.).
  * **Props & Fixtures:** Overhead exposed ventilation ducts, rows of cool-white fluorescent tube lights (with occasional subtle flicker), parked sedans, orange traffic cones (`三角錐`), corner convex blind-spot mirrors (`廣角鏡`), and mechanical two-tier metal parking lifts (`機械式車位`).
* **The `B1` to `B4` Architectural Shift:**
  * The garage is structured as a continuous looping circuit. Each time the player passes a test, the floor code stencils on the concrete pillars quietly tick downward (`B1` → `B2` → `B3` → `B4`) without the player ever driving down a ramp, placing the fourth and final test (`第四關`, playing on the Chinese homophone between `四` four and `死` death) on **B4**.

---

## 3. Game Loop & State Machine

1. **`TITLE`:** Camera sits inside the idling car in a lit parking bay facing a glowing red `出口` (Exit) sign down the lane. Player selects `EN` or `繁體中文` and clicks **Start / 開始路考**.
2. **`INTRO`:** As the player drives forward, a heavy electrical relay *clunk* echoes through the garage. The red `出口` sign buzzes out and vanishes behind a concrete wall. The overhead PA system crackles on and initiates the 4-test exam.
3. **`ACTIVE_TEST` (Tests 1 through 4):**
   * The PA announces the current test.
   * Bright yellow boundary lines (`黃色考驗區`) illuminate on the concrete floor ahead to mark the test zone clearly.
   * Passing a test triggers a soft confirmation chime, clears the current yellow zone, increments the pillar floor decal (`B1` → `B2` → `B3` → `B4`), and illuminates the next test zone further along the circuit.
4. **`FAIL_RESET` (Per-Test Reset):**
   * Failing a test immediately triggers a sharp Taiwanese road-test buzzer (`扣分蜂鳴聲`), a brief static/chromatic screen flash, and a randomized sarcastic PA voice/subtitle scolding.
   * After a 2.5-second pause, the car resets cleanly to the entry line of the **current** test's yellow zone (resetting speed to zero and resetting that test's timer/props).
5. **`EXIT_AUTOPLAY` (Bright Portal Ending):**
   * Upon passing Test 4 on `B4`, the red `出口` sign flickers back to life ahead, and the yellow-and-black striped barrier arm (`柵欄機`) rises automatically.
   * Player steering and pedal controls lock (`autoplay` takeover). The car smoothly steers toward the exit lane and climbs the steep concrete exit ramp.
   * Garage sound fades into a hollow, ringing silence. Instead of city streets at the top of the ramp, the exit opens into an overexposed, featureless white void/portal.
   * Just before the windshield washes out completely into pure white, the PA delivers the final sign-off, transitioning into the end screen with a **Play Again / 重新測驗** button.

---

## 4. Detailed Specifications for the Four Tests

| Test | Zone & Trigger | Pass Condition | Fail Condition | Horror & Visual Cue |
| :--- | :--- | :--- | :--- | :--- |
| **Test 1: Full Stop**<br>*(停車再開)* | Illuminated yellow box with a white painted `停` line. Entering the zone starts a **10.0s** countdown. | Bring vehicle speed to `0 km/h` inside the stop box and hold completely still for **1.2 seconds** before the timer expires. | Timer hits `0.0s`, or front bumper crosses past the `停` stop line without completing the 1.2s hold. | While stopped at the line, a dark silhouette shifts behind a concrete column reflected in the corner convex mirror (`廣角鏡`). |
| **Test 2: Turn Signal**<br>*(轉彎方向燈)* | Yellow approach lane leading into a forced 90-degree corner (alternate routes blocked by orange cones and a directional arrow). | Engage the matching left or right turn signal (`Q` or `E`) **before** steering/turning more than 15 degrees into the corner, and complete the turn. | Turning past 15 degrees into the corner without the correct turn signal blinking. | Checking the side or rearview mirror before turning reveals phantom headlights or a pale face in the blind spot. |
| **Test 3: Shadow Pedestrian**<br>*(禮讓行人)* | Yellow caution zone spanning a pillar-lined straightaway. | Brake and yield as a silent shadow pedestrian glides across the lane from behind a pillar, then drive cleanly through the zone. | Any collision between the car and the crossing shadow figure. | The pedestrian moves smoothly across the floor with zero footsteps, casting no shadow under the ceiling lights. |
| **Test 4: Total Blackout**<br>*(夜間開大燈 — 第四關 on B4)* | Entering the zone triggers a heavy breaker *clunk*; ceiling lights slam off section by section into pitch darkness. **10.0s** countdown begins. | Turn on the car's headlights (`L` or `F`) before the 10.0s timer reaches zero. | 10.0 seconds elapse with headlights still off, or the car crashes into a wall/pillar in the dark. | The instant headlights snap on, a ghostly figure stands inches from the hood in the high-beam cone for 0.6s, then vanishes on a light flicker. |

---

## 5. Complete Bilingual PA Script (`EN | 繁體中文`)

### System Announcements
* **Exam Intro:**
  * **EN:** `"Attention driver. Let's see if you're fit for the road. Test number one..."`
  * **繁體中文:** `「駕駛人請注意，路考現在開始，讓我看看你到底適不適合上路。第一關⋯⋯」`
* **Test 1 Prompt:**
  * **EN:** `"Test One: Come to a complete stop at the STOP line within ten seconds."`
  * **繁體中文:** `「第一關：停車再開。請在十秒內於前方『停』字標線前完全靜止。」`
* **Test 2 Prompt:**
  * **EN:** `"Test Two: Signal your intention before making the turn ahead."`
  * **繁體中文:** `「第二關：轉彎方向燈。前方路口轉彎前，請務必提前打方向燈。」`
* **Test 3 Prompt:**
  * **EN:** `"Test Three: Watch the blind spots and yield to pedestrians."`
  * **繁體中文:** `「第三關：禮讓行人。注意視覺死角，禮讓前方行人優先通行。」`
* **Test 4 Prompt (`B4`):**
  * **EN:** `"Final Test: Visibility zero. Turn on your headlights within ten seconds."`
  * **繁體中文:** `「第四關，也是最後一關：視線不良，請在十秒內開啟大燈。」`
* **Autoplay Exit Sign-Off:**
  * **EN:** `"Exam complete. Congratulations—you may proceed to the other side."`
  * **繁體中文:** `「測驗結束。恭喜通過，你可以安心上路了。」`

### Randomized Sarcastic Fail Lines (Per-Test Reset)
* **Test 1 Fails (Stop Sign):**
  * **EN 1:** `"That was a gentle pause, not a stop. Try the pedal on the left."`
  * **EN 2:** `"Rolling stops do not count, even in an empty basement. Back to the line."`
  * **EN 3:** `"The word painted on the floor has one meaning. Let's try reading it this time."`
  * **繁體中文 1:** `「你那叫減速，不叫停車。左邊那塊踏板麻煩踩下去。」`
  * **繁體中文 2:** `「地下室沒車不代表可以滑行通過，退回起點重來。」`
  * **繁體中文 3:** `「地上那個『停』字筆畫不多，這次麻煩看清楚。」`
* **Test 2 Fails (Turn Signal):**
  * **EN 1:** `"Telepathy is not an approved signaling device. Use the stalk."`
  * **EN 2:** `"A bold, mysterious turn. Zero points. Resetting."`
  * **EN 3:** `"The lever next to your steering wheel isn't decorative."`
  * **繁體中文 1:** `「心電感應不算合法號誌，方向燈麻煩打一下。」`
  * **繁體中文 2:** `「很神祕的轉彎，考官看不懂。零分，重來。」`
  * **繁體中文 3:** `「方向盤左邊那根不是裝飾品，謝謝。」`
* **Test 3 Fails (Shadow Pedestrian):**
  * **EN 1:** `"Congratulations, you just hit someone who is already dead."`
  * **EN 2:** `"Braking is preferred over testing whether ghosts have collision physics."`
  * **EN 3:** `"Impressive. Most drivers only fail once per pedestrian."`
  * **繁體中文 1:** `「恭喜，你剛剛撞到一個已經死掉的人。」`
  * **繁體中文 2:** `「這裡是地下室，不是碰碰車場，連鬼你都要撞？」`
  * **繁體中文 3:** `「踩煞車比測試幽靈有沒有物理碰撞還要安全，重來。」`
* **Test 4 Fails (Blackout / Headlights):**
  * **EN 1:** `"Driving by echolocation is strictly prohibited. Turn your lights on."`
  * **EN 2:** `"Ten seconds in pitch darkness and you chose denial. Try again."`
  * **EN 3:** `"The headlight switch is right where you left it."`
  * **繁體中文 1:** `「這裡禁止使用蝙蝠超音波導航，請開大燈。」`
  * **繁體中文 2:** `「全黑十秒你還能摸黑開，這不是勇敢，是重來。」`
  * **繁體中文 3:** `「大燈開關就在你手邊，不用客氣，轉下去。」`

---

## 6. Procedural Audio Requirements (Web Audio API)

Synthesize all audio cleanly without external files:
* **Engine & Tires:** Low-frequency continuous engine hum modulated by vehicle speed, plus subtle high-pass filtered noise when steering sharply on the epoxy floor.
* **Turn Signal Relay:** Crisp dual-tone mechanical *click-clack* synchronized with the dashboard blinker arrow.
* **Garage Ambience:** 60Hz electrical ballast hum from the overhead fluorescent lights, replaced by a heavy low-end breaker *thud* and sudden silence during Test 4.
* **PA System Effect:** Bandpass-filtered static burst (`1.2 kHz`–`3 kHz`) before and after every PA announcement; optionally trigger browser `speechSynthesis` (selecting `zh-TW` or `en-US` voices when available) alongside the on-screen subtitle bar.
* **Portal Whiteout:** Gradual fade from garage ambience into a resonant, ethereal sine-wave drone as the car climbs the final ramp into the white light.
