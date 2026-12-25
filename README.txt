MY LIFE'S AGENDA - app source

FILES
index.html            the whole app (design, layout and code)
manifest.webmanifest  app name and icons for "Add to Home Screen"
sw.js                 offline support
icon-*.png            placeholder icons; replace with your own

OPTION 1: WEB APP (simplest)
1. Upload all these files together to a web host that gives an https address.
2. Open the address. iPhone: Safari > Share > Add to Home Screen. Android: Chrome > menu > Add to Home screen.

OPTION 2: APP STORES
Wrap these files with a tool such as Capacitor. For iPhone you need a Mac with Xcode
and a paid Apple Developer account. Google Play needs a developer account.
Apple can reject apps that are only a wrapped website, so expect to add native features such as notifications.

BEFORE SHARING WITH OTHERS
- Entries are stored only on each person's device. No sync, and no backup yet: clearing data loses them.
- The passcode locks the screen. It does not encrypt entries.
- Fonts load from Google, which receives the visitor's IP address. Host the fonts yourself or say so in a privacy notice.
- Holidays cover the UK only.
- Not yet tested on a real phone.
