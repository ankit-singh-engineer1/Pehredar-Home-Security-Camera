# Pehredar privacy policy

*Last updated 12 December 2026 · Applies to the Pehredar app for Android, version 1.1 and later*

> ## In short
>
> * Pehredar has no accounts, no ads, no analytics and no servers of mine. I never receive your pictures, sound, recordings or any other data.
> * Pictures, sound and recordings stay on the phones you set up. They travel only between your own devices.
> * The one thing that can leave your own devices is an optional movement alert. It is a short line of text, never a picture, and it goes through the free ntfy.sh service. It is switched off until you switch it on.

## Who I am

Pehredar is made by Ankit Singh, an individual developer in India (“I”, “me”). You can write to me at the address under Contact, below.

## How the app works

You use one phone as a camera. You watch it from a second phone running Pehredar, or from any web browser on the same network. The camera phone runs a small web page that only it serves, and your own devices connect straight to it. There is no Pehredar server in between.

## What stays on your phones, for how long, and how to delete it

* **Recordings and their preview pictures.** They are saved in the app’s own storage folder on the camera phone. The viewing phone keeps no recordings or photos, unless you tap Save or Share. A photo taken with the Photo button is sent to the viewing phone and is not kept on the camera phone.
* **Settings.** The camera’s name, its PIN, the list of devices that are signed in, and your choices (such as when to record). They are kept in the app’s private storage on the camera phone.
* **Saved cameras.** The viewing phone remembers the name and network address of the cameras you add, so you do not type them again.
* **Old recordings are deleted for you.** When the storage limit you set is reached (2 GB at first), the oldest clips are removed to make room. You can delete clips yourself at any time.
* **Uninstalling the app deletes all of the above from that phone.**
* **Alerts at ntfy.sh.** If you switch alerts on, that service keeps each alert for about 12 hours and then removes it (see its policy, linked below). Switching alerts off sends no new ones. Uninstalling does not remove an alert already sent, but it expires by itself.

## What leaves your phones

**1. Live view, sound and recordings, to your own devices.** When you watch a camera, the live picture, sound, photos and clips are sent from the camera phone to the device you are watching on, over your Wi-Fi or a private network such as Tailscale. They do not pass through me or any company. If you use “talk”, the viewing phone’s microphone is sent to the camera phone and played on its speaker. It is not recorded.

**2. Movement alerts (optional, off by default).** If you switch alerts on, the camera phone sends a short message to `ntfy.sh`, a free notification service run by a third party, so your other phone can show a notification. The message contains:

* the text “Movement at” followed by the camera’s name (so please do not put personal details in the camera name),
* a long random topic name, which works like a password for your alerts,
* a link that opens the camera’s page, which contains the camera phone’s private network address,
* and, as with any internet request, your internet address is visible to the service.

No picture or sound is ever sent. At most one alert is sent a minute. The ntfy.sh service describes what it keeps in its own [privacy policy](https://docs.ntfy.sh/privacy/); at the time of writing it says messages are kept for 12 hours and that its Android app can deliver through Google’s Firebase Cloud Messaging. You can switch alerts off in the camera’s settings.

**3. When you share.** If you tap Save or Share on a clip or photo, a temporary copy is handed to the app you choose, such as Gallery, WhatsApp or Drive. That app’s own policy then applies. Pehredar clears its temporary copy within a day.

Apart from these, Pehredar does not contact any server. It has no advertising, analytics or crash-reporting code, and it does not use your location, contacts or accounts.

## Permissions, and why the app asks for them

| Permission | What it is used for |
| :--- | :--- |
| Camera | Takes the picture for live view, photos and recordings, on the phone you set up as a camera. |
| Microphone | Adds sound to the live view and recordings on the camera phone. On the viewing phone it is used only while you hold “talk”. |
| Notifications | Shows the notification that says the camera is watching, and tells you if it stops. |
| Foreground service (camera, microphone) | Lets the camera keep working with the screen off. Android requires a visible notification while it does. |
| Internet, network and Wi-Fi state, multicast | Lets your devices reach the camera over your network, lets the viewer find cameras on the same Wi-Fi, and sends the optional alert. |
| Keep awake | Stops the camera phone sleeping while it is watching. |
| Change audio settings | Raises the volume for the siren and for voice from the viewer, then puts it back. |

The camera is never turned on in secret. While it is on, the phone shows a permanent notification that says “Pehredar is watching”.

## How your pictures are protected

* The camera asks for a PIN before it shows anything. You can change the PIN in the app.
* The camera refuses connections from public internet addresses. It accepts only devices on your home network or on a private network such as Tailscale.
* The connection inside your network is plain HTTP, not encrypted. Anyone who is on the same Wi-Fi and can watch its traffic could see it. Use a Wi-Fi network you trust, or a private network such as Tailscale, which encrypts the traffic between your devices.

## Who I share data with

I do not receive your data, so I have nothing to sell, share or hand over. The only outside service the app can talk to is ntfy.sh, and only if you switch alerts on, as described above.

## Children

Pehredar is a tool for adults to look after their own home. It is not made for children and does not knowingly collect anything from them.

## Recording people: your responsibility

Use Pehredar only where you are allowed to. Point it at your own property, tell people who live in or visit the place that a camera is there, and follow the laws on filming and on recording sound where you live. Do not use it to watch people who have not agreed to it.

## Changes to this policy

If the app changes in a way that affects this policy, I will update this page and its date before the new version is released.

## Contact

Questions or requests: **PUT-YOUR-EMAIL-HERE**

## हिंदी में सार

Pehredar में कोई खाता, विज्ञापन या एनालिटिक्स नहीं है, और मेरा कोई सर्वर नहीं है। तस्वीरें, आवाज़ और रिकॉर्डिंग सिर्फ़ आपके अपने फ़ोनों में रहती हैं और सीधे आपके अपने उपकरणों के बीच जाती हैं। अगर आप “हलचल की सूचना” चालू करते हैं, तो ntfy.sh सेवा के ज़रिए एक छोटा टेक्स्ट संदेश भेजा जाता है, जिसमें कभी तस्वीर नहीं होती। ऐप हटाने पर इसमें सेव सब कुछ मिट जाता है।