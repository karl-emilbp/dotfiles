# Configs
Repository holding configs and dotfiles, grouped by tool.

```
├── agents
│   └── AGENTS.md            
├── bash
│   └── dev.sh
├── claude
│   └── .claude
│       └── settings.json
├── git
│   └── .gitignore
├── nvim
│   ├── autocmds.lua
│   ├── diffview.lua
│   ├── hidden-files.lua
│   └── tmux-navigator.lua
└── tmux
    └── tmux.conf            # tmux configuration
```

## Dev workspace
`bash/dev.sh` opens a tmux session per project:

```
dev              # open (or reattach to) the workspace for the current project
dev stop [-f]    # close it, optionally without asking
dev ls           # list open workspaces
```
