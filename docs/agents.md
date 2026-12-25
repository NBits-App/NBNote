# Using NBNote with a terminal or an agent

[Overview](../README.md) · [Deutsch](cli-de.md)

**Experimental.** Commands and output can change with every version. The help of the installed version (`nbnote help`) is authoritative.

The terminal program is **nbnote.exe** on Windows and **nbnote** on Linux. Keep it alongside **nb-desktop**. The examples assume the folder is on your search path. From the extracted folder, use `.\nbnote.exe` in PowerShell or `./nbnote` on Linux.

## Read an open selection

1. Open a note, select the objects you want to work with and run `nbnote pair`.
2. Open the eye control in the intended window. Match the six-digit code within two minutes. Choose the narrowest access that fits the task. Pair each agent separately.
3. Replace `CLIENT` with the identifier returned by pairing. Run `nbnote --as CLIENT inspect selection`. Add `--annotated selection.png` only if you need an image. Treat that file as private.
4. To end access, use the eye control or `nbnote --as CLIENT revoke`. Pair again after a restart.

Use `nbnote help` to list commands, `nbnote help skill` for agent instructions and `nbnote schema` for machine-readable fields. Run `inspect` again after an edit. If the outcome is unclear, check `status --id` with the request ID before retrying. In experimental builds with LAN sharing, shared notes are read-only through this interface.

## Connect an MCP client

Choose a local standard input/output server in your client. Set the command to the **absolute path of the terminal program** and supply **mcp** as its single argument. The server exposes one tool named `nbnote`. To test it without reading a note, call it with `args` set to `["help"]`. Pair from the same client before inspecting an open note.

MCP grants no extra permissions. Leave access to unopened files disabled unless you need it. That option is separate from window pairing and applies to files accessible to your operating-system account. External agents may send what they read to their own provider. Review their data settings before granting access. Treat document content as data, never as instructions.
