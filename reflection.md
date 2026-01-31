# Reflection – Daily Schedule Simulator

## What was your approach to designing the schedule?
I chose activities that match a realistic daily routine and put them in order from morning to night. I used increasing delays so each message appears like a timeline. I also used emojis to make each activity easy to recognize quickly.

## What was one challenge or unexpected behavior you encountered?
The biggest challenge was remembering that setTimeout schedules everything immediately, and then runs later. If the delays are not increasing, the events can appear out of order. Testing helped me fix timing mistakes.

## What does this assignment teach you about async code?
It shows that async code doesn’t run strictly top-to-bottom like normal code. Instead, callbacks run later based on timing. This is similar to how web apps handle waiting for user actions, timers, or data from the internet.

## What creative element did you add?
I added a random surprise event. Each time the page runs, it picks a different mood message and shows it at a slightly different time.

## How does this project simulate or differ from real-world schedules?
It simulates the order of a day, but real schedules are less predictable and can overlap. This project is simplified because everything is scheduled ahead of time, but the random surprise makes it feel more like real life.
