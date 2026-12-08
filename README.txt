stephaniezhang.art
==================

Static site, no build step. Served by GitHub Pages from main.

index.html        landing page
art/index.html    art site: works, info, exhibitions, curatorial, research,
                  notebook. Each page is a <section> or <article> whose id starts
                  with "v-", opened by its hash (art/#research).
portfolio/        single-page portfolio with its own media folder
images/ video/ audio/ fonts/   shared by the landing page and the art site

Old links like stephaniezhang.art/#research are forwarded to art/#research by
the script in the head of index.html.

Videos are MP4 (H.264) with a WebM fallback and a -poster.jpg.

The landing page plays a photonic skin under the cleanroom microscope changing colour:
video/sc-bloom-fwd.mp4 while the visitor breathes on it (pointer or finger) and
video/sc-bloom-rev.mp4, the same frames reversed, as it dries. Both are 1920 x 1366
re-encodes of an 11.16 cleanroom capture; the page switches between them at the
mirrored frame, so they must stay the same length.

The art index and work pages open on footage (video/sc-micro-*, video/ev-bioprinter-loop,
portfolio/media/*). Stills on the art pages drift slowly while on screen.

Preview locally: python3 -m http.server, then open http://localhost:8000
