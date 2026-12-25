# Coaching playbook

What worked in daily use. Adjust the numbers to your own history.

## Daily readiness

Compare today with your own recent baseline, not with anyone else's numbers.

| Signal | What to do |
|---|---|
| HRV and resting HR near normal, decent sleep | Train as planned |
| One of them clearly off | Keep the session, drop the intensity |
| Several off, or a very short night | Easy session or rest |
| Pain that changes how you move | No running; get it checked |

## Rules that helped

1. **Change the calendar first.** Update the workout in Intervals.icu before training, so the watch and bike computer show the real session.
2. **Start with plain English.** Put one readable sentence above the structured steps.
3. **Keep easy days easy.** Tell the coach if you tend to push every session.
4. **Add one new thing at a time.** Don't bring in strides, longer runs and new shoes in the same week.
5. **Say how it felt.** A hot gym, travel or stress can explain a strange heart rate that the data alone can't.
6. **Don't catch up on missed workouts.** Move the important one and let the rest go.

## Writing workouts that sync

Intervals.icu turns text like this into structured steps:

```text
IN PLAIN ENGLISH: warm up, 3 x 8 min comfortably hard with 4 min easy between, cool down.

Warmup
- 10m ramp 50-70%

Main 3x
- 8m 80-85% 88rpm
- 4m 60%

Cooldown
- 10m 55%
```

- Put the duration before the target.
- Leave a blank line before and after a repeat block, or it may run only once.
- Write swim rests on the same line: `- 50yrd free 20s rest`.
- For runs, add `HR` or `pace` after the target: `- 20m 75-85% HR`.

## Problems we hit

- **Wrong day:** a VM usually runs on UTC. Tell the coach your time zone, or "today" and "yesterday" can be wrong in the evening.
- **Treadmill run saved as an outdoor run:** choose the Treadmill profile before opening the workout. Otherwise distance and pace are useless, though heart rate is still good.
- **Edits made in Garmin Connect:** a corrected distance did not carry over to Intervals.icu.
- **Wrist heart rate:** it was unreliable on the indoor bike. A chest strap fixed that.
- **Wrong FTP:** if it's off, every bike target and load number is off too. Calibrate the power meter and retest.
