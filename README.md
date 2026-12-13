# impro-plugin-mute-in-feeds

Adds a "Mute in feeds" button to posts and profiles. Clicking this button will hide the user's posts from all feeds, while still showing replies and notifications as normal.

You can visit the plugin settings page to see a list of profiles you've muted.

## Plugin service

On Impro hosts with plugin services, request `mute-in-feeds/mute.v1@kindgracekind/impro-plugin-mute-in-feeds` in `permissions.services`. Set `key` to `"mute-in-feeds/mute.v1"`. Check availability with `await this.hasService(key)`, then call `await this.callService(key, { did, handle })`. Supply another account's PLC or web DID and an optional handle.

The call resolves without a value after saving the feed mute or if already muted. It rejects invalid accounts, self-mutes and failed saves. Repeated calls preserve the original mute date. The service never unmutes or changes the global account mute.
