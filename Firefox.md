# about:config

* `browser.autofocus` to **false**
* `browser.ctrlTab.recentlyUsedOrder` to **false**
* `browser.tabs.insertRelatedAfterCurrent` to **true**
* `accessibility.typeaheadfind.enablesound` to **false**
* `toolkit.legacyUserProfileCustomizations.stylesheets` to **true**
    * from [treetabstyle wiki](https://github.com/piroor/treestyletab/wiki/Code-snippets-for-custom-style-rules#on-firefox-69-and-later)
* `svg.context-properties.content.enabled` to **true**
    * from [Simple Tab Groups](https://addons.mozilla.org/ja/firefox/addon/simple-tab-groups/)
* `privacy.resistFingerprinting.block_mozAddonManager` to **true**
    * from trydactyl work on addons.mozilla.org
* `privacy.userContext.enabled` to **true**
    * from trydactyl work on container tabs

# Hide Top tab-bar(s)

Reference of searching my-profile: https://support.mozilla.org/ja/kb/profiles-where-firefox-stores-user-data

```sh
# Example on Mac
$ cd ~/Library/Application\ Support/Firefox/Profiles/${YOUR_PROFILE}
$ mkdir -p chrome
$ cat <<EOT >> chrome/userChrome.css
/* https://github.com/doublejim/tree-style-tab-compact-dark-style */
@namespace url("http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul");

#TabsToolbar {
  visibility: collapse;
}

#sidebar-box[sidebarcommand="treestyletab_piro_sakura_ne_jp-sidebar-action"] #sidebar-header {
  visibility: collapse;
}
EOT
```

# about:addons

## Most Recent Tab

At Preferences, ﻿Keyboard shortcut: `MacCtrl+9` (<C-,>) as switch back to recently selected tab.

## Tree Style Tab

`Unlock Expert Options` to `check-on`

### Appearance:
* `Enable animation effects` to `check-off`
* `Too long label of tabs:` to select `Crop with "..." (Better Performance)`

### Tree Behavior:

* *all auto collapse options* to `check-off`
* `When a new tree appears, collapse others automatically` to `check-off`
* `When tab gets focus, expand its tree '` to ``

### Advanced:

custom-style-rules (https://github.com/piroor/treestyletab/wiki/Code-snippets-for-custom-style-rules#for-version-2x)

raw code at [.config/firefox/addons/treestyletab.css](https://github.com/nishigori/dotfiles/blob/main/.config/firefox/addons/treestyletab.css)