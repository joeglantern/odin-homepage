# joeglantern

Live: https://joeglantern.github.io/odin-homepage/

A homepage for my projects from The Odin Project, newest first, with their pages and their code. It is one HTML file and one stylesheet. Its only script is Cloudflare Web Analytics, which counts visits without cookies.

The layout changes at 1000 and 600 pixels, and it works from 320 pixels up. `picture` gives phones a closer crop of some projects, and `srcset` gives each screen the smallest picture that stays sharp.

The lantern swings on its hook when the page opens. If your device asks for less motion, the page uses `lantern.svg`, which is still, in place of `lantern-swinging.svg`.

Open `index.html` to see it. Made for The Odin Project's Advanced HTML and CSS course.
