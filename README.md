# <img src="extension/icons/libreharp-42.png" height="32" alt=""> LibreHarp

Offline English spelling and grammar checking for LibreOffice Writer, powered by Harper. Review suggestions in the sidebar or act directly from the right-click menu. Set rules and vocabulary for each document, project, or personal profile.

![LibreHarp in Writer with the spelling correction menu and review sidebar open](docs/images/libreharp-in-writer.png)

## Install

LibreHarp runs on Linux x86-64 and requires LibreOffice with Python 3.11 or later.
The `.oxt` includes Harper and the helper for running custom Weir rules offline.

1. Download the `.oxt` from the [latest LibreHarp release](https://github.com/kaustubhmote/libreharp/releases/latest).
2. Add the OXT in LibreOffice's **Extension Manager** and restart LibreOffice.
3. Choose **LibreHarp → Open sidebar**.

For underlines and right-click suggestions, choose **LibreHarp → Use LibreHarp for English checking**. This changes the profile's English checkers. **Restore previous English checkers** switches them back.

Use **LibreHarp → Enable suggestions** to turn LibreHarp checking on or off across Writer. The toggle remembers your choice after restart.

[Changelog](CHANGELOG.md) · [Build and test](docs/TESTING.md) · [0BSD license](LICENSE) · [Third-party notices](THIRD_PARTY.md)

Maintained by Kaustubh R. Mote, with AI development assistance from Codex.
