# PawDay · Daily care reminders for Android

I built PawDay for my family because it was easy to lose track of our golden retriever’s meals on busy days. A caregiver can set a routine once, hear reminders in English or Telugu, and check the timeline to see which tasks still need attention.

**Kotlin · Jetpack Compose · Room · DataStore · Android alarms · Text-to-speech**

## Daily care

| Set recurring reminders | Choose a voice | Review care history |
|:---:|:---:|:---:|
| <a href="./pawday-routines.webp"><img src="./pawday-routines.webp" width="235" alt="Meal times with edit, delete and enable controls"></a> | <a href="./pawday-voices.webp"><img src="./pawday-voices.webp" width="235" alt="Offline English and Telugu voice status and test buttons"></a> | <a href="./pawday-history.webp"><img src="./pawday-history.webp" width="235" alt="Care history and filters for meals, water and breaks"></a> |

Select a screen to enlarge it.

- **Flexible schedules.** A meal can recur at a set time, while a water check can repeat at an interval during the day. Each routine can be paused or edited individually.
- **Bilingual reminders.** The settings screen shows offline voice readiness for English and తెలుగు (Telugu) on the captured phone. Caregivers can test each voice and install system voice data if needed.
- **Care records.** The timeline separates upcoming activities from completed or missed tasks. Vaccinations and one-time tasks have their own section.

<details>
<summary>Profile setup, starter schedule and health reminders</summary>

| Puppy profile | Schedule preview | Health tasks |
|:---:|:---:|:---:|
| <a href="./pawday-profile.webp"><img src="./pawday-profile.webp" width="235" alt="Puppy profile with age calculated from the birth date"></a> | <a href="./pawday-schedule.webp"><img src="./pawday-schedule.webp" width="235" alt="Alarm sound, voice and starter schedule preferences"></a> | <a href="./pawday-health.webp"><img src="./pawday-health.webp" width="235" alt="Vaccination and one-time task tabs"></a> |

</details>

## How reminders work

A routine stores a rule, such as “every morning at 7.” An alarm represents the next occurrence of that rule. Keeping the two separate lets the app recalculate the next reminder after a restart or clock change.

```mermaid
flowchart TD
    A["Routine editor"] --> B["Saved routines in Room"]
    B --> C["Calculate next occurrence"]
    D["Restart or clock change"] --> C
    C --> E["Schedule Android alarm"]
    E --> F["Notification"]
    E --> G["Optional voice announcement"]
```

The interface uses Jetpack Compose. Room stores care records locally, and DataStore handles preferences. The scheduling components include `RecurrenceCalculator`, `AlarmScheduler` and `ScheduleReconciler`.

## Dashboard review

<details>
<summary>Known issue · Overdue tasks and the daily completion message</summary>

<a href="./pawday-dashboard.webp"><img src="./pawday-dashboard.webp" width="235" alt="Dashboard showing overdue tasks and a conflicting completion message"></a>

The dashboard shows 32 overdue tasks alongside a message that all scheduled events are complete. A past-due feeding is also visible in the timeline. The completion message should distinguish “no more reminders scheduled” from “all care completed.”

**Regression check:** Leave a task overdue with no future tasks today. Confirm the dashboard still calls attention to the overdue task. Mark it complete and check that the count, timeline and summary agree.

</details>

## Demo checklist

1. Add a test reminder a few minutes ahead and check the alarm and notification permissions.
2. Test both installed voices with the phone offline.
3. Change the reminder time and check that the original alarm no longer fires.
4. Restart the device and verify that the next reminder appears once.

This repository contains a project walkthrough and Android screenshots. The APK and full Android Studio project are excluded.

[Sri Vinay Menni](https://github.com/mennisrivinay-gif) · [Portfolio](https://mennisrivinay-gif.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/menni-sri-vinay-95a76a35a/)
