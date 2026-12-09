# Hand Drawing

Draw in the air with the index finger of one hand. The page watches your hand through the webcam; the tip of
your index finger is the pen.

Open **https://lelelilo-studios.github.io/hand-drawing-web/** in a current Chrome or Edge on a desktop computer.

## How to use it

1. The page first asks **which hand** you will draw with: click or tap *Left* or *Right*, or press `L` or `R`.
   From then on only that hand counts: the other one never moves the cursor and never draws.
2. Allow the camera when the browser asks. (Without a camera you can still draw with the mouse, or a finger on
   a touch screen.)
3. **Point** with your index finger, the other fingers curled, to draw. **Open your hand** (or make any other
   shape) to move without drawing. The cursor is a hollow ring while it only moves, and a glowing dot while it
   draws.
4. **Tools** are along the top: eight colours, three brushes, eraser, undo, clear, save, and switching hands.
   Hold your fingertip over one for a little more than half a second (a ring fills while you wait), or click
   or tap it. *Clear* needs a longer hold, or a second click.

| Key | What it does |
| --- | --- |
| `L` / `R` | answer the question: left or right hand |
| `Z` | undo (it brings back a cleared page, too) |
| `S` | save the drawing as a PNG file |
| `H` | switch hands (the drawing is kept) |
| `V` | show or hide the small camera picture |
| `Tab` | show or hide the debug corner (frame rate, tracking time, hand confidence) |
| `Shift`+`Delete` | clear the page |

## Privacy

The camera's pictures stay in the page's memory, on your computer. Nothing is stored, nothing is uploaded and
nothing is sent anywhere: the hand tracking runs inside the page itself. The page loads nothing from other
sites (no fonts, no analytics, no libraries): everything it needs is in this folder.

## What it needs

- A browser with **WebGPU**: a current Chrome or Edge on a desktop computer. There is no WebGL version; a
  browser without WebGPU is told so.
- A webcam, for drawing by hand. The page must be served over `https` (or from `localhost`) for the browser to
  offer the camera.

## What is in this folder

`index.html`, the app itself in `pkg/` (WebAssembly and the JavaScript that loads it), and `favicon.svg`. This
is a built page: there are no sources here.

The hand tracking uses MediaPipe's hand landmark models, which are inside `pkg/handdraw_bg.wasm` unchanged.
They are Copyright The MediaPipe Authors and licensed under the Apache License 2.0: see `MEDIAPIPE-NOTICE.txt`
and `MEDIAPIPE-LICENSE.txt`.
