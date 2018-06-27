For example: [Foxy Gestures](https://addons.mozilla.org/zh-TW/firefox/addon/foxy-gestures/)
```
executeInBackground(() => {
    getActiveTab(tab => {
        chrome.runtime.sendMessage('PopupWindow@ettoolong', {
            action: 'popupWindow',
            tabId: tab.id
        });
    });
}, []);
```
