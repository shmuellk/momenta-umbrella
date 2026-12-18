<h1 align="center">Momenta</h1>
<p align="center"><strong>Talk first. Share your profiles when you both agree.</strong></p>

<p align="center">
  <a href="assets/momenta-teaser.mp4">
    <img src="assets/momenta-teaser.webp" width="864" alt="Momenta on Android — a like on a sunset photo, an anonymous chat and two profiles revealed by mutual consent">
  </a>
</p>

<p align="center">
  <strong><a href="assets/momenta-teaser.mp4">▶ Watch with sound (16s)</a></strong> ·
  <a href="https://github.com/shmuellk/Momenta/blob/66539fe8f9cfa70bbfb288535927721b55c80722/docs/momenta-android.mp4">Android recording</a> ·
  <a href="https://github.com/shmuellk/Momenta/tree/66539fe8f9cfa70bbfb288535927721b55c80722#iphone-preview">iPhone preview</a> ·
  <a href="https://www.figma.com/design/xE3AmkvwDCv4gTLwmjz2X7/Momenta-Studio-AI?node-id=0-1">Explore Figma</a> ·
  <a href="https://github.com/shmuellk/Momenta/tree/66539fe8f9cfa70bbfb288535927721b55c80722">Mobile app</a> ·
  <a href="https://github.com/shmuellk/momenta_server/tree/5a30dee2813e7c37fef75d797373d284f499b4fd">API</a> ·
  <a href="#run-the-full-stack">Run locally</a>
</p>

Momenta is a photo sharing app with direct and anonymous chats. People can publish a photo, react to a moment or start a conversation. In an anonymous chat, either person can ask to reveal profiles. Both must agree before the server shares names and profile pictures.

This repository pins the mobile app and API as Git submodules. One recursive clone gives you a matched pair of revisions. Try the [offline demo on Android or iOS](https://github.com/shmuellk/Momenta/tree/66539fe8f9cfa70bbfb288535927721b55c80722#run-the-demo), or run the complete system below.

<p align="center">
  <img src="https://raw.githubusercontent.com/shmuellk/Momenta/66539fe8f9cfa70bbfb288535927721b55c80722/docs/screens/ios-feed.jpg" width="24%" alt="Momenta feed on iPhone">
  <img src="https://raw.githubusercontent.com/shmuellk/Momenta/66539fe8f9cfa70bbfb288535927721b55c80722/docs/screens/ios-preview.jpg" width="24%" alt="Previewing a photo before sharing it">
  <img src="https://raw.githubusercontent.com/shmuellk/Momenta/66539fe8f9cfa70bbfb288535927721b55c80722/docs/screens/ios-inbox.jpg" width="24%" alt="An anonymous conversation in the inbox">
  <img src="https://raw.githubusercontent.com/shmuellk/Momenta/66539fe8f9cfa70bbfb288535927721b55c80722/docs/screens/ios-anonymous.jpg" width="24%" alt="Choosing whether to share profiles">
</p>

## Inside the project

| Component | Source | What to explore |
| --- | --- | --- |
| [Mobile app](https://github.com/shmuellk/Momenta/tree/66539fe8f9cfa70bbfb288535927721b55c80722) | [React Native and Expo](https://github.com/shmuellk/Momenta/tree/66539fe8f9cfa70bbfb288535927721b55c80722#readme) | An English interface, image cropping, an offline demo and five Lottie animations with reduced-motion support |
| [Backend](https://github.com/shmuellk/momenta_server/tree/5a30dee2813e7c37fef75d797373d284f499b4fd) | [Express and Socket.IO](https://github.com/shmuellk/momenta_server/tree/5a30dee2813e7c37fef75d797373d284f499b4fd#readme) | Session authentication, per-viewer chat events, mutual consent, photo processing and integration tests |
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

Install Node.js 20.19.5 or a compatible newer LTS and npm. For Android, install Android SDK platform 35, a compatible JDK and `adb`. For iPhone Simulator, use a Mac with Xcode, an iOS simulator runtime and CocoaPods. The [mobile setup guide](https://github.com/shmuellk/Momenta/tree/66539fe8f9cfa70bbfb288535927721b55c80722#connect-the-local-api) covers platform requirements and manual port forwarding.

### 1. Clone both projects

To try the English preview before it reaches the default branch, add `--branch feature/momenta-teaser` after `git clone`.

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

### 3. Start the app in terminal two

From the `momenta-umbrella` root, run the following.

```sh
cd client
npm ci

# Android emulator or USB debugging device
npm run android:local

# Or use iPhone Simulator on a Mac
npm run ios:local
```

Run only the command for your platform after installing dependencies. Keep both terminals open. The app connects to the API on port 5001 and Metro on port 8090. Android forwards both ports over ADB. iPhone Simulator connects to the Mac directly.

### 4. Try it

- **Feed** — Sign in with `dana@example.test` and `LocalMomenta77`. Like a post, add a comment and reload the feed.
- **Messaging** — Search for `noa` under **Chats** and send a message. Reopen the room to see its saved history. For anonymous matching, choose **Anonymous chat**.
- **Account security** — Register a fresh test account and retrieve its email code from the [local inbox](http://127.0.0.1:8025/). Under **Profile**, tap the gear, choose **Two-step verification** and pair an authenticator. Save the eight single-use backup codes.

Press Ctrl+C in each terminal to stop. The server preserves MongoDB data, uploads and local keys under the ignored `server/.local/`. Run `npm run local` from `server/` to resume. Keep sample credentials and the inbox on your development machine.

## Verify both sides

After installing dependencies in both submodules, run these commands from the umbrella root.

```sh
npm --prefix client test -- --watchman=false
npm --prefix server test
```

Client tests cover account state, offline persistence, consent, socket behavior and motion preferences. Server tests use temporary MongoDB, SMTP, HTTP and Socket.IO services. The [multi-user integration test](https://github.com/shmuellk/momenta_server/blob/5a30dee2813e7c37fef75d797373d284f499b4fd/test/social-flow.test.js) exercises both sides of a reveal and verifies that another account cannot enter the room.

## Update an existing checkout

Commit or save any local submodule edits first. To follow the versions selected by this repository, run `git pull --ff-only` and then `git submodule update --init --recursive`. The mobile and server repositories carry their own setup instructions and change history.

The demo uses fictional profiles. See [artwork and font credits](https://github.com/shmuellk/Momenta/blob/66539fe8f9cfa70bbfb288535927721b55c80722/assets/Notices.txt) for provenance.
