**In main.dev.js**

```js
import AppUpdater from "./AppUpdater";
// Put the next line within the window creation function
new AppUpdater();
```

**In a new file named `AppUpdater`**

```js

import { autoUpdater } from "electron-updater"

export default class AppUpdater {
  constructor() {
    const log = require("electron-log")
    log.transports.file.level = "info"
    autoUpdater.logger = log
    autoUpdater.checkForUpdatesAndNotify()
  }
}
```