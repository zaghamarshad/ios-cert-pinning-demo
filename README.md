# iOS Certificate Pinning Demo

A small Swift package showing TLS public-key pinning on iOS: the pinned version that rejects man-in-the-middle proxies, and the default version that does not.

## What certificate pinning is

Normally your app trusts any certificate the OS trusts. If someone installs their own CA on the device (or on a network the device uses), they can present a valid-looking certificate for your API and read or modify the traffic. This is exactly what security testers do with Burp Suite, and what attackers do with rogue Wi-Fi.

Certificate pinning fixes this by hard-coding which server keys your app accepts. Even with a trusted rogue CA on the device, the connection fails because the key does not match your pins.

## How the demo works

- `PinnedSessionDelegate` is a `URLSessionDelegate` that intercepts the server-trust challenge. It validates the certificate chain, then compares the SHA-256 hash of each public key in the chain against your pinned hashes. Match: the request proceeds. No match, or no pins for the host: the connection is cancelled. Unknown hosts fail closed on purpose.
- `PinningConfig` holds your pins: host names mapped to base64-encoded SHA-256 hashes of DER-encoded public keys. Pin at least two keys per host (current + backup kept offline).
- `VulnerableSession` builds a plain `URLSession` with default trust evaluation, for contrast.
- `Demo.swift` shows both in use with async/await.

The whole chain is checked, not just the leaf certificate, so you can pin an intermediate or root CA as your backup pin.

## How to run it

1. Open the package in Xcode 15+ (File > Open, select the folder).
2. Get your server's public-key pin:
   ```
   openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null \
     | openssl x509 -pubkey -noout \
     | openssl pkey -pubin -outform DER \
     | openssl dgst -sha256 -binary | base64
   ```
3. Put the host and hash into `Demo.fetchSecurely()` and call it from your app or a test target.

### Getting a backup pin from the intermediate CA

The leaf key changes on every certificate renewal, so a leaf-only pin means shipping an app update at each renewal. Pin the intermediate CA's public key as the backup: it survives renewals issued by the same CA.

1. Save the server's certificate chain:
   ```
   openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null 2>/dev/null > chain.pem
   ```
2. Open `chain.pem` and copy the SECOND `-----BEGIN CERTIFICATE-----` block into a new file called `intermediate.pem`.
3. Hash its public key with the same pipeline:
   ```
   openssl x509 -in intermediate.pem -pubkey -noout \
     | openssl pkey -pubin -outform DER \
     | openssl dgst -sha256 -binary | base64
   ```
4. Add that hash to `PinningConfig` next to the leaf pin, so every host has at least two pins.

## Try it yourself

1. Install Burp Suite's CA certificate on a test iPhone.
2. Point the phone's Wi-Fi proxy at Burp.
3. Call `Demo.fetchWithoutPinning()`: the request succeeds and you see the traffic in Burp.
4. Call `Demo.fetchSecurely()` with correct pins: the request fails with a cancelled authentication challenge, and Burp sees nothing usable. That is pinning doing its job.

## Tradeoffs to know

- **Pin rotation.** If you pin one key and it gets replaced (key compromise, CA change), every installed app breaks until users update. Always ship a backup pin.
- **Pinning is defense in depth.** It does not replace proper TLS validation; this delegate still evaluates the chain first. It also does not stop an attacker who controls the device itself (jailbreak + SSL kill switch tools bypass pinning at runtime).
- **Where to pin.** Pin your sensitive endpoints (auth, payments, PII). Pinning every third-party SDK domain creates maintenance work for little gain.
- **Leaf vs CA pinning.** Pinning the leaf key is strictest but breaks on every cert renewal. Pinning the public key (which survives renewals from the same CA) or an intermediate CA is the usual balance. This demo pins public keys for that reason.
- **Fail closed, and log the failure.** This demo cancels the connection on a mismatch. In a real app, log the host and the hash that was presented, with no user data attached, so a bad pin rotation shows up in your reports instead of arriving as silent support tickets.
- **Test pins before release.** Check a new pin set against a staging host first, and confirm both the current pin and the backup pin are in the build before shipping. A pin set tested only in production can lock every user out at once.
- **One pin set per host.** Keep pins scoped to the host they were taken from. Copying another host's pin set into a new host entry will make valid connections fail, and it hides which host is missing a backup pin.
- **Plan the next rotation early.** When a pin set is added, note the certificate expiry date next to it in your release notes. Start the pin update and staging test well before that date, so rotation is a planned release instead of an emergency fix after users start failing to connect.
- **Do not ship debug trust settings.** A test build that accepts any certificate must never reach release. Check that the release build uses the pinning delegate with no trust-all path left in, because a leftover debug setting removes the protection pinning was added for.
- **Replace a backup pin after it saves you.** If the backup pin is the one matching in production, the primary pin has already failed. Treat that as a warning: ship a new backup pin promptly, so the app is not running on a single working pin until the next rotation.
- **Verify pins from a second network.** After a pin change passes on the office or home network, run the same check from a different network, such as a phone hotspot with no proxy set. A local proxy or cached chain can hide a wrong pin set, and the second network shows the connection the way a user will see it.
- **Keep a pin failure path in the app.** When pinning fails, show a clear network error instead of a blank screen, and keep the logged host and hash easy to find. That way a user report and a support reply point at the same failure, and a rotation problem is not mistaken for an outage.
- **Write down why a host is left unpinned.** Some hosts, such as a public status page, may be left unpinned by choice. Note that choice and the reason next to the pin set, so a later review does not treat the gap as a mistake or pin it without checking first.
- **Do not copy the demo pins into a real app.** The hashes in this demo are examples for the sample hosts. Take fresh pins from your own server chain with the steps above, or every real connection will fail against a pin that was never yours.
- **Check pins again after a server move.** Moving a host to a new provider or load balancer can change the chain it presents, even when the domain name stays the same. Take a fresh pin set from the new chain, test it on staging, and ship it before the old host is switched off.
- **Break a pin on purpose in testing.** In a test build only, change one character of a pin and confirm the connection fails and the error message shows. If a wrong pin still connects, the pinning delegate is not in use or a fallback path is accepting the connection, and that needs fixing before release.
- **Keep staging and production pins separate.** A staging pin set left in a release build will fail against the production chain, and a production pin set used in staging can hide test failures. Store each set under its own host entry and check the release configuration before shipping, so the build carries only the pins for the hosts it will actually call.
- **Record which pin matched.** When a connection succeeds after a rotation, note whether the primary or backup pin matched in your release log. A steady run on the backup pin means the primary set is wrong for the current chain, and that should be fixed before the backup changes as well.
- **Check the pin set when a new subdomain appears.** A new API subdomain presents its own certificate chain, which may differ from the main host. Take its pin set from that chain and test it before the feature that calls it ships, instead of assuming the main host pins will cover it.
- **Keep the pin set in one place.** Pins spread across delegates, build targets, or test files are easy to miss at rotation time, and a stale pin left in one place can break connections after the rest of the set has moved on. Keep every host's pins in the one config file and review that single file at each release, so a rotation touches one place and nothing is left behind.
- **Pinning covers only your own session.** The delegate protects requests made through that one `URLSession`. A `WKWebView`, a third-party SDK, or another session in the same app does not use it, so check each network path in the app and pin the ones that carry sensitive traffic, or accept the gap on purpose and note it.
- **Do not pin hosts you do not control.** A pin only stays right while the host chain stays the same, and a host you do not run can rotate its certificate without telling you. Pin the hosts whose chain you control or can watch, and leave third party hosts to standard TLS validation, or a quiet rotation on their side breaks your app with no change on yours.

