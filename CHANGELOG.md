# Changelog

Each version's section is its GitHub release notes.

## [0.1.2] — 2026-11-28

- Size limits (**Keep at most, GB** and **Keep at most, % of the disk**) count each file by the blocks it takes on the disk, not by its length.
  With millions of small files the disk can be full while the files' lengths add up to less than the limit, and nothing was deleted.
  (Unix; on Windows a file still counts by its length.)

## [0.1.1] — 2026-11-13

- A transcription plugin's `<call>.transcript.json` goes with its call, and doesn't change how old the call is (a
  transcript written days later for an old call doesn't keep it). A transcript whose call is already gone is deleted.

## [0.1.0] — 2026-10-28

- First release: deletes the oldest calls from the recordings folder once it is older than `maxAgeDays`,
  bigger than `maxSizeGb`, or a bigger share of its disk than `maxDiskPct`. A pass runs a minute
  after recording starts and every ten minutes after, and sooner after every thousand calls concluded. Only a call's own files go, all of a call's
  together, oldest first; a call changed in the last ten minutes stays.
- A dry run setting, and a pass that holds one folder's calls at a time instead of every call.
