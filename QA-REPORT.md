# LiveAvatar autocue QA — 15 December 2026

Live app: https://ceofounder.github.io/liveavatar-autocue/?v=91fa0b2
Tested application commit: 91fa0b2949841790276dece83eaef7f30a1a8fc5.
GitHub Pages build succeeded. No spoken words were changed.

## Guidance
Checked the current [LiveAvatar creation guide](https://help.heygen.com/en/articles/9612935-liveavatar-custom-liveavatar-creation-guide) and [getting started guide](https://help.heygen.com/en/articles/10035615-how-to-get-started-with-liveavatar).
They require continuous footage, minimum two minutes, with 15 seconds silent engaged listening, 90 seconds talking, and 15 seconds silent neutral idling. The app supplies visual prompts; the studio camera records separately. Natural speech and capture quality require rehearsal.

## Defects fixed
- Uniform pixel scrolling could move the expected reading word out of view (reproduced at 22 seconds). Scrolling now follows word positions through actual wrapped text.
- Large text needed preceding-line retention at transitions. Reading position now targets the middle of the reading window.
- Added upcoming-stage labels, expanded adjustable text to 160px, resize-sensitive positioning, and R keyboard reset.

## Real-time measurements
Unaccelerated foreground browser tests, independent controller wall clock; observations roughly every 0.52 seconds, with gaps between tool calls. Start-clock registration adds small interaction latency. Values are first observations, not exact transition timestamps.

| Check | Expected | Observed | Result |
|---|---|---|---|
| Default 52px run, SPEAK | 15 seconds | 15.248s first observed | Pass within sample resolution |
| Default run, IDLE | 105 seconds | 105.266s first observed | Pass within sample resolution |
| Default run, FINISHED | 120 seconds | 120.577s first observed; app 2:00 | Pass within sample resolution |
| Final build, 96px fullscreen SPEAK | 15 seconds | 15.254s first observed | Pass within sample resolution |
| Final build, 96px fullscreen IDLE | 105 seconds | Speaking at 101.772s, idle at 106.100s; sampling gap crossed boundary | Consistent, coarse observation only |
| Final build FINISHED | 120 seconds | 120.069s first observed; still 2:00 at 125.260s | Pass |
| Silent listening/idling | No spoken prompt/audio | Silent visual cues; no media, speech synthesis or audio code | Pass |
| Script | Full agreed words | 180 words, 120 words/minute over 90 seconds; original restored after editor test | Pass |
| Reader simulation | Expected word fully in window | Final 96px fullscreen run: no clipped expected words in collected speaking samples | Pass for sampled positions |
| Closing text | Readable before 105 seconds | Screenshot at approximately 102 seconds shows final lines including “to do next.” | Pass |
| Pause/resume | Hold time/position, then continue | Paused 0:02 remained 0:02 after 2-second wait; position unchanged; resumed | Pass |
| Reset/repeat | Return 0:00 and initial position | Button and R reset worked; repeated full run completed | Pass |
| Mirror/fullscreen | Reversible display changes | Mirror visibly reversed cue; fullscreen visibly expanded display; unmirrored for run | Pass |
| Editor | Apply text, restore original | Test passage applied; full original restored | Pass |
| Speed | Movement independent of stage duration | 1.50× control updated; source keeps stage clock independent; full timed runs at 1.00× | Partial: nondefault full-duration run not measured |
| Print | Time left, full paragraphs right | Source generates 8 rows with full paragraphs; print call blocked browser automation | Visual print validation incomplete |

## Test settings and limits
Default run used 52px text at 1.00× in a roughly 1264×714 browser view. Final build's full run used 96px text, 1.00×, fullscreen roughly 1536×960. Text slider reached 96px; 160px and mobile not fully validated. Full script is preserved in the app. The simulated reader uses two words per second; it is a geometry/timing simulation, not Gilles speaking or generated audio. Sampling is not proof that every word was observed individually. Human pauses and emphasis may differ.

Use 1.00× initially. Slower speed may leave text unfinished, and faster speed may finish early; the stage timer deliberately remains 15/90/15. Rehearse with the actual device near the lens, confirm font/eye-line at studio distance, check printing manually, and fit the natural spoken delivery before recording. Keep tab foreground. Mobile, maximum font, background-tab timing, actual studio camera synchronization and human speaking pace remain unverified. Do not describe this as universally validated or speech-perfect.

## Superseding slot-countdown test — final build 9939ae3
The app now shows only the active paragraph and a large slot countdown. Defaults:14/17/23/18/18 seconds, totaling90; listen/idle fixed15 each. Default scrolling maps each paragraph's words to its own duration. Fullscreen96px,1.00×, foreground, unaccelerated real120-second run. No sampled expected word or timer panel was clipped. Independent wall clock; roughly0.52-second samples with inter-call gaps.

| Transition | Target seconds | First observation seconds |
|---|---:|---:|
| Paragraph1 |15|15.253|
| Paragraph2 |29|29.074|
| Paragraph3 |46|46.149|
| Paragraph4 |69|69.318|
| Paragraph5 |87|87.429|
| STOP SPEAKING — SILENT IDLE |105|109.584; previous speaking sample104.504 (sampling gap) |
| FINISHED — TAKE COMPLETE |120|120.461; still2:00 at125.634 |

Ending words explicitly sampled visible during0:01 remaining: paragraph1 “follow.” at28.556; paragraph2 “together.” at45.632; paragraph3 “time.” at68.800; paragraph4 “help.” at86.910. Paragraph5 screenshot at104.5 shows complete final line “to do next.” with0:01 countdown. Each subsequent paragraph replaced the prior paragraph with its matching reset countdown. Timing source uses fixed105-second stop-speaking boundary; observation cannot establish subsecond105 timing due to the stated gap.

Validation:91-second paragraph total rejected without changing timings; custom15/16/23/18/18 accepted (90 total); default button restored14/17/23/18/18 and reset. Printed sheet generates intervals from active durations (source checked); visual print remains unverified after browser print automation blocked. Reset after completed run returned paragraph1,0:00 elapsed,0:15 listening countdown. No sound added. Full original180-word script retained in editor/source.

The simulated reader now uses each paragraph's own word count/duration, not constant global120wpm.1.00× is the tested synchronized setting. Other speed values change movement only and can finish early/late; custom-duration full runs, maximum160px, mobile, physical viewing distance and actual spoken delivery remain unverified. Earlier whole-script-scroll descriptions above are historical and superseded by this paragraph-scoped behavior. No claim of every frame/word observed individually or human speech-perfect timing.
