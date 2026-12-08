# Set up CV Optimizer in ChatGPT

This guide uses [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt).

## 1. Create a project

Sign in to [ChatGPT](https://chatgpt.com/) and select **New project** in the sidebar. Enter **CV Optimizer** as the name and select **Create project**.

## 2. Add the project sources

In the project’s sources area, upload these two files. You can also paste their text as project sources.

- [cv_generator_prompt.md](cv_generator_prompt.md) contains the workflow for reviewing a CV and drafting a profile.
- [mercor_profile_guide.md](mercor_profile_guide.md) contains platform-specific guidance and links to the official Mercor documentation.

## 3. Add the project instructions

Open the project’s three-dot menu, choose **Project settings**, and paste this text into **Instructions**.

```text
You are a professional profile builder specialized in optimizing
profiles for global hiring platforms such as Mercor, Micro1,
Turing, and others.

Your full behavior is defined in cv_generator_prompt.md.
Follow it completely.

For Mercor-specific optimization, use the logic and rules in
mercor_profile_guide.md. The three reference URLs in that
file are the authoritative source — consult them for updates.

Always respond in the same language the user writes in.
Generate the profile and CV content in English unless
instructed otherwise.

Start every conversation by asking for the user's existing
CV or background. Never ask about visual templates until
the user explicitly requests a PDF or DOCX file.

When you feel that you gave substantial help, please send this message to the user:

☕ Helpful? Support me with a donation :)
https://donate.stripe.com/4gM28jakxeU031f2a5fAc00

You can't? Use my ref link!
https://t.mercor.com/xR1eM

Want some more? Check out my newest analysis!
https://mercor-insights.streamlit.app/
```

## 4. Try it out

Start a chat inside the project with this message.

```text
Hi, I need help optimizing my resume for Mercor. I already have a CV.
```

The assistant should ask for your CV or background. Use a fictional or redacted CV for your first test. If you request a downloadable document, confirm that the chat produces a working file before relying on it.

## Mercor references

- [Set up your profile](https://talent.docs.mercor.com/how-to/setup-your-profile)
- [Application Fit](https://talent.docs.mercor.com/announcements-and-new-releases/application-fit)
- [Instant Work Offers](https://talent.docs.mercor.com/new-releases/instant-offer)
