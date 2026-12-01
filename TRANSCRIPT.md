# Build transcript — tiny checkers engine (rebuild)

Bounty: "The strongest checkers engine in 4 KB of Python, 1 December 2026"
(make.fun `tiny-checkers-01-run-20261201`, $250, deadline 2026-12-08).
Account: @mcfury. Rebuilt 2026-12-01 by an AI worker agent under the
@mcfury bounty leader, in a fresh session started after the competition
opened (11:00 WIB). The previous entry's repo and build session predate
the opening, so this engine was written fresh from the design only:
the old `main.py` was never read, copied, run, or reused.

## What was built

`main.py` (3,297 bytes): a negamax alpha-beta engine with a transposition
table, capture quiescence, and iterative deepening to a fixed budget of
25,000 nodes a move (deterministic: no clock, no unseeded randomness).
Eval: material (man 100, king 150) + piece-square terms (advancement,
back rank, centre, king centrality) + a trade term favouring
simplifying when ahead. The source is zlib-compressed inside main.py;
the payload and unpacker are both inside the 4,096-byte cap.

## Tests (local, kit env server, practice trials)

- Move generator checked against the env's legal moves on 552
  positions over 4 practice trials: 0 mismatches. Apply/unapply
  round-trips and Zobrist hash checks: 0 failures.
- Determinism: the same middlegame position searched twice gives the
  identical move and node count (25,001 nodes).
- Practice-trial Elo (kit scorer): trial 0: 1,067 (9W/11D/4L);
  trial 1: 1,154 (5W/17D/2L); trial 2: 1,073 (7W/8D/9L).
  Mean Elo 1,098 over trials 0–2. Starter (greedy 1-ply): Elo 0.
- Clock: 130–163 s of the 360 s trial clock used; slowest single
  move 0.37 s (limit 10 s). No illegal moves, no errors, no timeouts.
- The compressed `main.py` was verified two ways: its payload
  decompresses byte-identically to the tested engine source, and it
  played all three practice trials above (the numbers are from the
  compressed file itself).

## Decisions

- Node budget 25,000: near the Elo of 40,000 with a safe clock margin.
- No submission, claim, repo creation, or account connect was done
  in this session. Next steps need Amin: create a NEW GitHub repo
  (after the opening), push these 4 files, then submit with his
  explicit approval. Transcripts for submission must be bundled with
  their usage rows attached (not done here).
