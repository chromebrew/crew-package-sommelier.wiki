<ol>
  <li>Go to <code>chrome://os-settings/display</code></li>
  <li>Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>J</kbd> to open the debug console</li>
  <li>Paste the following into the debug console and press <kbd>Enter</kbd>:
    <pre lang='javascript'>
div = document.createElement('div');
div.style = 'height: 1in; width: 1in;';
document.body.appendChild(div);
<br/>
chrome.system.display.getInfo( (displayUnitInfo) => {
  let displayZoomFactor = displayUnitInfo[0].displayZoomFactor.toFixed(1),
              screenDPI = div.offsetWidth,
              scaledDPI = screenDPI * (window.devicePixelRatio || 1),
             defaultDPI = (scaledDPI / displayZoomFactor).toFixed(0);
<br/>
  console.log(`DPI in default scale: %c${defaultDPI}`, 'color: cyan;');
} );
    </pre>
  </li>
  <li>An DPI value should be printed now, copy the DPI value</li>
  <li>Close the settings page and the console</li>
  <li>Paste the following to terminal and press <kbd>Enter</kbd>: <b>(replace <code>[DPI_value]</code> with the DPI value you just copied)</b>
    <pre lang='shell'>
echo '[DPI_value]' > ${CREW_PREFIX:-/usr/local}/etc/sommelier.dpi
restartsommelier
    </pre>
  </li>
</ol>

Now the DPI should be configured correctly, you can verify it by starting an X11 application and checking the font size.
