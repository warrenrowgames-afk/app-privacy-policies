# Warren AI Privacy Policy

**Effective date:** 29 December 2026<br>
**Last updated:** 29 December 2026

**Developer:** Warren Row Creative<br>
**Application:** Warren AI<br>
**Contact:** privacy@warrenrow.com

## 1. Summary

- Warren AI runs AI models on your Android phone. Your chats are processed on the phone, and replies are never written by a cloud AI service. If you turn on web search for a chat, the start of each message you send there is used as a search query (section 5).
- There is no account, no advertising, no analytics, no crash reporting and no tracking.
- Offline is the default. The App goes online only to download a model or other file you choose, or to run a web search you have turned on.
- What the App keeps stays on your phone. Its private storage is excluded from cloud backup and from transfer to a new phone. Pictures you make are saved to your gallery.
- We, Warren Row Creative, do not receive your chats, files, recordings or pictures. The only information we receive is what you choose to send us by email.

## 2. Introduction

Warren Row Creative ("we", "us" or "our") makes Warren AI ("the App"). This policy explains what information the App handles, where it goes, and the choices you have. It applies to the App on Android.

## 3. How Warren AI works

The App downloads AI models to your phone and runs them there. When you chat, ask about a document, translate, read text from a picture, generate an image or use voice:

- your words, files, pictures and recordings are processed on your phone;
- replies are generated on your phone;
- no internet connection is needed once the model you use has been downloaded.

## 4. Information kept on your phone

The App stores the following in its private storage on your phone, except pictures you make, which go to your gallery. We cannot see any of it.

**Chats.** Your messages, the replies, chat titles and summaries, and the sources a web search found for a reply. Chats are encrypted with a key held in your phone's Android Keystore, so they cannot be read on another device. You can choose not to save chats, and you can delete any chat.

**Memory.** If you use Memory, the App keeps only the things you ask it to remember, encrypted. When Memory is on, they are given to the AI model on your phone with each message. You can edit, delete or stop using them at any time.

**Your files.** When you add a document to Your files, the App keeps only the text taken from it, encrypted. The original file is not changed. You can remove a file at any time.

**Voice notes and audio.** A voice note is recorded to a private file and transcribed on your phone. The recording is deleted once its text is ready, unless you choose to keep it. Audio files you share to the App are also transcribed on your phone.

**Pictures and documents.** Text in photos and documents is read on your phone. In Translate you can choose a photo or take one with the App's camera. The camera runs only while its screen is open. A photo you take there is held in memory while you use it. It is not saved to your phone or your gallery, and it is not sent anywhere.

**Pictures you make.** Pictures made in Image mode are created on your phone and saved to your gallery, in Pictures/Warren. Other apps that can see your gallery can see them, and your gallery's own backup, such as Google Photos, may upload them if you have turned it on.

**Content shared to the App.** Text, audio files and skill files you send to the App from another app (with the share sheet or the text-selection menu) are read from what you shared and processed on your phone.

**The Warren keyboard.** The keyboard is optional. You turn it on in Android's settings and can turn it off there at any time. It has no keys of its own: you switch to it to use an action, such as Rewrite or Reply, and then go back to your usual keyboard. It does not record what you type with your usual keyboard.

**What the keyboard reads.** It reads the text box you are in when you tap an action, and again to check that a finished draft still fits it. It reads your clipboard only when you tap Reply or Paste chat. Android tells it which app you are in and what kind of text box it is. It does not read boxes that the other app marks as password, number or phone fields.

**What the keyboard saves.** Messages that you add with Paste chat are saved in the App's Chats, with the name of the chat and of the app you are using. They can include messages that other people sent you. They are encrypted like your other chats, so you can carry on later. You can turn this off with "Save chats Warren reads", and you can delete a saved chat at any time. If you have chosen not to save chats, these are not saved either.

**What the keyboard sends.** Nothing. The AI model runs on your phone. When you tap Insert or Replace, the draft goes into the text box of the app you are using, and that app handles it under its own privacy policy. The keyboard never presses send for you.

