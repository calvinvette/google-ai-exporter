# Google AI Exporter

A dependency-free browser bookmarklet that exports a Google AI conversation as a
Markdown file. It preserves questions and answers, links, lists, tables, and
code blocks while removing UI controls and generated-AI notices.

## Usage

1. Copy the contents of
   [`export-google-ai.bookmarklet.txt`](export-google-ai.bookmarklet.txt) into a
   new browser bookmark.
2. Open a conversation on Google AI.
3. Run the bookmark. The conversation is downloaded as a timestamped
   `.md` file and, where permitted by the browser, copied to the clipboard.

The readable source is in [`export-google-ai.js`](export-google-ai.js). The
smaller runtime copy is in [`export-google-ai.min.js`](export-google-ai.min.js).

## License

This project is licensed under the [MIT License](LICENSE).
