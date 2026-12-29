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
4. If the field already has text, the two change places, so neither is lost.
5. If you had only picked a message to reply to, that reply stays, unless the draft has a reply of its own. Then a
   note says so, with Undo.
6. If the message a draft replies to has been deleted since, the text returns on its own.
7. The cross deletes a draft, with Undo. A chat keeps up to five drafts; at the limit, Finish Later explains why and
   leaves the text in the field.

The drafts step aside while you edit or select messages, search in the chat, or use an input panel other than the text
field.

## How it is built

- **`ChatInterfaceState`**: `shelvedDrafts`, stored with the rest of the chat's compose state, per chat and per topic.
  Shelving, restoring, the limit and Undo are pure functions of that state.
- **`ChatSendMessageActionUI`**: the menu item.
- **`ShelvedDraftsPanelComponent`** (new): the cards. Custom emoji are drawn as emoji; a draft that is only a table or
  a photo is shown as in the chat list.
- **`ChatControllerNode`**: places the cards in the existing panel stack above the field and handles taps and toasts.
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

Checked on screen in the iPhone 17 simulator (iOS 27.3) with the demo account:

- the whole path in the video, and swapping a draft with text already in the field;
- the cards return after selecting messages and cancelling, and after closing the in-chat search;
- restarting the app keeps the drafts and their replies;
- five drafts with scrolling, and the explanation at the limit;
- Undo after deleting a draft, also after switching to another topic: the draft returns to its own topic;
- replacing a chosen reply, with Undo;
- a deleted message that a draft replied to: the text returns without it;
- previews of multi-line text and of a table; a forum topic; light and dark themes.

Ten unit tests in `ChatInterfaceStatePersistenceTests` pass. Seven of them are new: storage, shelving, swap, reply, a
deleted reply target, the limit and Undo.

Not checked:

- a real account, a real server and a physical device;
- channels, other screen sizes, iPad, and right-to-left languages;
- the picture of a custom emoji in a preview: it cannot be downloaded offline, only its place was seen.

Known limits:

- Finish Later is offered for text only, not with media, files or forwarded messages.
- Drafts stay on this device and are not synchronized. The chat list does not mark a chat that has them.
- If the app freezes for most of a second while Send is held, the message can be sent although the menu opens. This was
  seen only on an overloaded Mac, without touching Finish Later, so it appears to come from the existing Send button.

## License

GPL v2, see [`LICENSE`](LICENSE). Telegram for iOS is developed by Telegram; this is an independent prototype, not an
official one.
