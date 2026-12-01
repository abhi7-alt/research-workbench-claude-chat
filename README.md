# Research Workbench — Claude Chat Adaptation

This repository contains the documentation for the Research Workbench Claude Chat adaptation.

## Package downloads

The ZIP packages have **not yet been uploaded to this repository**. They are available as direct attachments in the ChatGPT conversation where they were generated:

- `Research_Workbench_Claude_Chat_Plugin_1.0.0.zip`
- `Claude_Free_Plan_Individual_Skills_Uploads.zip`

To add the packages here manually, use **Add file → Upload files** and place them in a `downloads/` directory.

## Installation

### Individual skills route
Extract `Claude_Free_Plan_Individual_Skills_Uploads.zip` and upload each inner skill ZIP separately through Claude's Skills interface.

### Plugin route
Upload `Research_Workbench_Claude_Chat_Plugin_1.0.0.zip` using Claude's custom plugin upload interface, where available on your plan.

## Preservation and limitations

This is a Chat-compatible adaptation based on the audit materials supplied for this build. It does not replace the original Claude Code installation or modify any original files.

Regular Chat does not natively execute Claude Code hooks, local CLI commands, or independent subagents. The included agent definitions are retained as reference/instruction files; their native subagent runtime is not reproduced here. Some skills reference local tools or assets that were not included in the provided audit export. The `learned` skill definition was also not available in the export and is therefore not included.

Review `docs/CHAT-COMPATIBILITY-AND-PRESERVATION.md` inside the plugin ZIP before installation. The packages were not installed or tested inside Claude Desktop.
