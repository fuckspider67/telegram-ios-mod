Patches (`*.patch`) applied to the upstream source in file name order.

- `0001-build-with-ios26-sdk.patch`: builds with the iOS 26.5 SDK.
- `0002-local-balance.patch`: a Stars and Gram balance that is changed on this device only.
- `0003-local-gifts.patch`: catalogue and collectible gifts that are "sent" on this device only, shown and pinned in profiles.
- `0004-local-buy-without-top-up.patch`: buying a collectible never opens a real Stars or Gram top-up, whatever the balance.
- `0005-local-buy-without-payment-form.patch`: buying a collectible needs no payment form from the server, which fixes Gram listings ending in an error.
- `0006-settings-menu.patch`: removes "Notifications and Sounds" from settings and moves the local balance into "Privacy and Security".
- `0007-access-key.patch`: the app asks for an access key before it can be used; only the key's SHA-256 is in the source.
- `0008-signed-keys-hide-phone.patch`: replaces the fixed key with signed keys that can expire, be tied to a device and be revoked; adds "Hide phone number" to "Privacy and Security".
- `0009-share-local-gifts.patch`: users of the mod see each other's local gifts, passed through the owner's own server; the server's address is read from `keys/server.txt`.
- `0010-faster-gift-sync.patch`: the app asks the gift server every three seconds instead of every thirty.
- `0011-custom-phone-number.patch`: "Свой номер" in "Privacy and Security" shows a chosen number, +888 included, in the account's own profile on this device.
- `0012-share-custom-phone-number.patch`: the chosen number also shows in that profile for other users of the mod, passed through the owner's server.
- `0013-upgrade-craft-transfer-premium.patch`: local gifts can be upgraded and local collectibles crafted, passing one on takes 25 local Stars, and "Локальный Premium" in "Privacy and Security" makes this device treat the account as Premium.
- `0014-ghost-mode.patch`: "Режим призрака" in "Privacy and Security" stops the app reporting read messages, played voice messages, online status, typing and viewed stories, each with its own switch.
- `0015-save-messages-full-offline.patch`: the same screen can keep messages the other side deleted, the earlier texts of edited ones and a gallery copy of one-time media that was opened; "Полный офлайн" sends messages through the server's schedule.
- `0016-profile-look-id-time-backup.patch`: without Premium a collectible can be worn and the profile colors chosen, on this device only; "Функции мода" shows user ids and message times with seconds, and saves or restores a backup of the mod's settings and local gifts.
- `0017-shared-premium-craft-catalog.patch`: other users of the mod see the local Premium, worn collectible and profile colors through the gift server; collectibles used up by a craft also lose their chat messages and worn status; "Каталог подарков" in "Privacy and Security" sells upgradable gifts for the local balance, and upgrading one needs enough of it.
- `0018-craft-and-worn-fixes.patch`: a local craft with a total chance of 90% or more cannot fail; used up collectibles leave only the profile, their chat messages and a worn status stay (this replaces that part of 0017); the chosen status is put back should the stored user lose it.
