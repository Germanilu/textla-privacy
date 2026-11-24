# Textla Privacy Policy

**Last updated:** 24 November 2026 · Applies to Textla version 2.1.0 and later

Textla (formerly CleanWrite) is a Chrome extension that summarizes web pages and helps you act on the text you select — summarize, explain, reply, rewrite, translate and similar actions — using the AI built into Chrome. It is developed by Luciano Germani, Barcelona, Spain ("we").

**In short:** Textla works on your computer. We have no servers, we do not collect your data, and the text you work on is never sent to us or to anyone else.

## 1. What Textla accesses

**Text you select.** When you choose "Textla: Ask AI" from the right-click menu or press the keyboard shortcut, Textla reads the text you have selected on that page so it can apply the action you choose.

**The page's main text, when you ask for a page summary.** When you choose "Textla: Summarize this page", click "Summarize this page" in the toolbar popup, or press the shortcut with nothing selected, Textla reads the main text of the current page (it ignores menus, headers, footers, sidebars and comments) in order to summarize it.

Textla does nothing on a page until you take one of these actions, and it does not run on pages in the background.

**Your settings.** Textla stores your own saved actions (button name and instruction), your default translation language and your Clean text settings in your browser's storage (`chrome.storage.sync`). If you have turned on Chrome sync, Chrome syncs these settings to your Google account. They never contain the text you work on or the results.

## 2. How your text is processed

All AI features use the AI built into Chrome (Gemini Nano), which runs on your own computer through Chrome's built-in APIs (Prompt, Summarizer, Translator and Language Detector). The text is processed on your device and is **not** sent to us, to any server or to any third party.

For languages the on-device model does not support directly (for example Italian or Portuguese), Textla uses Chrome's on-device translator to translate the text into English, applies the action and translates the result back. This also happens on your computer.

The first time you enable AI, Chrome itself downloads its AI model from Google. That download is done and governed by Chrome and Google, not by Textla. Google's terms and privacy policy apply to Chrome and its built-in AI.

The **Clean text** feature uses simple local rules and no AI at all.

Textla makes no network requests of its own.

## 3. What we do not do

- We do not collect, store or transmit your personal data or the text you work on.
- We do not use analytics, cookies, tracking or advertising.
- We do not sell, rent or share any data.
- Textla does not copy anything to your clipboard unless you click **Copy**.
- Textla does not change the page unless you click **Replace** or **Insert below**, and then only in the field where you selected the text.

## 4. Permissions

| Permission | Why Textla needs it |
|---|---|
| `contextMenus` | To show "Textla: Ask AI" and "Textla: Summarize this page" in the right-click menu. |
| `activeTab` | To access the current tab only when you choose a Textla action, click the toolbar button or press the shortcut. |
| `scripting` | To show the Textla panel on that page at that moment, read the selected text or the page's main text, and write the result if you click Replace or Insert below. |
| `storage` | To keep your saved actions and settings in your browser. |

Textla does not request access to all websites.

## 5. Data retention and deletion

The text you work on and the results are held in memory only while the panel is open. Settings and saved actions stay in your browser (and in Chrome sync, if enabled) until you delete them in Textla's options or uninstall Textla.

## 6. Your rights

Because we do not collect or store personal data, we have no personal data about you to access, correct or delete. If you have a question or a request under data protection law (such as the GDPR), contact us and we will answer.

## 7. Children

Textla is not directed at children.

## 8. Changes from earlier versions

Version 1 of the extension (then called CleanWrite) sent selected text to an external AI service (Groq) for its AI features. Since version 2.0.0 this no longer happens: all AI processing runs on your device. In version 2.1.0 the extension was renamed Textla and added page summaries, which read the page's main text only when you ask for it.

If a future version adds features that send text off your device (for example, using your own API key with a cloud AI provider), we will update this policy before releasing it and explain clearly what is sent and to whom.

## 9. Contact

lucianogermani93@gmail.com
Luciano Germani, Barcelona, Spain
