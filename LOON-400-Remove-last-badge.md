# Remove last badge

## Description
If the user doesn’t create a new check-up in time (there is an interval specified for each check-up type), the number of badges is reduced by one (if there is at least one badge).
System should reduce the number of badges the next day after LAST_VISIT_DATE + RECOMMENDED_INTERVAL.
If the system removes the last badge, all screen containing information about badges (check-up detail, main screen) should be updated.