**Settings and models.** Your preferences (for example the chosen model, response style or a custom search server address), downloaded models and other downloaded packs.

**Search service keys.** If you add your own key for Tavily or Brave Search, it is encrypted on your phone. It is sent only to the service it belongs to. You can remove it at any time in Settings, then Web search.

**Device information.** The App checks things like available memory, storage and processor features to choose models that will run well. While you set up the Warren keyboard, it also checks which keyboards are turned on, so it can show you the right steps. This stays on your phone.

## 5. When the App uses the internet

The App has two network modes:

- **Offline** (the default). The App makes no network requests, except a single model download that you approve.
- **Online.** The App may download the models and packs you choose, and may run web searches if you have turned web search on.

Offline mode applies to the App only. It does not stop other apps or Android itself from using the internet.

When the App connects to a server, that server receives your IP address and basic connection details, as with any internet request.

### Downloads

Models and other files (such as text-recognition language data and the search ranking pack) are downloaded from the services that host them: Hugging Face, GitHub, and Qualcomm AI Hub (hosted on Amazon Web Services). A list of public search servers is fetched from searx.space at most once a day if you use public SearXNG servers. Downloads send nothing about you beyond what any internet request contains.

### Web search

Web search is off unless you turn it on for a chat, and it never runs in Offline mode. When it runs, the App sends a search query to:

- **Wikipedia** (Wikimedia Foundation);
- if you turn it on, a **SearXNG** server: either a public server run by a third party, or a server address you enter yourself; and
- if you choose one and add your own key, a search service: **Tavily** or **Brave Search**.

These run at the same time, so one message can be sent to more than one of them.

The search query is your message, trimmed to its first 200 characters. If your message is a follow-up question, such as "how old is he?", the App may add up to eight words from an earlier question that it already searched for in the same chat, so that the search makes sense. No AI model rewrites the query. Leave out anything you do not want to send. Nothing else from your chat, Memory or Your files is sent.

With the query, Wikipedia and SearXNG servers receive a language code, and Brave Search receives your phone's language and country settings. Wikipedia also receives the App's name and version. Tavily and Brave Search receive your key.

Your key belongs to your own account with Tavily or Brave, so that service can link your searches to your account. It may keep them, and handles them under its own terms and privacy policy, not ours. When you tap "Save and check" or "Check key", the App runs one search for the word "weather" to test the key.

The results are used on your phone to write the reply. We do not receive your searches or your key. Wikipedia and SearXNG servers handle the requests under their own policies. Public SearXNG servers are run by independent operators we do not control.

## 6. Information we receive

We receive information only when you send it to us yourself:

- **Image reports.** In Image mode you can report a picture. This opens your own email app with a message addressed to feedback@warrenrow.com. The picture is never attached. The description you typed is included only if you tick the box. Nothing is sent until you send the email.
- **Emails to us.** If you write to us, we receive your email address and what you write.

We use these emails only to reply, to look into the report, and to improve the App's safety. We keep them for as long as needed for that purpose and then delete them. Our lawful basis under UK GDPR is our legitimate interest in answering you and keeping the App safe.

## 7. Speech

- **Dictation** uses only your phone's on-device speech recognizer. If your phone does not have one, dictation is not available.
- **Voice mode** and **voice notes** use speech models that run inside the App on your phone.
- **Reading replies aloud** uses the voice you choose. The Kokoro and Supertonic voices run inside the App on your phone. If you choose your phone's own voice, the text goes to the text-to-speech engine set in your phone's settings. That engine is a separate app made by another company (often Google or the phone maker), and its handling of the text is covered by its own privacy policy.

## 8. Permissions

The App asks for only these Android permissions:

