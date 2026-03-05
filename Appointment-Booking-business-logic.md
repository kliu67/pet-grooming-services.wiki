when creating an appointment, the following constraints must be enforced.
appointment cannot be created in the past
appointment for the same pet cannot overlap
appointment for the same user cannot overlap
appointment cannot be made outside the stylist's availability window
appointment cannot overlap with the stylist's timeoff windows
appointment start time cannot overlap with a prior appointment's end time + buffer
appointment end time + buffer cannot overlap with a later appointment's start time

when creating time off, the following constraints must be enforced:
timeoff cannot be created in the past
timeoff window cannot overlap with another timeoff window of the same stylist
timeoff window cannot overlap with a confirmed appointment
