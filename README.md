# Goklyn landing page

A single-page HTML prototype for a technology consultancy. The repository contains [the implemented page](goklyn-quantum-cyber.html). There is no editable Figma file in this checkout.

## Local preview

Run this command from the repository root with Python 3:

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open [the landing page](http://127.0.0.1:8080/goklyn-quantum-cyber.html). You can also open the HTML directly. Select **Services** to reach the domain cards, then narrow the viewport below 768 px to inspect the responsive layout.

```mermaid
flowchart LR
    Page[Single HTML file] --> Layout[Inline CSS and media query]
    Page --> Script[Inline JavaScript]
    Script --> Scroll[Anchor scrolling]
    Script --> Background[Animated background]
```

Only the Home and Services sections currently have navigation targets. Research, Team, Contact and the call-to-action button are design placeholders. No backend or form submission is included.

---

If you find this project useful, please consider giving it a ⭐ star!
