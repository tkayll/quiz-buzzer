# Christmas Quiz buzzer

Phone buzzers for the family Christmas quiz. No accounts, no app install.

- **Players:** open the site (or scan the QR code), enter a name, pick a colour and a sound, tap the big button.
- **Host:** open `/#host` on the laptop. Shows buzz order, reset (Space), lock (L), cross out wrong answers, and a pop-out overlay that floats over PowerPoint (Chrome or Edge).
- **Scores:** the host screen has +/− and editable scores for every player who joined, plus a +1 button beside each buzz. `?r=CODE#scores` is a live "Scores on the Doors" leaderboard (add `&title=...` to change the heading) for embedding on PowerPoint slides with Microsoft's Web Viewer add-in.
- **A/B/C/D mode:** switch the host to A/B/C/D and phones show four answer buttons. Players pick and lock in; the TV and overlay show who has locked in, then Reveal (R) shows the picks. Tapping the correct letter gives those players the points.
- **TV:** the "TV screen" button opens a big read-only queue with the join QR code.

Real-time messages go through a free public MQTT broker (HiveMQ, falling back to EMQX or Mosquitto). Only names, colours and buzzes are sent.
