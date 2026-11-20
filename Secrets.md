# Secrets

When an agent needs a token, password or environment file, ask it to use **secret_ask**. Enter the value in the panel's secret form, not in the composer. The session receives a file path rather than the value in its conversation.

## Fill in or replace a credential

Open the secret card or pending move and press **Fill in**. Read the destination path and the template. **Hide** masks the text on screen; **Save** writes the file. If that name already exists, the form warns that saving replaces it. This is also how to rotate a token.

The form does not save a draft in browser storage. Closing it discards unsubmitted text. In **Settings → Secrets**, inspect saved names, sizes and times, or delete a file after confirmation; that list does not reveal its contents.

By default files live in `~/.local/state/aacpanel/secrets`, moved by `XDG_STATE_HOME`. The directory is owner-only (`0700`) and files are `0600`. They remain until removed. The receipt tells the agent the path, key names and empty fields, never the values. The agent should pass the file to its consumer, for example as an env file or password stdin, without printing it.

## Protection and limits

The panel keeps values out of its transcript receipts, push, database and action logs. Its file reader and `file_send` refuse the secrets directory, including paths that resolve into it.

The agent still runs as the file's owner and can read it. A command that prints the file, an environment dump, shell tracing or an error containing a credential can put it back in the transcript. Treat backups of these files as secrets too.

Use a trusted [access route](Access). A domain reverse proxy terminates TLS before forwarding to the panel; LAN TLS terminates at the panel, and Tailscale uses its configured local serving path. Pasting from a password manager also avoids teaching a phone keyboard the credential.
