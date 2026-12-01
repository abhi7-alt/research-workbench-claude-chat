# Research Workbench — Claude Chat Adaptation

This repository contains two import paths for the Research Workbench Claude Chat adaptation.

## Downloads

- **Claude plugin package (paid Claude plans):** [Research_Workbench_Claude_Chat_Plugin_1.0.0.zip](https://github.com/abhi7-alt/research-workbench-claude-chat/raw/refs/heads/main/downloads/Research_Workbench_Claude_Chat_Plugin_1.0.0.zip)
- **Individual skill ZIPs (Free plan route):** [Claude_Free_Plan_Individual_Skills_Uploads.zip](https://github.com/abhi7-alt/research-workbench-claude-chat/raw/refs/heads/main/downloads/Claude_Free_Plan_Individual_Skills_Uploads.zip)

## Installation

### Plugin route
Upload the plugin ZIP using Claude's custom plugin upload interface, where available on your plan.

### Individual skills route
Extract the individual-skills ZIP and upload each inner skill ZIP separately through Claude's Skills interface.

## Preservation and limitations

This is a Chat-compatible adaptation based on the audit materials supplied for this build. It does not replace the original Claude Code installation or modify any original files.

Regular Chat does not natively execute Claude Code hooks, local CLI commands, or independent subagents. The included agent definitions are retained as reference/instruction files; their native subagent runtime is not reproduced here. Some skills reference local tools or assets that were not included in the provided audit export. The `learned` skill definition was also not available in the export and is therefore not included.

Review `docs/CHAT-COMPATIBILITY-AND-PRESERVATION.md` inside the plugin ZIP before installation.
