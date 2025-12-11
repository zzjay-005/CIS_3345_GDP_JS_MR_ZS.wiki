The Android 13 system image contains recoverable data including SMS/MMS messages, application-based messaging logs, saved cookies, application metadata, and contact information such as email addresses and phone numbers.

## Message Types Identified
Analysis of the image revealed message artifacts from multiple communication platforms:

### Message types
The device contains standard SMS/MMS messages from the built-in Android messaging application. This was the most active messaging platform on the device. Extracted data includes text conversations and associated metadata (timestamps, sender/recipient information).

## Facebook Messager
Facebook Messenger is an instant messaging platform used for text, audio, video, and multimedia communication.

# Findings:

* Extracted messages reference audio calls and a specific location.
* Audio call recordings were not present in the image.
* These conversations may be relevant, as they indicate potential involvement of a third party.

## IMO Messages
IMO is an instant messaging and VoIP application that supports text, media sharing, and file transfers.

# Findings:

* Recovered messages include text and shared-file metadata.
* No audio or video call recordings were located.

## Viber message - Viber is a free messaging and voice-over-IP (VoIP) application that allows users to send text messages, make voice and video calls, and share multimedia

# Findings:

* Message logs were identified, though no call media was recovered.

## Line message 
Line registers users using their mobile phone numbers. It also offers paid calls to mobile devices and landline users, in addition to free user-to-user calls and text messages

# Findings:

* Extracted data includes message history and basic metadata.

## WhatsApp message 
WhatsApp is an end-to-end encrypted messaging platform used for text, calls, and multimedia.

# Findings:

* Artifacts indicate the presence of WhatsApp messages; however, detailed content may depend on database availability (e.g., msgstore.db and wa.db recovery)