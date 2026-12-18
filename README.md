<h1 align="center">Momenta</h1>
<p align="center"><strong>Photo sharing and private conversations with a mutual reveal.</strong></p>
<p align="center">
  <a href="https://github.com/shmuellk/Momenta/blob/main/docs/momenta-android.mp4">Watch on Android</a> ·
  <a href="https://www.figma.com/design/xE3AmkvwDCv4gTLwmjz2X7/Momenta-Studio-AI?node-id=0-1">Explore Figma</a> ·
  <a href="https://github.com/shmuellk/Momenta">Mobile app</a> ·
  <a href="https://github.com/shmuellk/momenta_server">API</a> ·
  <a href="#run-the-full-stack">Run locally</a>
</p>

<p align="center">
  <a href="https://github.com/shmuellk/Momenta/blob/main/docs/momenta-motion.mp4">
    <img src="assets/momenta.gif" width="356" alt="Momenta motion showcase with a photo collage, a like, a developing print, two speech bubbles and a lock opening after mutual consent">
  </a>
</p>

Momenta is a Hebrew, right-to-left social app. People can publish a photo, react to a moment or start a conversation. In an anonymous chat, either person can ask to reveal profiles. Both must agree before the server shares names and profile pictures.

This repository pins the mobile app and API as Git submodules. One recursive clone gives you a matched pair of revisions. Pick the [standalone Android demo](https://github.com/shmuellk/Momenta#run-the-demo) for a walkthrough without a server, or run the complete system below.

## Inside the project

| Component | Source | What to explore |
| --- | --- | --- |
| [Mobile app](https://github.com/shmuellk/Momenta/tree/2c719f13f42fa56f00cbfc0862f0ae311bb14448) | [React Native and Expo](https://github.com/shmuellk/Momenta#readme) | Hebrew layouts, image cropping, an offline demo and five Lottie animations with reduced-motion support |
| [Backend](https://github.com/shmuellk/momenta_server/tree/0ab331f787f803c6dee7467a963c21b18792b163) | [Express and Socket.IO](https://github.com/shmuellk/momenta_server#readme) | Session authentication, per-viewer chat events, mutual consent, photo processing and integration tests |
| [Design](https://www.figma.com/design/xE3AmkvwDCv4gTLwmjz2X7/Momenta-Studio-AI?node-id=0-1) | Figma | 42 screens and interaction states, from registration through publishing and reveal |

### How anonymous chat works

```mermaid
sequenceDiagram
    participant A as First person
    participant S as Momenta API
    participant B as Second person
    A->>S: Join an anonymous room
    S-->>A: Messages with a mine flag
    S-->>B: Messages with a mine flag
    A->>S: Request a reveal
    S-->>B: Ask for consent
    alt Both agree
        B->>S: Accept
        S-->>A: Public profile for the other person
        S-->>B: Public profile for the other person
    else Either person declines
        B->>S: Decline
        S-->>A: Continue anonymously
        S-->>B: Continue anonymously
    end
```

The server checks room membership and derives the sender from the authenticated session. Hidden conversations omit participant IDs, names and profile photos from client responses. The server still knows the participants and stores the message history. A separate direct conversation between the same people has its own room.

## Run the full stack

Use Node.js 20.19.5 or a compatible newer LTS, npm, Android SDK platform 35, a compatible JDK and `adb`. Start one Android emulator or connect a USB debugging device. The commands below use macOS or Linux. See the [mobile setup](https://github.com/shmuellk/Momenta#connect-the-local-api) for manual port forwarding.

### 1. Clone both projects

```sh
git clone --recurse-submodules https://github.com/shmuellk/momenta-umbrella.git
cd momenta-umbrella
```

If you already cloned the repository, run `git submodule update --init --recursive` from its root. The `client/` and `server/` folders should each contain a `package.json`.

### 2. Start the server in terminal one

```sh
cd server
npm ci
npm run local -- --seed
```

The first launch downloads MongoDB and starts a local SMTP inbox. The seed creates three fictional accounts and two posts using photos from the client. No paid service or cloud credentials are required. Wait for the sample account count, then check [database readiness](http://127.0.0.1:5001/health).

### 3. Start Android in terminal two

From the `momenta-umbrella` root, run the following.

```sh
cd client
npm ci
npm run android:local
```

Keep both terminals open. The app connects to the API on port 5001 and Metro on port 8090. After the first build, use `npm run start:local` with the installed debug app.

### 4. Try it

- **Feed** — Sign in with `dana@example.test` and `LocalMomenta77`. Like a post, add a comment and reload the feed.
- **Messaging** — Search for `noa` under **שיחות** and send a message. Reopen the room to see its saved history. For anonymous matching, choose **שיחה אנונימית**.
- **Account security** — Register a fresh test account and retrieve its email code from the [local inbox](http://127.0.0.1:8025/). Under **פרופיל**, tap the gear, choose **אימות דו־שלבי** and pair an authenticator. Save the eight single-use backup codes.

Press Ctrl+C in each terminal to stop. The server preserves MongoDB data, uploads and local keys under the ignored `server/.local/`. Run `npm run local` from `server/` to resume. Keep sample credentials and the inbox on your development machine.

## Verify both sides

After installing dependencies in both submodules, run these commands from the umbrella root.

```sh
npm --prefix client test -- --watchman=false
npm --prefix server test
```

Client tests cover account state, offline persistence, consent, socket behavior and motion preferences. Server tests use temporary MongoDB, SMTP, HTTP and Socket.IO services. The [multi-user integration test](https://github.com/shmuellk/momenta_server/blob/main/test/social-flow.test.js) exercises both sides of a reveal and verifies that another account cannot enter the room.

## Update an existing checkout

Commit or save any local submodule edits first. To follow the versions selected by this repository, run `git pull --ff-only` and then `git submodule update --init --recursive`. The mobile and server repositories carry their own setup instructions and change history.

The demo uses fictional profiles. See [artwork and font credits](https://github.com/shmuellk/Momenta/blob/main/assets/Notices.txt) for provenance.
