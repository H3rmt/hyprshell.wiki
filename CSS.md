### Test CSS

Use this css in a file with the --custom-css flag to see the different css classes

```css
* {
    color: black;
}

.monitor {
    background: darkseagreen;
}

.monitor_active {
    border: var(--border-size) solid darkslategray;
}

.index {
    background: orange;
}

.workspace {
    background: aqua;
}

.workspace_special {
    border: var(--border-size) solid yellow;
}

.workspace_active {
    border: var(--border-size) solid purple;
}

.client-image {
    background: springgreen;
}

.client {
    background: green;
}

.client_active {
    border: var(--border-size) solid blue;
}


.launcher {
    background: pink;
}

.launcher-entry {
    background: greenyellow;
}

.launcher-list {
    background: blue;
}

.launcher-item {
    background: red;
}

.launcher-item-selected {
    background-color: aqua;
}
```

### Class used in GUI

- **client-image**
  <table><tr><td>

  ```css
  .client-image {
    margin: 10px;
  }
  ```
  </td><td><img src="https://github.com/user-attachments/assets/a8446505-5002-4df0-9fc3-db9572a65643"/> </td></tr></table>

- **client** + **client_active**

  client_active is the client that is currently focused / will be focused when exiting hyprswitch
  <table><tr><td>

  ```css
  .client {
    font-size: 16px;
    font-weight: normal;

    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 3px solid var(--border-color);
  }
  
  .client:hover {
    background-color: var(--bg-color-hover);
  }
  
  .client_active {
    border: 3px solid var(--border-color-active);
  }
  ```
  </td><td><img src="https://github.com/user-attachments/assets/dbe2e367-4cbe-477e-a22c-a2b82f0213da"/> </td></tr></table>

- **workspace_frame** + **workspace_frame_special** + **workspace_active**

  workspace_frame_special is added when workspaceId is < 0 (e.g., scratchpad)
  <table><tr><td>

  ```css
  .workspace {
    font-size: 24px;
    font-weight: bold;

    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 3px solid var(--border-color);
  }
  
  .workspace:hover {
    background-color: var(--bg-color-hover);
  }
  
  .workspace_special {
    border: 3px solid rgba(0, 255, 0, 0.4);
  }
  
  .workspace_active {
    border: 3px solid var(--border-color-active);
  }
  ```
  </td><td><img src="https://github.com/user-attachments/assets/f2b38633-e305-4d1e-8201-dea0dcdc37da"/> </td></tr></table>

- **monitor** + **monitor_active**
  <table><tr><td>

  ```css
  .monitor {
    opacity: 0.75;
    padding: 2px;

    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 4px solid var(--border-color);
  }
  
  .monitor:hover {
    background-color: var(--bg-color-hover);
  }
  
  .monitor_active {
    border: 3px solid var(--border-color-active);
  }
  ```
  </td><td><img src="https://github.com/user-attachments/assets/6ad16225-6f3c-4936-8bd5-4c52187b6426"/> </td></tr></table>

- **index**
  <table><tr><td>

  ```css
  .index {
    margin: 3px;
    padding: 2px 4px;
    font-size: 18px;
    font-weight: bold;
    font-family: monospace;
    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 3px solid var(--index-border-color);
  }
  ```
  </td><td><img src="https://github.com/user-attachments/assets/361755e5-0e8d-4a05-9f21-7545fe5809d3"/> </td></tr></table>

### Default CSS

```css
* {
    border: unset;
}

:root {
    --border-color:        rgba(90, 90,110, 0.4);
    --border-color-active: rgba(239, 9,  9, 0.9);
    --bg-color:            rgba(20, 20, 20, 1);
    --bg-color-hover:      rgba(40, 40, 50, 1);
    --index-border-color:  rgba(20,170,170,0.7);
    --border-radius:       12px;
}

.client-image {
    margin: 10px;
}

.client {
    font-size: 16px;
    font-weight: normal;

    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 3px solid var(--border-color);
}

.client:hover {
    background-color: var(--bg-color-hover);
}

.client_active {
    border: 3px solid var(--border-color-active);
}


.workspace {
    font-size: 24px;
    font-weight: bold;

    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 3px solid var(--border-color);
}

.workspace:hover {
    background-color: var(--bg-color-hover);
}

.workspace_special {
    border: 3px solid rgba(0, 255, 0, 0.4);
}

.workspace_active {
    border: 3px solid var(--border-color-active);
}


.monitor {
    padding: 2px;

    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 4px solid var(--border-color);
}

.monitor:hover {
    background-color: var(--bg-color-hover);
}

.window_active {
    border: 3px solid var(--border-color-active);
}


.index {
    margin: 3px;
    padding: 2px 4px;
    font-size: 18px;
    font-weight: bold;
    font-family: monospace;
    border-radius: var(--border-radius);
    background-color: var(--bg-color);
    border: 3px solid var(--index-border-color);
}
```

### Examples

**High Res**: Use for high resolution monitors (increase font size, margins, etc.)

```css
:root {
    --border-radius: 15px;
}

.client-image {
    margin: 15px;
}

.index {
    margin: 10px;
    font-size: 25px;
}

.workspace {
    font-size: 35px;
}

.client {
    font-size: 25px;
}
```

**Only clients**: Don't show the workspace and monitor frames (use with `--max-switch-offset=0`)

```css
.workspace {
    /* remove workspace name */
    font-size: 0;
    font-weight: lighter;

    background-color: transparent;
    border: unset;
}

.monitor {
    background-color: transparent;
    border: unset;
}
```

**Blue**: Use blue as the border and active border color

```css
:root {
    --border-color-active: rgba(17, 170, 217, 0.9);
    --index-border-color:  rgba(17, 170, 217, 0.7);
}
```