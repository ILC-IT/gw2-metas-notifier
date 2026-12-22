[English](README.md) | [Español](README.es.md)

# GW2 Metas Notifier
- Select one or more meta timers for which you want to receive notifications.
- Notifications are sent via [ntfy.sh](https://ntfy.sh/). They can be viewed in the browser at [ntfy.sh/app](https://ntfy.sh/app). (Notifications are also received by the operating system if enabled, and on mobile devices if the app is installed.)
- The `config.js` file contains customizable variables. Times are automatically updated according to the server's time zone.
- Settings are saved in seleccion.json and in local storage. If selections are modified from multiple browsers, the page must be refreshed to see the changes.

# Installation and Usage
```bash
npm install
```

```bash
node server.js
```

> [!NOTE] 
> This project is configured and tested to work with Node.js `v16.20.1` and npm `8.19.4`.
> If you're using a newer version of Node.js (v18 or higher) and want to update the dependencies to the latest versions compatible with your environment, run:
> ```bash
> npm update
> ```

- Added `ecosystem.config.js` for PM2 configuration:  
  ```
  pm2 start ecosystem.config.js
  ```

Go to **localhost:port** and select the metas and timers.

# ntfy Authentication Configuration

The project supports sending notifications through two ntfy servers:

    Public: https://ntfy.sh (no authentication required).
    Private: Your own ntfy server (requires Bearer Token authentication).

**Private server only**:
- Create a config.env file in the project root directory with the following content:
  ```
  NTFY_TOKEN_PRIVATE=your_bearer_token
  ```
- How to obtain a Bearer Token:
  - Use the ntfy token command via the CLI, or log in to the web interface and navigate to the Account section.
  - Generate an access token and add it to the config.env file.
- To send a notification using the private server, use: enviarNotificacion('Test notification', 'private');

# Images
UI:

![Notifier_UI](./assets/images/notifier.png "UI")

Notification example:

![Notification](./assets/images/notification.png "Notification")