## Requirement
The four green barriers should diminish every time they are shot by both the invaders and the defender/player.

## Design
- Each barrier is a grid of small blocks (8 columns x 5 rows, 8px each). This is easy to draw and shows damage visibly.
- A hit removes one block and the bullet that hit it, so the barrier wears away from whichever side it is shot from (below by the player, above by invaders).
- A barrier with no blocks left is removed from the game.
- create_barriers() places four barriers evenly spaced across the screen width.
- handle_barrier_collisions() takes a list of bullets and the list of barriers. It changes the bullet list in place so other code still sees the changes. It is called once for player bullets and once for invader bullets.
- Bullets are [x, y] centre points in the team code, so each is converted to a small bounding rectangle (using the bullet radius) for the collision test.

## Files
- barriers.py: Barrier class, create_barriers(), handle_barrier_collisions()
- test_barriers.py: automated tests (pytest)
## Tests
| # | Test | Type | Expected | Result |
|---|------|------|----------|--------|
| 1 | Four barriers evenly spaced | Normal | 4 barriers, equal gaps between them | Pass |
| 2 | Player bullet hits from below (Rect) | Normal | One block removed, bullet removed | Pass |
| 3 | Invader bullet hits from above (Rect) | Normal | One block removed, bullet removed | Pass |
| 4 | Bullet misses barrier | Boundary | No block removed, bullet kept | Pass |
| 5 | Last block destroyed | Boundary | Barrier removed from list | Pass |
| 6 | Empty bullet list | Failure/edge | No error, four barriers remain | Pass |
| 7 | [x, y] bullet from below | Normal | One block removed, bullet removed | Pass |
| 8 | [x, y] bullet from above | Normal | One block removed, bullet removed | Pass |
| 9 | [x, y] bullet misses | Boundary | Bullet kept | Pass |
| 10 | Bullet list changed in place | Normal | Other references to the list see the change | Pass |

All 10 tests pass (run with: python -m pytest test_barriers.py).

## Integration status
- The barriers are integrated into the main game, testspaceinvaders.py (commit 35ead63, with follow-up fixes in 70af786 and 68196c0 by Sid).
- Barriers are created once before the game loop with create_barriers(WIDTH, 450).
- Every frame, handle_barrier_collisions() is called twice: once for the player's bullets and once for the invaders' bullets.
- Verified by running the game: player bullets and invader bullets both remove blocks from the barriers, and a fully destroyed barrier disappears.

### Screenshot
