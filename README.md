# Wuu26.github.io

Personal academic homepage of **NG Insu (吴彦澍)**.

🌐 [wuu26.github.io](https://wuu26.github.io)

## About

Undergraduate student at Peking University, majoring in Intelligence Science and Technology and pursuing a dual degree in Business Administration. Interested in AI alignment, embodied intelligence, vision-language-action (VLA) models, and world models (WM). Currently conducting research under the supervision of Prof. Yaodong Yang at Peking University and working as a Research Intern at BAAI (since August 2026).

## Updating the site

All visible text exists twice, once inside a `lang-en` block and once inside a `lang-zh` block. Change both.

| To change | Edit |
| --- | --- |
| Intro, research interests, projects | `_pages/about.md` |
| CV | `_pages/cv.md` |
| Sidebar name, bio, email, links | `author:` in `_config.yml` |
| Navigation links | `_data/navigation.yml` |
| Publications | `_data/publications.yml` (the file explains the format) |
| News on the homepage | `_data/news.yml` |

The Publications page and the homepage read `_data/publications.yml`. While it is empty the page shows a placeholder. Once it has entries they are listed on the Publications page, and entries marked `selected: true` also appear on the homepage as "Selected Publications". The News section on the homepage appears as soon as `_data/news.yml` has an entry.

To give the featured project a picture and links, see the comment above `.project-card` in `_sass/layout/_profile.scss`.

## Built with

[Jekyll](https://jekyllrb.com) · [academicpages](https://github.com/academicpages/academicpages.github.io) · GitHub Pages

## Contact

wys@stu.pku.edu.cn
