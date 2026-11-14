# study

`study` is a Claude Code plugin that teaches you one goal across as many sessions as it takes. It first finds out what you already know, then plans the shortest path from there to the goal, then teaches one reasoning step at a time with a check after each step. Later you can practice what you learned, and everything you were taught goes into a knowledge graph that later sessions read.

It works in a normal Claude Code chat: checks come in the chat as lettered multiple choice or as open questions, and you answer by typing. It runs in the terminal, the desktop app and VS Code.

The plugin is made only of instructions for Claude: skills and helper agents written in Markdown. It runs no programs of its own.

## Install

Install it from the Claude plugin directory.

Study keeps your goals, answers and knowledge graph as plain JSON files in a `Study-lite` folder in your home folder. Claude reads and writes them with its own file tools, so Claude Code asks before each write unless you allow the folder once. To allow it, add these rules to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Read(~/Study-lite/**)", "Edit(~/Study-lite/**)"]
  }
}
```

## Usage

- `/study <goal>` - start a goal, or continue an unfinished one. `/study stop` ends the session for now.
- `/practice [topic]` - practice what you were taught, with problems that don't say which idea they need. `/practice stop` ends it.
- `/graph` - write your knowledge graph as a Markdown page with a diagram.
- `/import-notes <path>` - add your own notes (markdown, text or PDF) to the knowledge graph. Import an edited file again to update it, or add `--remove` to take its ideas back out.

Claude can also look up what you studied when it would help an answer, without changing anything.

To see the `/study` plan as a task list on models newer than Opus 4.7, Sonnet 4.6 and Haiku 4.5, which leave Claude Code's task tools out by default, start Claude Code with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude` (or set that variable under `env` in `~/.claude/settings.json`).

Pictures and demos are saved in the goal's folder, and Claude gives you the path to open them in your browser.

## Privacy

- Everything Study saves stays in the `Study-lite` folder on your computer: your goals and plans, your answers, and the knowledge graph. The plugin sends none of it anywhere. Delete the folder to remove it.
- Claude writes these files with its own file tools, during Study sessions only.
- Helper agents run in the background during a lesson. The researcher checks facts with Claude's web search and web fetch tools, so its search terms leave your computer the way any web search does. The PDF reader reads PDFs you give it. The picture and demo helpers write files to the goal's folder.

## License

MIT. See [LICENSE](LICENSE). The method follows ideas from [LearnHarness](https://github.com/amosblomqvist/learnharness); no text or code is copied from it.
