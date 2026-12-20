# UNO Q Workbench

**Play Live:** https://0xroshii.github.io/unoq-workbench/

Interactive browser game for learning the Arduino UNO Q dual-chip board - Linux vs MCU tasks, active-low LEDs, safe 3.3 V pins, power inputs, Bridge calls, 8x13 LED matrix, and App Lab.

## Highlights
- Split tasks between the Linux processor and the microcontroller
- Wire active-low LEDs, pick safe 3.3 V pins, and choose valid power inputs
- Connect Python and sketch logic with Bridge calls
- Paint the 8x13 LED matrix and ship an App Lab app on an interactive UNO Q board

## Run Locally
Single self-contained HTML browser game — no build step or backend required.

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser (or open `index.html` directly).

## License
[MIT License](LICENSE)
