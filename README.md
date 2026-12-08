# Flesh Dynamics: product page

The product page and documentation for **Flesh Dynamics**, a layered soft-body and gore simulation add-on for
Blender (4.5 or newer; tested on 5.3): objects and rigged characters made of skin, fat, muscle, organs, bones and
blood that can be cut, torn and crushed, simulated on the GPU with a Material Point Method solver and set up with
presets or in the add-on's own node editor.

This repository holds only the description, the media and the docs. The add-on itself is sold on Superhive and is not
included here.

- Product page: `index.html`, at https://blenderprocedural.github.io/flesh-dynamics/
- Documentation: `docs.html`, at https://blenderprocedural.github.io/flesh-dynamics/docs.html
- `video.html`: the promo video in a full window (`video.html?v=tutorial` for the quick start)
- `images/`: the page images and the video posters; `media/`: the two videos and the feature loops (MP4)
- Inter is bundled in `fonts/` and the videos are served from this repository, so the pages make no external
  requests
- The characters in the renders are downloaded models, used for the pictures only: no model file is part of this
  repository or of the add-on

## Embedding

Inside an iframe the page scales with the frame's width (the whole layout is in `rem`, and `1rem` is 1/52 of the
frame width), so its height is very nearly a fixed multiple of its width. The `aspect-ratio` style gives the iframe
the page's height at 832 px, 10730 px; `height` is only a fallback. In a narrower frame the lines break at other
words and the page comes out up to about 1 % taller: it then scales itself down by that much, so its end is never cut
off. Links to other pages open in a new tab, and the page posts its height to the parent as
`{type: "flesh-dynamics-height", height}`.

```html
<iframe src="https://blenderprocedural.github.io/flesh-dynamics/" title="Flesh Dynamics" width="100%" height="10730"
  frameborder="0" allowfullscreen style="width:100%;height:auto;aspect-ratio:832/10730;border:0;display:block"></iframe>
```

`embed-preview.html` shows the frame at two column widths. After a change to the page, measure its height again in a
frame 832 px wide and put the new number in both places. Add `?embed=1` to the URL to see the scaled layout outside an
iframe.

## License

All renders, videos, text and code in this repository are © BlenderProcedural. All rights reserved.
