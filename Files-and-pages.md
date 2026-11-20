# Files and pages

Files travel in both directions. Use the attachment control to give the agent a file; ask it to “send me the file” when a finished result should appear as a card.

## From you to the session

Attach the file in the conversation and send it. Uploads land on the host in the executor's files directory, owner-only, and the session receives their paths. Codex can receive images as image input and other files by path.

The default upload directory is `~/.local/share/aacpanel-exec/files`; `XDG_DATA_HOME` or `AACP_FILES` can change it. Uploads are swept after a week. Ask the agent to copy an input into a permanent project location if it must remain available.

## From the session to you

The agent calls **file_send** with finished file paths and an optional caption. The feed shows a file card for screenshots, reports and built artifacts. **Files are not copied:** the card opens the original path. Moving or deleting the file breaks that card, so the agent must keep it on disk.

A relative path is resolved from the session directory; `~` names its home. Paths in the executor's secrets directory are refused, including links into it. A file path mentioned in text can also be opened, but `file_send` puts the result explicitly in front of you.

| File | View |
|---|---|
| Browser-supported picture | Image view with zoom. SVG is downloaded rather than displayed inline. |
| PDF | Document view at a desk; an open/download route on the phone. |
| Audio / video | Player using ranges; a missing browser codec may require saving it. |
| Markdown / text / code / CSV / TSV | Document, code or table view; long text has **Show more**. |
| HTML | Read as a complete document up to 8 MB; larger pages are saved rather than partially drawn. Local-file HTML does not run scripts. |
| Executable / unsupported binary | File information or download rather than execution. |

Ordinary downloads, pictures and PDFs have a 128 MB ceiling. Streaming audio and video can exceed it. The viewer reports limits instead of pretending a partial file is complete.

## Copies of published pages

The optional **Page copies** hook saves the HTML of a published Artifact page on the host. Its card offers the local copy and the original link, so reading the copy does not require signing into the publishing account.

The copy contains only the page: external assets and supporting files can be missing. It runs scripts in an isolated sandbox without the panel's origin. This differs from opening a local HTML file, whose scripts are disabled. Without the hook, only the original link is available.

Page copies are cleaned by age, count and total size. Keep an original or export for long-term use. Back up needed files and agent data as described in [Data and backups](Data-and-backups).
