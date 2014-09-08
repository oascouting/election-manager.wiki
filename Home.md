# Phase 1
Implement a clone of the existing system, but with the bugs enumerated in the tracker fixed.  This is the minimum required to have a usable system for the 2014-2015 election season.  If we manage to implement anything from Phase 2 it'll be a bonus.

1. Basic forms for data submission. Use the same back end for both UE and SM submissions, just set a flag in the data for which one it came from.
1. No user logins for submission, just blind URLs like existing system (login required to view submissions)
1. Troop data entered first instead of last, with each scout record linked to the troop record.
1. Data export per-troop which is compatible with OALM.

# Phase 2

1. Prepopulated list of troops from ScoutNet data (troops only, no scout data)
1. Assigned logins for each troop
1. Allow a troop login to view/edit their submission after the fact.

# Phase 3

1. Unit Election crew logins
1. Allow crews to claim (or be assigned) responsibility for an election
1. Track election dates
1. Nag people via email once an election date passes if results haven't been entered yet
