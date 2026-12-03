# Overheard at Breakfast

**Platform:** TryHackMe | **Difficulty:** Easy | **Category:** OSINT

## Overview

The room puts you in the role of a hotel guest who overhears a conversation at the breakfast terrace and screenshots it before it disappears. The screenshot contains enough information to track down an account that was never meant to be found. The goal is to use the details in the chat to locate that hidden account and retrieve the flag.

## Tools used

- Google (to identify the tool mentioned in the chat)
- Gravatar (to look up the email address)
- CyberChef (to decode the string I found)

## Walkthrough

### 1. Reading the screenshot

The room provides a screenshot of a Discord chat between two users, "Ponzi" and "Lambo".

- Lambo says he no longer uses social media, but used to use a **free tool that let him upload a profile and link other media accounts**. He wiped everything, and the tools name "started with a G, if I remember correctly".
- He shares his preferred contact email: `lambobytelotushotel@gmail.com`.

So the screenshot gives two pieces of information: a **hint about a tool** and an **email address** to look up.

<img width="1175" height="781" alt="conversation" src="https://github.com/user-attachments/assets/5b7f071d-6720-4f91-9218-94825e9b4630" />

### 2. Identifying the tool

I searched Google for "free tools to upload social media profiles and avatars". The result that matched the hint (starts with a G, lets you upload a profile and link other accounts) was **Gravatar**.

### 3. Searching the email on Gravatar

I searched the email address `lambobytelotushotel@gmail.com` on Gravatar. The profile returned an encoded string.

### 4. Decoding the string

The string was **Base64**-encoded, so I ran it through CyberChef which gave me the flag for the room.

## Key takeaways

- **Read everything in the evidence.** The whole challenge was solved by two small details in a casual chat: a half-remembered tool name and an email address.
- **Old accounts leave traces.** Services like Gravatar tie a public profile to an email address, so deleting your social media doesnt necessarily remove your footprint.
- **Encoded is not encrypted.** Base64 is just a way of representing data and offers no protection.

## How to defend against this

- Avoid sharing your personal or primary email address in chats and posts. Use separate emails for different purposes.
- Review and delete old profiles on services like Gravatar, not just your main social media accounts.
- Never store sensitive information in an encoded format and assume it is hidden.

## Resources I used

- Google search to identify the tool from the hint
- CyberChef
