# Book Forge

Write your own book, from notes and voice memos you already have.

## The tools

### Whisper
- **What it is:** a free tool that turns recorded speech into text.
- **How it works:** you give it a voice memo and it writes down what you said. Once it's set up, it runs on your own computer. The first run downloads a large file.
- **How it connects:** Anchor runs it for you on the voice memos you put in `work`. It makes mistakes, so read the text yourself.
- **Code and official page:** https://github.com/openai/whisper

### novelWriter
- **What it is:** a free writing app that keeps a long book in small pieces.
- **How it works:** each scene or idea is its own page, and you drag them into order.
- **How it connects:** it saves plain text, so Anchor can read your project. Let Anchor read it, and do the writing yourself in the app.
- **Official site:** https://novelwriter.io
- **Code:** https://github.com/vkbo/novelWriter

### Pandoc
- **What it is:** a free converter for documents. It has no window.
- **How it works:** plain text goes in, and an ebook or a Word file comes out.
- **How it connects:** Anchor runs it for you when you say "make my ebook".
- **Official site:** https://pandoc.org
- **Code:** https://github.com/jgm/pandoc

### Sigil
- **What it is:** a free app for opening an ebook and fixing it by hand.
- **How it works:** you see the pages on the inside of the ebook and change one at a time.
- **How it connects:** open the ebook Anchor made with Pandoc, and fix what looks wrong.
- **Official site:** https://sigil-ebook.com
- **Code:** https://github.com/Sigil-Ebook/Sigil

## For the agent

1. Ask what I want this forge to become: a book, a journal, letters, or something else. Keep to that.
2. Install nothing on the first day. Ask me to put three notes in `work/notes`.
3. Show me which notes are about the same thing, and quote my own words. Then ask one question about the strongest one. I write the answer.
4. Never write my sentences for me. If I ask you to, give me a question first.
5. Suggest Whisper if I have voice memos. It needs Python and ffmpeg, so check for those first. Install it in its own Python environment inside this folder.
6. Suggest Pandoc when I have a few finished pages. Make the ebook with `pandoc work/my-book.md -o work/my-book.epub`.
7. Suggest novelWriter when the book gets long, and Sigil only when an ebook page needs fixing.

**Check:** `work/my-book.epub` opens and the first page is in my own words.
