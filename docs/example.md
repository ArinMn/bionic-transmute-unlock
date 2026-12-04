# Example — what you see after the unlock

Before the unlock, Bionic 1.2.0 build 2 shows only **Custom instructions for Auto Review** in the agent settings. There is no Transmute button in the session, no Transmute entry in the chat box, and no Base System Prompt field.

<img width="1002" height="430" alt="Before: only Custom instructions for Auto Review is shown" src="https://github.com/user-attachments/assets/f0d26b59-bb66-4fea-b22f-1f5e1c5a14cf" />

After the patch and a restart, the Transmute button appears at the bottom of your chat box session.

<img width="1099" height="278" alt="After: the Transmute button appears in the session" src="https://github.com/user-attachments/assets/0e67f522-e1c8-4d77-8a53-49fa6ea67283" />

Opening it shows the Transmute dialog. Under **Advanced** you will find **Base system prompt** — the field where the original prompt lives, and where the strict execution policy goes after it.

<img width="1359" height="1333" alt="Transmute dialog — Advanced, Base system prompt" src="https://github.com/user-attachments/assets/53f640fd-f7dc-45b3-bba9-85f4c461e9f1" />

<img width="1340" height="1342" alt="Base system prompt with the execution policy appended" src="https://github.com/user-attachments/assets/a15d179e-47a6-45dd-b9e0-7c3c1e46c0be" />

## What to check after the unlock

1. The button is at the bottom of the chat box session.
2. The dialog opens and shows Advanced → Base system prompt.
3. The original Base System Prompt is still there, intact.
4. The strict execution policy is appended after it, with the precedence rule at its start.

If any of those four is missing, see [troubleshooting.md](troubleshooting.md).

---

← [Back to the README](../README.md)
