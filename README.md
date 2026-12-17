# neuroanimal.github.io

Portfolio home page: **https://neuroanimal.github.io/**. Every project is listed with a live demo,
its documentation and its source code.

Demos published from this repository live in sub-folders (`ocr_in_browser/`, `finance/`, `war/`,
`markdown/`, `virus/`). Projects with their own repository publish their own GitHub Pages site and
are linked from `index.html`.

`index.html` is generated: edit the project list in `tools/portfolio/build_index.py` (or the page
layout in `tools/portfolio/index.template.html`) and run `python3 tools/portfolio/build_index.py`.
Screenshots for the previews are in `assets/thumbs/` as 480x300 WebP.

`ai_platform/index.html` is generated too, from the "Example scenarios" section of the ai_platform
README: in the `ai_platform` repository run
`python scripts/build_demo_page.py <this repo>/ai_platform`, then commit the result here.
The screenshots in `ai_platform/assets/` are kept by hand.
