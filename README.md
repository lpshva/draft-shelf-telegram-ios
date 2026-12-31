# Draft Shelf for Telegram iOS

You are halfway through a long reply when an urgent question arrives. Hold **Send**, choose **Finish Later**, and the
text moves to a card above the input field together with its quote. Answer the urgent question, tap the card, and the
long reply is back in the field, ready to finish.

Demo video: [`demo-small.mp4`](demo-small.mp4) (loops).

https://github.com/user-attachments/assets/a07e00eb-4bd2-409f-90fb-e7dec6f61041

| | | |
|---|---|---|
| ![Finish Later in the Send menu](screenshots/1-finish-later.png) | ![The draft above the field](screenshots/2-draft-card.png) | ![Text and quote are back](screenshots/3-draft-restored.png) |

> **Prototype.** It runs in the real Telegram iOS code, recorded in the iOS Simulator with an offline demo account.
> People and chats are fictional. See [What the demo stages](#what-the-demo-stages).

## How it works for the user

1. Write a message and hold **Send**. **Finish Later** is in the same menu as Send Without Sound and Schedule Message.
   There is no separate button.
2. The text, its reply or quote, dismissed link previews and message effect go to a **Draft** card above the field.
3. Tap the card to take everything back, edit it and send it.
4. If the field already has text, the two change places: what you were writing becomes the draft.
5. If you had only picked a message to reply to, that reply stays, unless the draft has a reply of its own. Then a
   note says so, with Undo.
6. If the message a draft replies to has been deleted since, the text returns on its own.
7. The cross deletes a draft, with Undo. A chat keeps up to five drafts; at the limit, Finish Later explains why and
   leaves the text in the field.

The drafts step aside while you edit or select messages, search in the chat, record a voice or video message or have one
recorded in the field, suggest a post to a channel, or use an input panel other than the text field.

If Telegram refuses to send a message, for example a very long one in a group with slow mode, the text stays in the field
and Finish Later still puts it aside.

If the same chat is open twice, for example through View in Chat, both screens show the same drafts, and neither erases
what was put aside on the other. If each screen has a text of its own, the one saved last stays in the field and the other
becomes a draft, even if the chat already has five.

If the "Always use in this chat" AI style is still rewriting a message you sent, Finish Later or a tap on a card stops
it, and nothing is sent. Until the AI answers, the draft keeps your own words; once its text has started to appear in the
field, the draft keeps the AI's version.

## How it is built

- **`ChatInterfaceState`**: `shelvedDrafts`, stored with the rest of the chat's compose state, per chat and per topic.
  Shelving, restoring, the limit, Undo and merging with the stored state are pure functions of that state.
- **`ChatSendMessageActionUI`**: the menu item.
- **`ShelvedDraftsPanelComponent`** (new): the cards. Custom emoji are drawn as emoji; a draft that is only a table or
  a photo is shown as in the chat list.
- **`ChatControllerNode`**: places the cards in the existing panel stack above the field and handles taps and toasts.
- **`ChatController`**: when it saves the compose state, it keeps the stored drafts unless this screen changed them, and
  reads them again when the chat comes back on screen.
- **`ChatTextInputPanelNode`**: when a text moves to or from a card, stops an AI rewrite, Enhance with its Undo, and a send
  waiting for dictation or for a voice message's transcript, because they all belong to the text that was in the field.
- Strings are in `en.lproj/Localizable.strings` under `Chat.ShelvedDraft.*` and
  `Conversation.SendMessage.FinishLater`. English only.

## Applying the patch

The patch is made against Telegram-iOS commit
[`4334a025cfdfcbf10ed5d98d5f07914797e7c19f`](https://github.com/TelegramMessenger/Telegram-iOS/commit/4334a025cfdfcbf10ed5d98d5f07914797e7c19f).
Apply it to that clean commit, on its own. The other ideas of this series change the same demo files, so their patches
do not stack.

```sh
git clone --recursive https://github.com/TelegramMessenger/Telegram-iOS.git
cd Telegram-iOS
git checkout 4334a025cfdfcbf10ed5d98d5f07914797e7c19f
git submodule update --init --recursive
git apply --check /path/to/draft-shelf-telegram-ios.patch
git apply /path/to/draft-shelf-telegram-ios.patch
```

## Building

Follow the upstream build instructions with your own configuration and signing inputs. The repository pins Xcode 27.1
and Bazel 9.2.0; this prototype was built with Xcode 27.3 for the arm64 simulator. The local build used an existing
Bazel cache and machine-specific build settings, which are not in the patch. A build from a fresh clone has not been
tried.

```sh
python3 build-system/Make/Make.py build \
  --configurationPath="$CONFIG_JSON" \
  --codesigningInformationPath="$SIGNING_DIR" \
  --buildNumber=1 --configuration=debug_sim_arm64
```

## Running the demo

Use a dedicated simulator and set `UDID` to its identifier. No Telegram login is needed. Every launch starts the
fictional account afresh; add `--offline-demo-keep-data` to keep the data of the previous launch.

```sh
xcrun simctl launch --terminate-running-process "$UDID" ph.telegra.Telegraph --draft-shelf-demo
```

Events are sent from the Mac:

```sh
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.msg.anna     # Anna: "Quick one: what time is the call today?"
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.sent.anna    # one check mark on the messages sent to Anna
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.read.anna    # two check marks
xcrun simctl spawn "$UDID" notifyutil -p offlinedemo.thanks.anna  # Anna: "Thanks, see you there!"
```

### What the demo stages

- The account, the people, the chats and their history. The app never contacts Telegram's servers.
- Anna's incoming question.
- The check marks: "sent" and "read" are set by the events above, not by a server.

Everything else in the video is the app itself: the menu, the cards, the text field, the reply and the animations. The
video is cut: pauses are shortened, and the phone frame, camera moves and touch dots are added in the edit. The text is
entered by an automation tool, a few words at a time.

### Demo-only code

It runs only with `--draft-shelf-demo`. To take the feature without the demo, leave out:

- `submodules/TelegramCore/Sources/OfflineDemo/OfflineDemo.swift`
- `submodules/TelegramUI/Sources/OfflineDemoSeed.swift`
- the `OfflineDemo` changes in `submodules/TelegramCore/Sources/Account/Account.swift`,
  `submodules/TelegramCore/Sources/Network/Network.swift`, `submodules/TelegramUI/Sources/AppDelegate.swift` and
  `submodules/TelegramUI/Sources/ApplicationContext.swift`

## Verification and limits

Checked on screen in the iPhone 17 simulator (iOS 27.3) with the demo account.

In this version, in the build made from this patch:

- Finish Later in the Send menu puts the text and its reply into a card;
- a short answer is sent while the card stays;
- a tap on the card, with a new text in the field: the two change places, the reply comes back, and a note says so;
- the restored text is sent with its reply, and the other draft then returns to the empty field.

In this version, in a build that also had temporary test hooks. Both went wrong in the previous version, and that was seen
on screen first:

- Enhance is run a second time, a card is tapped while it works, and the AI answers with an error: the restored draft
  stays, and Enhance's Undo is gone;
- Send on a voice message's transcript, then a tap on a card before the transcript has reached the field: the two texts
  change places and nothing is sent.

Also in that build: the same transcript sent without touching a card goes as usual.

In the previous version, in a clean build:

- a tap on a card right after a message is sent returns the text and its reply;
- Schedule Message, then a new text and a tap on a card: the two texts change places;
- Finish Later after that: both texts are drafts.

In the previous version, in a build that also had temporary test hooks:

- Schedule Message, then a new text and Finish Later: the text becomes a draft;
- Schedule Message, then a new text and a tap on a card: the two texts change places;
- Schedule Message in a forum topic, then a new text and a switch to All and back: the text is still in the field;
- an AI rewrite on send, then a tap on a card, or Finish Later: nothing is sent;
- an AI rewrite left to finish, which sends as usual;
- Enhance, then a tap on a card, also while Enhance is still typing its text in: the restored draft stays, and Enhance's
  Undo is gone.

In an earlier version (v6), in a clean build:

- the cards hide while messages are selected and during the in-chat search, and return after;
- restarting the app keeps the drafts and the text in the field;
- five drafts with scrolling, and the explanation at the limit;
- Undo after deleting a draft;
- a draft's reply replacing a chosen one, with the note about it;
- a deleted message that a draft replied to: the text returns without it;
- light and dark themes.

In the same version, in a build that also had temporary test hooks:

- a refused message, then Finish Later: the whole text becomes a draft;
- a refused message, then a tap on another card: the two texts change places;
- the same chat open twice, with the text changed on one screen and swapped with a draft there: both texts are still there
  after going back, after leaving the chat and after restarting the app;
- tapping a card right after Send: the message is sent once and the draft stays in the field;
- switching from a forum topic right after Send: the message is sent once and the topic's field is empty.

In still earlier versions, not repeated since:

- Undo after switching to another topic, and Undo after a replaced reply;
- previews of multi-line text and of a table;
- the same chat open twice: a draft put aside or deleted on one screen is the same on the other;
- the cards hide while a recorded voice message is in the field and while a post is being suggested, and return after;
- a reply from a forum's All view while its General topic is closed: Finish Later is not offered.

The test hooks are not in the patch. They simulated the AI answers, slowed down the transcript's way into the field and set
up the second copy of the chat, the recorded voice message and its transcript, the post suggestion, the forum, the group
with slow mode, a very long text and a slow database.

Nineteen unit tests in `ChatInterfaceStatePersistenceTests` pass. Sixteen of them are new: storage, shelving, swap, reply,
a deleted reply target, the limit, Undo, the same chat open twice and a text written after a send. They were last run in
the previous version; the code they test has not changed since.

Five new unit tests in `ChatTextInputPanelDictationReplacedTextTests` pass: what happens to Enhance and to a transcript's
send when another text comes into the field. Three of them fail with the previous behavior.

Covered by unit tests or by reading the code, not seen on screen: Undo when a chat has more than five drafts, a table kept
when the chat is open twice, a short text with its own reply kept there too, a card tapped after Send during dictation, and
a switch to another topic right after Send on a transcript.

Not checked:

- a real account, a real server and a physical device;
- the real AI service, and recording or dictation with a real microphone;
- channels and their direct messages;
- other screen sizes, iPad, and right-to-left languages;
- the picture of a custom emoji in a preview: it cannot be downloaded offline, only its place was seen.

Known limits:

- Finish Later is offered for what is written in the text field, not for attached media, files or forwarded messages.
- It is not offered where the text field exists only because a message was chosen to reply to, such as the shared list of
  a channel's direct messages: without the reply, the field would disappear together with the draft.
- With the same chat open twice, a text erased on one screen can come back as a draft from the other screen, which still had
  it. Keeping a spare text was preferred to losing one.
- There too, if one text is only the beginning of the other and has no reply of its own, it counts as an earlier version of
  it and does not become a draft.
- In bots that open a new topic for every message, the chat moves to the new topic after you send, and the drafts stay in
  the main chat. They are not lost, but you have to go back for them. Found by reading the code.
- After dictation, Telegram's Enhance button covers part of the lowest card until you edit the text.
- A tap on a card at the very moment a message is being sent may not register. The draft stays in its card; tap again.
- When a group becomes a supergroup, its drafts stay with the old group.
- Drafts stay on this device and are not synchronized. The chat list does not mark a chat that has them.
- If the app freezes for most of a second while Send is held, the message can be sent although the menu opens. This was
  seen only on an overloaded Mac, without touching Finish Later, so it appears to come from the existing Send button.

## License

GPL v2, see [`LICENSE`](LICENSE). Telegram for iOS is developed by Telegram; this is an independent prototype, not an
official one.
