# Contributing

Thanks for adding a prompt. Keep it useful and consistent with the rest of the repository.

## Format

One prompt per pull request, in the matching file under `prompts/`. Follow the six-slot skeleton:

```text
genre, tempo, instruments, texture, mood, vocal
```

Rules:

- 8 to 14 comma-separated items, all lowercase, plain text
- Include a BPM number and the vocal slot (`no vocal` or a vocal description)
- No artist names, no links, no lyrics
- Keep the existing numbering and add the new prompt at the end of the file

Example:

```text
lo-fi hip hop, 82 bpm, dusty rhodes piano, vinyl crackle, muted jazz drums, warm sub bass, rain on window, calm focused mood, no vocal
```

## Adding a new style

If your prompt does not fit any of the ten existing styles, open an issue first and suggest the style name and a one-line description. A new style starts with 10 prompts.

## License

By contributing you agree that your prompts are released under CC BY 4.0, the same license as this repository.
