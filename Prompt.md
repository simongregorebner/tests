# timer app

```
create a simple timer web-app (pwa) where, in edit mode, i can define a list of subtimers with:
- sprint with a distance and a goal-time (a reference pace should be automatically calculated for 100m)
- pause with a specific time

when in "run mode" i should be able to start a specific subtimer by pressing on it
The behaviour should be as follows:
sprint timer: start, when tapping again it should record the elapsed time, when tapping again again the elapsed time should be recorded and so on. there should be also a button to stop. The indicator for the time elapsed should change from green to red if the elaped time is greater than the specified goal time.

pause: start a timer with the time set  and indicate when the time is elapsed

when all subtimers are done there should be a report with all sprint timers and the recorded elapsed time

Functionality Edit Mode: Add, reorder (up/down arrow), edit, or delete Sprint (distance + goal time) and Pause (countdown duration) subtimers. changes should be able inline, no popup should show
the options to add subtimers to the workout list should be at the bottom

Functionality Run Mode:
Sprints: Tap once to start the precision stopwatch, tap again as many times as needed to record elapsed timestamps (with split differences), and tap Stop Sprint when finished. The live readout and recorded badges automatically shift from Green (≤ goal time) to Red (> goal time).
Pauses: Tap to start the countdown timer; alerts visually and with an optional Web Audio chime + vibration when time elapses.
Completion Report: Automatically opens when all subtimers are completed, summarizing every sprint's goal time and recorded elapsed timestamps with green/red goal indicators and one-click clipboard copy.
```