- **Internet**: to download models and run web searches, as described above.
- **Microphone**: for dictation, voice mode and voice notes. Asked for the first time you tap the microphone.
- **Camera**: to take a photo of text in Translate. Asked for the first time you open the camera there. If you say no, you can still choose a photo instead.
- **Biometric**: for the optional App lock. Your phone confirms it is you (fingerprint, face, PIN, pattern or password); the App never receives your fingerprint, face or screen-lock data.
- **Notifications**: to show the progress of a download. Asked for the first time you download something, on Android 13 and later.
- **Background downloads**: to keep a download going, and the phone awake, after you leave the App. Android does not ask you about this.
- **Set alarms**: only for Phone actions, a beta feature that is off by default. It opens your clock app with the alarm or timer filled in. Android does not ask you about this.

The App has no location, contacts or storage permission. Files are opened only when you pick them in Android's file picker. You can change permissions in your phone's settings.

## 9. Storage, backup and deletion

- App data stays in the App's private storage on your phone, except pictures you make, which are saved to your gallery, and anything you choose to save or share elsewhere.
- The App excludes its private storage from Android cloud backup and from device-to-device transfer. Chats, Memory, Your files and settings are not copied to Google Drive or to a new phone.
- You can delete chats, Memory items, Your files entries, voice notes, search service keys and models inside the App.
- Uninstalling the App, or clearing its storage in Android settings, deletes everything in its private storage. Pictures in your gallery stay until you delete them there.

## 10. Sharing

We do not sell, rent or share your information. The App has no advertising or analytics partners.

Information leaves your phone only when:

- the App downloads a file or runs a web search (section 5);
- you choose to share or export something, for example a reply, a picture or a file, using Android's share sheet. Where it goes is up to you;
- you put a draft from the Warren keyboard into another app;
- you email us (section 6).

## 11. Third-party services

The App connects to, or works alongside, these services. Each has its own privacy policy.

| Service | When | What it receives |
|---|---|---|
| Google Play | Installing and updating the App | Handled by Google under its own terms |
| Hugging Face, GitHub, Qualcomm AI Hub / Amazon Web Services | Downloading models and packs | IP address and the file requested |
| searx.space | Fetching the public SearXNG server list | IP address |
| Wikipedia (Wikimedia Foundation) | Web search | Search query, language, IP address |
| SearXNG servers (public or your own) | Web search, if turned on | Search query, language, IP address |
| [Tavily](https://www.tavily.com/privacy) | Web search, if you choose it and add your key | Search query, your key, IP address |
| [Brave Search API](https://api-dashboard.search.brave.com/documentation/resources/privacy-notice) | Web search, if you choose it and add your key | Search query, your key, language and country, IP address |
| Your phone's text-to-speech engine | Reading replies aloud, if you choose your phone's own voice | The text read aloud |

## 12. Adult content and children

Adult content is restricted by default: the App asks the AI to avoid adult and harmful content and hides unrestricted models. Turning the restriction off requires you to confirm that you are 18 or over.

The App is not directed at children under 13. We do not knowingly collect information from children. If you believe a child has emailed us personal information, contact us and we will delete it.

## 13. Security

Chats, Memory, Your files and search service keys are encrypted on your phone with a key held in the Android Keystore. Network connections use HTTPS. You can turn on App lock to require your phone's screen lock or biometrics to open the App. No system is perfectly secure, so please also keep a screen lock on your phone and keep Android up to date.

## 14. Your rights

Depending on where you live (for example under UK GDPR or EU GDPR), you may have the right to access, correct or delete personal information we hold, to object to or restrict how we use it, and to complain to a data protection authority. In the UK this is the Information Commissioner's Office (ico.org.uk).

The only personal information we hold is emails you have sent us. To exercise your rights over them, contact privacy@warrenrow.com. Information stored on your phone is under your control: you can view and delete it in the App or by clearing the App's storage.

## 15. Changes to this policy

We will update this policy when the App's features or data handling change, and change the "Last updated" date above. If a change means more information leaves your phone, we will say so in the App before it takes effect.

## 16. Contact

Warren Row Creative<br>
United Kingdom<br>
Email: privacy@warrenrow.com
