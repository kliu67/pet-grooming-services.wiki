
DB level enforcements:

-appointments:
- [X] end time must be greater than start time.
- [X] appointment for the same client cannot overlap.
- [X] appointment for the same pet cannot overlap.
- [X] appointment(+buffer) for the same stylist cannot overlap.

-timeoffs:
- [X] timeoff window for the same stylist cannot overlap.

Model level enforcements:

-appointments:
- [X] appointment cannot be created in the past (start_time >= now())
- [X] end time must be greater than start time.
- [X] appointment cannot be made outside the stylist's availability window.
- [X] appointment cannot overlap with the stylist's timeoff windows.

-timeoffs:
- [ ] timeoff cannot be created in the past.
- [ ] timeoff window cannot overlap with a confirmed appointment.

