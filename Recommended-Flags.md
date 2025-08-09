I always use `-uws` on every IPA; depending on your needs, you should likely use most of these flags too. Here's a rundown:

**`-u`** removes UISupportedDevices inside an IPA. This is mainly important for people who use AltStore/SideStore and Sideloadly, etc, since installing can fail on specific devices if not removed.

**`-w`** removes watch apps. Unless you have your own dev account, you (most likely) won't even be able to use these anyway! You might not even have an Apple Watch! These can be really big in size sometimes, I've even seen a few around 20MB.

**`-s`** fakesigns the app. This is really just for AppSync (and maybe TrollStore?) users, so the apps don't crash on launch. If you're signing with your own developer account or a signing certificate, then you really don't need it.

**`-g`** removes all encrypted app extensions. If you're going to publicly distribute an IPA, you likely want this one. It's a waste of space, since nobody would be able to use the extension in the first place. For free developer account users, it wastes an app ID, which they barely even have.

**`-p`** injects `dylibs` and `.framework` into IPAs to @executable_path.

**`-q`** thins all binaries to the arm64 slice only. This doesn't make the app lose any functionality (as far as I know), but it has the potential to reduce the app size by 2x!

Of course, cyan doesn't do anything to your input unless explicitly specified. However, these features are quite nice and I recommend you use them :)