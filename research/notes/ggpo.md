# Save and restore

[ggpo · src/lib/ggpo/sync.cpp](https://github.com/pond3r/ggpo/blob/7ddadef8546a7d99ff0b3530c6056bc8ee4b9c0a/src/lib/ggpo/sync.cpp)

Frame history supports saving a frame and loading an earlier one for corrected simulation. Frame identity is separate from when information arrived.

## Application

Keep complete pre-step states for correction. Replayed effects cannot trigger duplicate pickups, sounds or rewards.
