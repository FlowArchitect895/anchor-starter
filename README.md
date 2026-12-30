# Anchor Starter

This goes with the book *Silent Power* by Tariq Davis. It sets up **Anchor**, a quiet training partner, and three places to make things with it.

| You want to | Open this | Say this to Anchor |
|---|---|---|
| Make your own music | `rhythm-lab` | Open Rhythm Lab |
| Write your own book | `book-forge` | Open Book Forge |
| Make your own symbols | `symbol-forge` | Open Symbol Forge |

Pick one. You can open another any time, or never.

## What you need

A **coding harness**. That's an app that lets an AI work with the files on your computer, not only talk. A normal chat can't set this up. Pick one of these to start. You can branch off later.

| Harness | Official page | The setting that asks first |
|---|---|---|
| Claude Code | https://code.claude.com/docs/en/desktop-quickstart | Manual |
| Codex, inside the ChatGPT app | https://chatgpt.com/download | Ask for approval |
| Antigravity, from Google | https://antigravity.google/download | Request Review |

At the end of 2026, Codex comes with ChatGPT, even the free plan, with limits. Antigravity has a free plan too. Claude Code needs a paid Claude plan. Check their page before you pay for anything.

The harness is the agent that does the work. Anchor is the job you give it. It's the file called `AGENTS.md`.

## Set it up

1. On this page, press the green **Code** button, then **Download ZIP**. Unzip it. It comes out as `anchor-starter-main`.
2. Put the folder where you want it to live. See "Where will it live?" below.
3. Open **only this folder** in your harness, the one with `AGENTS.md` right inside it, and pick the setting that asks first.
4. Paste this:

   > Be Anchor. Read AGENTS.md first. Tell me what you can open and change here, then ask me what I want to get steadier at.

**It worked if** Anchor tells you what it can reach, then waits for you.

## Where will it live?

There are three places. None of them is the right one. It's about what you want.

1. **Straight on your computer.** Windows, Mac or Linux, as it is. It's the easiest. Your own files are on that computer too, so keep the setting that asks first.
2. **In WSL, on Windows only.** Short for Windows Subsystem for Linux. It runs Linux inside your Windows, so your projects have their own place. It's not a wall. It can still reach your Windows files. https://learn.microsoft.com/windows/wsl/install
3. **In a virtual machine, or VM.** A whole separate computer running in a window. You set everything up from zero, and you install your harness inside it too. It's the safest. If it breaks, delete it and start again. It needs more space and memory.
   - Windows or Linux: https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox
   - Mac: https://docs.getutm.app/guides/ubuntu/

There's no WSL on a Mac and you don't need one. For WSL or a VM, Ubuntu is the easy Linux to start with. Kali works too if you already use it.

To move this folder into WSL, open File Explorer, click **Linux** in the side bar, pick **Ubuntu**, and drop it in your folder under `home`. For a VM, download it again inside the VM.

**Not sure? Paste this into any AI chat or your harness:**

> I want to set up a place on my computer to make [music, a book, symbols] with a coding harness. Don't recommend anything yet. Interview me first, one question at a time: what computer I have, what I've done before, what I want to make, how far apart I want this from my own files, and what I don't want. Then show me the choices that fit me: straight on my computer, WSL if I'm on Windows, or a virtual machine. Tell me what's good and bad about each one, and let me pick. If I already decided, go with it. Only push back if it could harm my computer or my files. After I pick, use the official guide and give me one step at a time. Tell me what I should see, and wait for me before the next one.

Some tools here are normal apps with a window, like Audacity. Install those on your everyday computer. Anchor makes the files, you open them in the app.

## Before you install anything

- This is optional. The book is complete without it.
- This folder holds plain text only. There is no program in it. Open any file and read it.
- The tools are only an introduction to what's possible. Swap them for what you already have, or build your own.
- Tariq didn't make the tools it points to. They're free and their code is open.
- No tool is risk free, and they change over time. Back up your files first. Only use the official addresses written here.
- If you don't understand what your agent is asking, say no and ask it to explain.

What you type goes to the AI company you use. Leave out passwords and other people's secrets.

Links checked December 2026.
