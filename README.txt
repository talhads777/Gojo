Gojo web app v1 - host these files on free HTTPS hosting (GitHub Pages works).

1. Create a GitHub repository, upload every file in this folder, then enable Pages (Settings > Pages > Deploy from branch > main / root).
2. Your app is at https://YOURNAME.github.io/REPO/ . Open it on the iPhone in Safari, then Share > Add to Home Screen.
3. On the Tecno (Termux): python3 ~/.gojo/core/gojo.py origin add https://YOURNAME.github.io
   (the origin is the part before /REPO/)
4. In the app: Settings > Connect Gojo Core > Paste (after running "gojo.py connect --copy" in Termux), then Test & save.
Tabs: Chat, Library (saved chats on this device), Agents, Network (live status from the Tecno), Settings.
Swipe left or right, or tap a tab, to move between views.
