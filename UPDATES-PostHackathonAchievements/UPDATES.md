## Updates from the teams post-contribution spree:

A good thing about this contribution spree is it doesn't stop at the end of the event. 

Our teams have been pursuing their PRs post-hackathon. Here are their updates!


To the teams, Please follow the below format:

    1. [Team Name], [Repository], [PR Link]:

    [Update 1..n (Date)]


----
----


1. MachZero, wled/WLED, https://github.com/wled/WLED/pull/5965:

Update 1 (Nov 25): Maintainer softhack007 reviewed the PR ("the change looks reasonable"), added it to the 17.0 milestone and asked for testing on real boards.

Update 2 (Nov 25): Community tester Tycorc ran it on real hardware (ESP32-S3 and classic ESP32) with forced Wi-Fi reconnects. mDNS crashes dropped from 3 to 0 on the S3 and from 5 to 0 on the ESP32, with no regressions. A separate UDP crash was found, which is tracked in issue #5945 and not part of this PR.

Update 3 (Nov 30): Maintainer moved the PR to the 16.1.x bugfix milestone so it ships sooner.

Update 4 (Dec 2): Merged into main (commit c7cd3ee, all 34 checks passing) after a Discord user also confirmed it works on an S3.
