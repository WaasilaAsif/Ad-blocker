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
       “matches”: [“http://localhost:3000/”],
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
