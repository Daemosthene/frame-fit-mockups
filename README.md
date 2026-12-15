# Frame Fit Mockups

A Claude plugin for Etsy wall-art sellers: put your exact artwork into realistic framed-print
mockups, right in the chat. Built-in frame scenes, or your own frame photos. Your painting is
never redrawn.

## Install (customers)

**Claude (web, desktop, mobile):** add Frame Fit Mockups from the connector directory, or add the
connector URL `https://framefitmockups.com/mcp` under Settings → Connectors. Then ask Claude:
"Make Etsy mockups of my painting." A panel appears in the chat: choose your painting there and
press send on the message it puts in your chat box. Claude places your painting in each frame,
checks every mockup up close and shows the finished set with download buttons.

Optional: add `framefitmockups.com` to the allowed domains for code execution in Claude's
Settings (Capabilities). Then you can attach your painting to your first message and Claude
starts right away, with no panel.

**Claude Code:**

```
/plugin marketplace add Daemosthene/frame-fit-mockups
/plugin install frame-fit-mockups@frame-fit-mockups
```

Then ask Claude: "Make Etsy mockups for C:\path\to\my-painting.png". Claude uploads the file,
makes the mockups and saves them next to your painting.

The first time, Claude asks you to connect: a Frame Fit Mockups page opens, you click Connect,
and you're done. No email or password needed.

## What the tools can do

Frame Fit Mockups connects to one server, `https://framefitmockups.com/mcp`. Its tools only work on the seller's own
Frame Fit Mockups account. **Nothing is ever sent, posted or published to Etsy, email or anyone else.**

**Delete**
- `delete_my_uploads`: deletes every painting the seller uploaded and every mockup made from them, straight away, instead of waiting for the automatic 7-day deletion. Download links stop working. Claude only calls it when the seller asks.
- `remove_my_frame`: deletes one of the seller's own frame photos.

**Change or overwrite**
- `adjust_frame_corners`: replaces the saved outline of one of the seller's own frames with a corrected one.

**Pay**
- `get_upgrade_link`: creates a secure Stripe checkout link for full access ($7.99, one-time) and gives it to the seller. The tool never charges anything: the seller opens the link and pays on Stripe's own page, or doesn't.

**Change access**
- `activate_license`: unlocks full access on the seller's account with a license key from their purchase page.

**Create and save** (files on the seller's account, deleted after 7 days)
- `make_mockups` (opens the in-chat upload panel), `get_upload_link`, `create_mockups`, `finalize_mockup`, `add_my_frame`, and the panel's own helpers `panel_start`, `panel_render`, `panel_upload_link`.

**Read only**
- `look_at_artwork`, `look_at_frame`, `preview_mockup`, `list_frames`, `account_status`, `show_mockups`, `panel_finish`.

## What's in this repository

```
.claude-plugin/marketplace.json        the marketplace listing (this repo is the marketplace)
plugins/frame-fit-mockups/
  .claude-plugin/plugin.json           plugin manifest
  README.md                            what the plugin and its tools do
  .mcp.json                            connects to https://framefitmockups.com/mcp
  skills/make-mockups/SKILL.md         how Claude runs a mockup job
```

The mockup engine runs on the Frame Fit Mockups server (`service/` and `engine/` in the project
folder), not on the seller's computer.

## Plans

| | Free | Full access, $7.99 once |
|---|---|---|
| Finished mockups | 3 total | Up to 16 per painting |
| Built-in frames | Starter frames | Whole library |
| Your own frame photos | 1 | 20 |

## Privacy

Paintings and finished mockups are deleted automatically after 7 days. Your own frame photos are
kept until you remove them. See https://framefitmockups.com/privacy.
