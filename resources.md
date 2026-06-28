# Official Chrome documentation
[Documentation link](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world)
# Jimmy Lan's Chrome extension for beginners

```json
{
 “name”: “Extension Name”,
 “description”: “Extension description”,
 “version”: “1.0”,
 “manifest_version”: 3,
 “background”: {
     “service_worker”: “background.js”
 },
 “permissions”: [“storage”, “activeTab”, “scripting”],
 “action”: {
 “default_popup”: “popup.html”
 },
 “content_scripts”: [
     {
       “matches”: [“http:/localhost:3000/”],
       “js”: [“contentScript.js”]
     }
 ],
 “icons”: {
     “16”: “/images/get_started16.png”,
     “32”: “/images/get_started32.png”,
     “48”: “/images/get_started48.png”,
     “128”: “/images/get_started128.png”
 },
 “options_page”: “options.html”
}
```
---
## Service workers

```json
“background”: {
   “service_worker”: “background.js”
}
```

A service worker is simply a javascript file that is listening to events in the background.
> The catch with service workers is that they are only running when they are called upon and go offline as soon as there is no work left to do. This means that you cannot expect to store a global variable in a service worker and call on it later on. This encourages developers to create event-based extensions and is probably Google’s effort to keep the RAM-hungry Chrome at bay.
## Content scripts
```json
“content_scripts”: [
  {
    “matches”: [“http://localhost:3000/"],
    “js”: [“contentScript.js”]
  }
]
```

You can also create scripts that get run on specific pages. From this code snippet, the script contentScript will only run if the user navigates to localhost:3000. The official doc outline extensively the different site match patterns
# schema to follow
![alt text](image.png)
# Safe rules
Safe rules are defined as rules with an action of block, allow, allowAllRequests or upgradeScheme. These rules are subject to an increased dynamic rules quota.

Static rules
Static rules are those specified in rule files declared in the manifest file. An extension can specify up to 100 static rulesets as part of the "rule_resources" manifest key, but only 50 of these rulesets can be enabled at a time. The latter is called the MAX_NUMBER_OF_ENABLED_STATIC_RULESETS. Collectively, those rulesets are guaranteed at least 30,000 rules. This is called the GUARANTEED_MINIMUM_STATIC_RULES.

Working on that a bit today


Here is the recommended, step-by-step workflow for executing a **static** ruleset configuration in `declarativeNetRequest`.

---

### Step 1: Design and Structure Your Rule Scheme

* Decide what you are targeting (e.g., blocking ads, stripping trackers, upgrading HTTP to HTTPS).
* Identify whether you will use the lightweight `urlFilter` pattern matching or complex `regexFilter` patterns (keeping within the ASCII and RE2 constraints).
* Determine your rule layout, assigning logical **ID ranges** and **priorities** (e.g., `priority: 1` for generic blocks, `priority: 2` for specific site overrides).

### Step 2: Write the Static JSON Rule Files

* Create your JSON ruleset file (e.g., `ruleset_primary.json`) at the root or within a dedicated subfolder of your extension.
* Populate it as a clean JSON array containing your structured rule objects (`id`, `priority`, `action`, `condition`).

### Step 3: Register the Ruleset in the Manifest

* Open your `manifest.json`.
* Add the `declarative_net_request` key.
* Define your `rule_resources` array, assigning a unique string ID to your JSON file path and setting `enabled: true` by default (unless you want it turned off until a user explicitly activates it).
* Ensure you declare the `"declarativeNetRequest"` permission.

### Step 4: Declare Web Accessible Resources (If Redirecting)

* *Skip this step if you are only doing "block" or "allow" actions.*
* If your rules redirect web traffic to local assets packaged inside your extension (like a blank placeholder image or script), declare those exact paths in the manifest's `web_accessible_resources` array.

### Step 5: Load and Debug via Unpacked Extension

* Open `chrome://extensions` and turn on **Developer Mode**.
* Click **Load unpacked** and select your extension directory.
* **Crucial step:** Check the extension card for errors. Chrome *only* surfaces structural syntax mistakes, duplicate IDs, or invalid regex constraints for **unpacked** extensions. If it's packed, these rules are silently ignored.

### Step 6: Test the Implementation

* Browse to the target URLs to confirm the blocking or redirecting behavior works seamlessly.
* If you need to verify exactly which rule is catching a request, temporarily add the `"declarativeNetRequestFeedback"` permission to utilize debugging methods in your service worker console.