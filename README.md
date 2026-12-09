# Rodney AI — Public Project Overview

Rodney AI is an independently developed Windows desktop assistant. The project explores ways to make AI help available alongside everyday desktop work, including live audio transcription, contextual chat, document support, interview preparation, and user-controlled screen assistance.

## Project goals

- Keep the assistant available in a compact desktop overlay.
- Let users review live speech transcripts and ask follow-up questions.
- Provide help grounded in documents or a specific application window the user chooses to share.
- Make audio and screen sharing opt-in, visible, and easy to stop.
- Improve reliability and avoid presenting uncertain descriptions as facts.

## Current status

Rodney AI is under active development and testing. This repository currently contains a project overview only; it does not include the application source code or a production release. Public download, usage, and dependency figures are not available yet.

## Privacy approach

Audio and screen features are intended to be explicitly controlled by the user. Screen assistance is designed around selecting a single application window, sending reduced frames only during an active share, and keeping those frames in memory rather than saving them. The application also uses Windows capture-exclusion checks for its private windows where supported.

## Contributions and contact

This page is a public project profile. It does not currently accept code contributions. Feedback about the project overview can be shared through GitHub Issues if they are enabled for this repository.
