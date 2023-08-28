- Go to `chrome://os-settings/display`
- Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>J</kbd> to open the debug console
- Paste the following into the debug console and press <kbd>Enter</kbd>:
```javascript
console.log(`DPI in default scale: %c%s`, 'color: cyan;', Math.ceil((await chrome.system.display.getInfo)[0].dpiX);
```
#### --- OR ---
```javascript
div = document.createElement('div');
div.style = 'height: 1in; width: 1in;';
document.body.appendChild(div);

chrome.system.display.getInfo( (displayUnitInfo) => {
  let displayZoomFactor = displayUnitInfo[0].displayZoomFactor.toFixed(1),
              screenDPI = div.offsetWidth,
              scaledDPI = screenDPI * (window.devicePixelRatio || 1),
             defaultDPI = (scaledDPI / displayZoomFactor).toFixed(0);

  console.log(`DPI in default scale: %c${defaultDPI}`, 'color: cyan;');
} );
```

- An DPI value should be printed now, copy the DPI value</li>
- Close the settings page and the console</li>
- Paste the following to terminal and press <kbd>Enter</kbd>: **(replace `[DPI_value]` with the DPI value you just copied)**
```shell
echo '[DPI_value]' > ${CREW_PREFIX:-/usr/local}/etc/sommelier.dpi
restartsommelier
```

- Now the DPI should be configured correctly, you can verify it by starting an X11 application and checking the font size.
