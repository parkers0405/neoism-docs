# Connect Another Device

Neoism can connect a desktop, browser, phone, or another laptop to a workspace host. The host runs `neoism-workspace-daemon`, which owns the workspace's PTYs, layout state, pairing credentials, and remote sessions. A prebuilt Neoism installation manages its local daemon for you.

## Decide which machine hosts the workspace

The host is the machine that has the project directory and runs its terminals. A connected device is a client: it displays and controls the host's workspace rather than copying the project into a second unrelated workspace.

For access between your own machines, put them on the same private network or tailnet. Tailscale is the documented route for reaching a host without exposing its workspace service to the public internet.

## Connect the Neoism phone app

Connect your computer and iPhone to the same Tailscale network, and keep Neoism running on the computer. Then pair from inside the Neoism phone app:

1. On your computer, open a local project in Neoism.
2. Click the **QR-code icon in the top-right corner** of the Neoism window. Its tooltip is **Pair a phone**. Neoism displays a pairing QR code.
3. Open **Neoism** on your iPhone and tap **Scan QR Code**. Allow camera access if asked.
4. Point the phone's camera at the QR code on your computer and wait for the connection to complete.

Scan with Neoism's built-in scanner, not the iPhone Camera app. The QR code supplies the connection details, so you do not need to type a server address or a separate password. It is single-use and expires after 60 seconds; if it expires, click the desktop icon again for a fresh code. Do not share a screenshot of an unused code: anyone with it can pair while it is valid.

If the phone is already paired, open **Settings** in the phone app and choose **Pair another device** to scan a new QR code. You do not need to forget the existing pairing first.

The phone app is a chat client: you can continue agent conversations while the project and agent work stay on the computer. It does not provide the desktop terminal, editor, or general file browser. Keep the computer awake and reachable over Tailscale while using the phone.

If the desktop says the workspace is on another server, open a local project on the computer you want to pair with, or ask the remote host for its invite. See [[Neoism Daemon/Remote Devices and Pairing|Remote Devices and Pairing]] for pairing and access details.

## Add an existing host from another desktop

On the device that will connect:

1. Open the command palette.
2. Choose **Servers** and then **Add server**.
3. Stay on the **Join server** tab.
4. Enter the server address supplied by the host, optionally give it a recognizable name, and enter its password if one is required.
5. Choose **Join server**.

The address field accepts the workspace session endpoint; the UI's example is `ws://192.168.1.20:7981/session`. Use the actual address and port shown or configured on your host rather than assuming the example values.

Saved servers appear in the server list. The list also supports editing or forgetting a saved server. Forgetting removes the saved address and local credential; it does not change or stop the remote host.

## Host a project from Neoism

The **Add server** form also has a **Create server** tab. Choose a **Project folder**, optionally set a server name and password, then select **Create & join**. This creates a hosted workspace for that folder on the current machine and joins it.

When authentication is enabled on a daemon, clients must provide the matching credential. Neoism stores saved credentials with the server entry. Do not publish an unauthenticated workspace endpoint on the open internet.

## What follows you

Remote clients connect to daemon-owned workspace state, including terminal sessions and layout. Presence identifies participants using `presence.display-name`; cursor styling can also be shared. Tabs remain per-user, while collaborative document state is synchronized through Neoism's workspace protocols.

Set a recognizable presence name in `config.json`:

```jsonc
{
  "presence": {
    "display-name": "Parker",
    "cursor-style": "rainbow",
  },
}
```

If a connection fails, first verify that the host is running, the address includes the correct scheme, port, and `/session` path, both devices can reach each other, and the password matches the host configuration.

Next: [[06 Configure Neoism|Configure Neoism]].