# Trivial Quest

A Trivial Pursuit-style party game for the TV. The TV shows the board and the questions, and everyone plays from their own phone. English and Greek (EN / ΕΛ button on the TV and on the phone).

Live at https://trivialquest.github.io

## Play
1. Open https://trivialquest.github.io on the TV (or a laptop cast to it).
2. Each player scans the QR code, or opens `trivialquest.github.io/play.html` and types the 4-letter code. They enter a name, pick an age group (Kids under 12, Teens 12–17, Adults) and optionally a team.
3. The first player to join presses **Start** on their phone.
4. On your turn, tap **Roll the die**. Glowing spaces on the TV get numbers, and you tap the number you want on your phone. You can go either way along the board.
5. Questions appear on the TV with answers A–D. Tap your letter on your phone. You have 30 seconds.
6. A correct answer lets you roll again, and a wrong one passes the turn. Win a wedge by answering correctly on a large white-ringed headquarters space. Spaces marked ↻ give a free roll.
7. With all six wedges, head for the centre. Another player picks the category of your final question. Answer correctly to win.

Up to 8 tokens can play (a token is a solo player or a team). Team members take turns answering for their team's token. Questions follow the age group of the player who is answering. Teens get both the kids and the adult pool.

## Play on one device, without a TV
On the start screen, tap **Play on this device**. Add the players (name, age group, optional team) and tap **Start the game**. The one phone, tablet or laptop is the board and the controller: tap **Roll the die**, tap a numbered space on the board (or its number button), tap an answer, and pass the device on. This mode needs no connection after the page has loaded.

## How the phones connect
The phones talk to the TV directly (WebRTC through the free PeerJS broker). There is no server of ours, so the TV and the phones need internet access. If a phone drops out, it reconnects on its own and keeps its seat.

## Add questions
Edit `questions.js`. `Q` is the adult pool and `QK` the kids pool, each with six groups in the order of `CATS`. A question is:

`[English question, Greek question, correct answer, wrong, wrong, wrong]`

An answer written as `English|Ελληνικά` is translated. An answer with no `|` (a year, a number, a name) shows the same in both languages.

## Publish
The repository is `trivialquest/trivialquest.github.io`. Keep `index.html`, `play.html` and `questions.js` in the root of the main branch.

---

# Trivial Quest (Ελληνικά)

Παιχνίδι γνώσεων τύπου Trivial Pursuit για την τηλεόραση. Η τηλεόραση δείχνει το ταμπλό και τις ερωτήσεις, και ο καθένας παίζει από το κινητό του, στα ελληνικά ή στα αγγλικά.

1. Άνοιξε το https://trivialquest.github.io στην τηλεόραση.
2. Κάθε παίκτης σκανάρει το QR ή ανοίγει το `trivialquest.github.io/play.html` και γράφει τον κωδικό. Βάζει όνομα, ηλικιακή ομάδα και, αν θέλει, ομάδα.
3. Ο πρώτος που μπήκε πατά **Έναρξη**.
4. Ρίχνεις το ζάρι από το κινητό, διαλέγεις τον αριθμό του κύκλου που φαίνεται στην τηλεόραση και απαντάς A–D μέσα σε 30 δευτερόλεπτα.
5. Μάζεψε και τις έξι πίτες, πήγαινε στο κέντρο και απάντησε σωστά στην τελική ερώτηση, που τη διαλέγει άλλος παίκτης.

Χωρίς τηλεόραση: πάτα «Παίξε σε αυτή τη συσκευή», πρόσθεσε παίκτες και περάστε το κινητό από χέρι σε χέρι.

Μέχρι 8 πιόνια (παίκτες ή ομάδες). Οι ερωτήσεις ακολουθούν την ηλικιακή ομάδα όποιου απαντά.
