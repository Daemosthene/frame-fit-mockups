# Frame Fit Mockups

Put your exact painting into realistic framed-print mockups for your Etsy listing photos, right in Claude. Use the
built-in frame scenes or photos of your own frames. Your painting is never redrawn, generated or altered: it is placed
exactly as it is, and Claude checks every mockup up close before you download it.

- **Website:** https://framefitmockups.com
- **How to use:** https://framefitmockups.com/docs
- **Privacy:** https://framefitmockups.com/privacy
- **Support:** Mimis.Brunnrr@proton.me
- **Server:** `https://framefitmockups.com/mcp` (set in `.mcp.json`)

## How it works

Ask Claude "Make Etsy mockups of my painting." Choose your painting in the panel that appears (or attach it), choose
whether to fill the frame or keep the whole painting, and press send. Claude places it in each frame, checks the edges,
and shows the finished mockups with download buttons. Connecting takes one click: no email or password.

Free plan: 3 finished mockups and a starter set of frames. Full access: $7.99 once, no subscription.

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
