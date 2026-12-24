# VirtualCraft image list

[`images.toml`](images.toml) says which operating systems
[VirtualCraft](https://github.com/yJulian/VirtualCraft) offers for download. VirtualCraft looks at it once a day
when you create a VM, so a change here reaches everyone without a new version of the program.

The images themselves are not here: every entry points at the distribution's own server and at the checksums
published there. VirtualCraft verifies each download against them.

## Change an entry

1. Edit `images.toml`. The format is described in
   [VirtualCraft's documentation](https://github.com/yJulian/VirtualCraft/blob/main/docs/technical.md) ("Image lists").
2. Set `updated` to today's date. VirtualCraft ignores a list that is older than the copy built into the program.
3. Check it, if you have VirtualCraft:

   ```sh
   virtualcraft-cli images check /full/path/to/images.toml --online
   ```

4. Open a pull request. The same check runs there, and once a week for the published list.

Only images from the distribution's official servers, with a published checksum, are accepted.

## Your own list

Copy the file, change it and put it on any HTTPS server or on your disk. Add it in VirtualCraft with
*File → Image lists …* or `virtualcraft-cli images add <address>`.
