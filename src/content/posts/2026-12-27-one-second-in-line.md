---
title: "One Second on the Clock, 5.8 Days of Waiting"
description: "A four-person queue shows why the last user's wait grows linearly while everyone's combined wait grows quadratically."
date: 2026-12-27T12:00:00Z
tags: ["concurrency", "performance"]
featured: false
draft: false
locale: en
translationKey: one-second-in-line
slug: 2026-12-27-one-second-in-line
---

Four users each send one write request at the same instant. All four writes need the same lock, so they update memory one at a time. Assume each write takes exactly one microsecond and the next starts immediately.

Each column below lasts one microsecond. A dot means waiting. `W` means writing.

```text
User 1   W
User 2   . W
User 3   . . W
User 4   . . . W
```

Read across the last row. User 4 waits three microseconds, then spends one writing. Their write finishes four microseconds after arrival.

Now read down the first column. Three people wait during the **same microsecond**. Their waits overlap. Count all the dots and you get `0 + 1 + 2 + 3 = 6` microseconds of waiting across four people.

## Add one more user

If a fifth user arrived with the others, their row would have four dots. The longest wait grows by one dot, but the total grows by four.

With `n` users, the last user waits for `n − 1` writes. That wait grows **linearly**.

The waits run evenly from zero to the last user's wait, so the average is halfway between them. As the queue grows, both the number of people and the average wait grow. Multiply the two and you get **quadratic** growth.

`Total waiting time = n × (n − 1) / 2 × time per write`

## Now put a million users in line

The lock still lets one write finish every microsecond. In this ideal model, throughput stays steady at one million writes per second.

The last user waits **999,999 microseconds**. Their own write takes the final microsecond and finishes exactly **one second** after arrival.

The average wait is just under half a second. Multiply that by a million people and you get **499,999.5 person-seconds** of waiting, about **5.8 person-days**. All those waits fit inside one second because they overlap.

**For the last user, count the dots in the last row. For everyone, count the whole triangle.**
