# Quicksilver paint with stealth PPF — instructions

Purpose

This README explains how to produce a "quicksilver paint with stealth PPF" version of modely-2025-base/template.png and where to place the edited file in this branch. It's a placeholder guide — after you create the edited PNG, upload it to this branch and open a PR.

Target file (suggested)

- modely-2025-base/template-quicksilver-stealth-ppf.png

Photoshop (recommended, quick steps)

1. Duplicate the template layer.
2. Make a metallic base: Desaturate, increase contrast (Levels/Curves), add subtle grain (Filter > Noise ~2–4%, Overlay 50–60%).
3. Tint silver: new layer with a soft vertical gradient (light silver → cool gray, e.g., #E6E9EC → #9DA2A8), set to Overlay/Soft Light at 30–50%.
4. Add specular highlight: narrow soft white streak (Screen, 15–30%) and a high-pass duplicate (2–4 px) set to Overlay to boost micro-contrast.
5. Apply stealth PPF: new layer fill 50% gray, set to Multiply or Soft Light at 10–25% opacity to mute sheen and saturation.
6. Add subtle matte texture: paste small-grain paper/noise, desaturate, set to Overlay at 5–12% opacity.
7. Final color tweak: slightly cool the image (Vibrance/Hue −5 to −10), flatten, export PNG.

GIMP (equivalent)

- Follow the same sequence using Desaturate, Levels/Curves, Filters → Noise, Layer Modes (Overlay / Soft light / Multiply), and export as PNG.

ImageMagick (automated, approximate)

- An example command (tweak parameters per taste):

  convert modely-2025-base/template.png \
    \( +clone -colorspace Gray -contrast-stretch 0.5% -attenuate 0.4 +noise Gaussian -blur 0x1 -sigmoidal-contrast 4x50% -fill "#C0C4CA" -colorize 30,30,35 \) \
    -compose overlay -composite \
    \( -size 1x1 xc:"#2F3032" -scale 100%x100% -blur 0x2 -evaluate multiply 0.12 \) \
    -compose multiply -composite \
    -modulate 95,95,100 \
    -quality 92 modely-2025-base/template-quicksilver-stealth-ppf.png

- Optionally composite a grain texture:
  convert quicksilver_stealthppf.png grain.png -gravity center -compose overlay -define compose:args=10 -composite final.png

Notes

- The ImageMagick route is an approximation and may need manual touch-ups for realistic metallic reflections and film texture.
- When you upload the final PNG, I can commit it to this branch and open a PR if you want.

Suggested commit message

- "Add README: quicksilver paint with stealth PPF instructions"

What I did

- Added this placeholder README to branch `add/quicksilver-stealth-ppf-readme` at `modely-2025-base/README_quicksilver-stealth-ppf.md`.

Next steps

- Upload your edited PNG to `modely-2025-base/template-quicksilver-stealth-ppf.png` in this branch and tell me to commit it.
- I can then open a PR from `add/quicksilver-stealth-ppf-readme` into the default branch if you want.
