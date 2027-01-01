---
title: Second body and crawler lessons
type: note
status: draft
tags: [lessons, desk, simulator, checks]
created: 2027-01-01
updated: 2027-01-01
source: [buho]
---
# Second body and crawler lessons

Raw lessons of 2027-01-01, to be compiled. Newest at the bottom.

- **A wait loop can wait for itself.** `while ps aux | grep -q "[g]uard.py"; do sleep 10; done; python3 guard.py ...`
  never ends: the shell that runs the line has `guard.py` in its own command line. Match the program
  (`ps -axo comm=,args=` and test the first column), not the text.
- **A limit check must know "there is no such joint".** `min <= 0 <= max` is true for a joint that turns and for
  one whose limits are both zero, but the check for "some room to move" is not. Say absent on purpose.
- **A test that names a part tests one body.** "The right eye shows the icon" failed for a robot with one eye.
  Ask the body for its first eye.
- **Bound a simulated walk by the robot's own speed, not by seconds guessed.** A test gave a walker three seconds
  to set off. Its turn rate was corrected to what its physics model does, it turned longer, and the test failed
  although nothing was wrong. The better test: no faster than its legs, and it arrives.
- **One program for "tell the desk robot" is enough glue.** Another program that wants to reach the robot on the
  desk runs the robot's own command and gives it a number. It needs no library, no port and no token of its own.
- **A free port is only free now.** A test asked the system for a free port, let it go, and started its daemon on
  it a moment later. Once in many runs something else was quicker, and the test waited twelve seconds and failed.
  Start again on a new port, a few times, before calling it a failure.
- **A pipe hides the exit code.** `check.sh | tail` ended with 0 while a test in it had failed. Use
  `set -o pipefail`, or read the result lines and not the status.
- **Where the drawing and the software share a number, the drawing writes it and a script compares.** The CAD
  check writes `numbers.json` (where the glass is, how far the head can turn, mass, size); a small script holds
  `params.toml` to it. Nobody has to remember to copy a number.
- **The camera belongs to the body.** A simulator page that frames one robot well cuts the foot off a smaller
  one. Reach and aim height are two numbers of the body, beside its meshes.
