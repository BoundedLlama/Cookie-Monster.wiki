{
  "manifest_version": 2,
  "name": "Cookie Manager",
  "version": "1.0",
  "description": "Manage website cookies",
  "icons": {
    "48": "icon.png"
  },
  "permissions": ["storage", "activeTab"],
  "browser_action": {
    "default_icon": "icon.png",
    "default_popup": "popup.html"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"]
    }
  ]
}
