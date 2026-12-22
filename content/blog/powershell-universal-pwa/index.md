---
title: Turning PowerShell Universal Apps Into a PWA
date: 2026-12-22
authors:
  - Stephen: author.jpeg
---

I've been using PowerShell Universal (PSU) off and on for a long time now, and I think it is no secret to anyone who knows me just
how much I love the platform. Being able to define web apps, automation, and REST API endpoints all in the PowerShell language
is an absolute game-changer.

Today I want to talk about a little-known and undocumented feature of PowerShell Universal:

The ability to turn an app hosted in the platform into a Progressive Web App you can install on your mobile device!

## What Makes an App a PWA?

It only takes a little bit of setup to get this working, requiring the following:

- A Published Folder (easy to configure in the platform)
- A `.webmanifest` file - this instructs your device how to install the PWA
- Icons ( 192x192 and 512x512 px versions), apple-touch-icon.png (for the iOS PWA app icon)
- A small register-pwa.js file that injects the appropriate `<head>` content on page load

Place the javascript, webmanifest, and icons in the published folder, we'll wire everything up in the app.

## Preparing the PowerShell Universal App

You can create Apps in the PSU web interface, via the Devolutions PowerShell Universal VSCode extension, or any plain text editor.

Create a folder on the PSU server for the PWA files. In this example, the published URL is `/pwa-assets` and the folder contains:

```text
PWAExample/
|-- manifest.webmanifest
|-- register-pwa.js
|-- icon-192.png
|-- icon-512.png
`-- apple-touch-icon.png
```

`New-PSUPublishedFolder` maps a local path on the PSU server to a URL path. Make sure the PSU service account can read the files. Register the folder in `.universal/publishedFolders.ps1`, or create the equivalent in the admin console:

```powershell
$PwaPath = 'C:\PSU\Published\PWAExample'
$PublishedFolder = @{
  Name = 'PWA Example Assets'
  RequestPath = '/pwa-assets'
  Path = $PwaPath
}

New-PSUPublishedFolder @PublishedFolder
```

## A Simple App

There are two configuration layers. `New-PSUApp` registers the app and sets its URL; `New-UDApp` defines the dashboard UI and loads `register-pwa.js`. Use `-BaseUrl` to set the url slug to access your app (i.e. `https://<psu_server/$BaseUrl`). This example uses `/pwa-example` for the app and `/pwa-assets` for its static files.

Add the definition to `.universal/dashboards.ps1`, or create the equivalent app settings in the admin console:

```powershell
$App = @{
  Name = 'PWA Example'
  BaseUrl = '/pwa-example'
  FavIcon = '/pwa-assets/icon-192.png'
  Authenticated = $true
  Content = {
    $Dashboard = @{
      Title = 'PWA Example'
      Scripts = @('/pwa-assets/register-pwa.js')
      Content = {
        New-UDTypography -Text 'My PowerShell Universal app is ready to install.'
      }
    }

    New-UDApp @Dashboard
  }
}

New-PSUApp @App
```

## Adding a Web App Manifest

Save this as `manifest.webmanifest` in the published folder. `id`, `start_url`, and `scope` should match the app's `BaseUrl`. Remember: if your
PSU instance requires a prefix to include it here.

```json
{
  "id": "/pwa-example",
  "name": "PWA Example",
  "short_name": "PWA Example",
  "start_url": "/pwa-example",
  "scope": "/pwa-example",
  "display": "standalone",
  "theme_color": "#1976d2",
  "background_color": "#ffffff",
  "icons": [
    {
      "src": "/pwa-assets/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/pwa-assets/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

If you make changes to the url of your app in the future, you'll need to also make those changes in your manifest here for `id`,`start_url`, and `scope`!

## Adding `register-pwa.js`

This script adds the manifest link and iOS home-screen icon to `<head>`. Save it alongside the manifest in the published folder.

```javascript
(() => {
  const manifest = document.querySelector('link[rel="manifest"]') || document.createElement('link');
  manifest.rel = 'manifest';
  manifest.href = '/pwa-assets/manifest.webmanifest';
  document.head.appendChild(manifest);

  const icon = document.querySelector('link[rel="apple-touch-icon"]') || document.createElement('link');
  icon.rel = 'apple-touch-icon';
  icon.href = '/pwa-assets/apple-touch-icon.png';
  document.head.appendChild(icon);
})();
```

## Testing Installation and Updates

Serve the PSU site over HTTPS (localhost is suitable for development). First verify that `/pwa-assets/manifest.webmanifest`, `/pwa-assets/register-pwa.js`, and both icon URLs load successfully. Then browse to `/pwa-example` in your favorite browser on your computer. The browser should offer an option to install the app. If it does not, check the url for typos, or use DevTools to inspect any failures. You can also check the Logging tab of the app in the PSU web console to see if any errors are preventing things from working.

Similarly, you can do the following on your iOS or Android device:

**iPhone or iPad**

1. Open your app in **Safari** and sign in.
2. Tap the **Share** button in Safari.
3. Tap **Add to Home Screen**, then **Add**. You may need to scroll down in the Share menu.
4. Open **Your App** from your home screen.

**Android**

1. Open your app in **Chrome** and sign in.
2. Tap Chrome's **three-dot menu**.
3. Tap **Install app** or **Add to Home screen**, then follow the prompts.

## Things to Consider

- Serve the app over HTTPS (or localhost during development). This is required for a PWA to work properly
- Confirm the manifest and icon URLs load from the published folder.

One important caveat: there is currently a limitation in PSU where there is no persistent login mechanism, so your PWA will need
to be re-authenticated on each use (which mirrors the regular browser-based experience). There is an open feature request to implement this
on the Devolutions forums (here)[https://forum.devolutions.net/topics/57780/persistent-login-for-psu--apps#249812]. Your input on that thread will help drive adoption!

## Wrap-Up

Developing Apps in PowerShell Universal allows you to deliver your PowerShell-based tools to anyone, including your non-technical staff, family, friends, or anyone! Providing a PWA for your app is just one more way to increase the user experience of the tools you creates.