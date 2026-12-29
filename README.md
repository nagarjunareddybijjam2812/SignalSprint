# Signal Sprint

A 30-second, nine-pad reaction game for an esports event booth. Serve with `python3 -m http.server 8180 --bind 127.0.0.1` and visit http://127.0.0.1:8180/. Open http://127.0.0.1:8180/?board in a second tab in the same browser profile on the display. Use one station per leaderboard.

## Event workflow

Start the round, hit the marked pad by keyboard or pointer, avoid decoys and build fast streaks. Let the countdown expire, inspect the result and restart. The top ten are stored locally by day. No account or internet connection is needed after loading. Use a dedicated booth profile. Scores can be edited locally and should not decide cash awards.

A browser test advanced the clock past 30 seconds and checked restart. Any test scores are synthetic. Try a manual round on the intended touchscreen before the event.

OpenAI Codex assisted with implementation, writing and local checks.