- **Test pins on a real device.** The simulator shares the Mac network path, so a proxy or custom CA on the Mac can change what the simulator sees. Run the pin check on hardware with the phone on its own network before release, so the result matches what a user will get.
- **Do not share one pin set across apps.** A pin set taken for one app's hosts belongs to that app. Copying it into another app ties the two together, so a rotation in one breaks the other, and a host added for one app silently widens what the other app trusts. Take a fresh set for each app from its own hosts.
- **Watch certificate transparency logs for pinned hosts.** A new certificate for a host you pin can appear without any change on your side, through a reissue or a mis-issued certificate. Check the public transparency logs for your pinned hosts on a regular schedule, so a new chain is noticed and the pin set checked before users start connecting against it.

- **Re-run the pin check after a network change.** Adding a new network library, changing App Transport Security settings, or moving a call to a background session can route traffic past the pinning delegate. Run the pin check again after any network change and confirm the delegate still sees the traffic, or a connection can silently lose its pinning while the app looks unchanged.
- **Check pins after a redirect to another host.** A request to a pinned host can redirect to a different host, such as a download or login host, and that second host presents its own chain. Test the full redirect path, and either pin the host it lands on or stop the redirect, so sensitive traffic does not end up on a host the pin set never covered.
- **Check WebSocket and other long-lived connections too.** A WebSocket or streaming connection may not go through the same session delegate as regular requests, depending on the library in use. Test those connections against a wrong pin as well, and confirm they fail the same way an HTTPS request does, so a live channel does not stay unpinned while the rest of the app is covered.
- **Do not fetch pins from the server at runtime.** A pin set downloaded over the same connection it is meant to protect proves nothing, because a man in the middle who can present a false chain can also serve a false pin set to match it. Ship pins with the app, and change them through an app update, so the trust decision is made before the first connection is opened.
- **Check the oldest supported app version before a server chain switch.** A new chain only works for installed apps whose pin set already carries a pin for it, usually the backup pin shipped ahead of the switch. Before changing the server chain, confirm the oldest version you still support carries that backup pin, or those users are locked out until they update, with no fix you can ship to the copy already on their phone.
- **A wrong device clock can look like a pin failure.** If the device date and time are far off, the certificate can fail its validity check even when the pin matches, and the connection is refused the same way. When a pin failure is reported, check the device clock before changing the pin set, and make the error message in the app mention checking the date and time settings.
- **Do not add a remote switch to turn pinning off.** A support workaround that lets the server, a config file, or a hidden setting disable pinning gives an attacker the same switch. If a pin set goes wrong, fix it with a corrected app update and a clear error message, not with a path that accepts any chain.
- **Remove pins for retired hosts.** When a host is retired, remove its pin set in the same release that stops calling it. Stale pins left in the config invite a later copy paste onto a new host, where they fail against a chain they were never taken from, and they make reviews harder because nobody can tell which pins are still live.
- **Copy pin hashes exactly as generated.** A pin is a base64 hash, so a trimmed character, a swapped line break, or a hash taken from the wrong certificate in the chain will never match. Paste the full value from the command output, then run the pin check against the live host before release, so a copying mistake is caught in testing and not by users.
