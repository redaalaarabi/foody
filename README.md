# Foody

A restaurant website and staff admin, in English and French.

**Live demo: [redaalaarabi.github.io/foody](https://redaalaarabi.github.io/foody/)** · [version française](https://redaalaarabi.github.io/foody/fr)

![Foody home page in English](docs/home-en.jpg)

## Try it

1. Open the [live demo](https://redaalaarabi.github.io/foody/). The home page shows whether the restaurant is open right now, with its address and phone number.
2. Switch between **EN** and **FR** in the header. Navigation, page copy, dish text and price formatting change with the language.
3. Go to **Menu**. Search by dish or ingredient (try `pastrami`), pick a category, or filter by chef's picks and plant-based.
4. Open a dish to see its details.

| Français | Menu |
| --- | --- |
| ![Foody home page in French](docs/home-fr.jpg) | ![Foody menu with category filters](docs/menu.jpg) |

## What this repository holds

This branch is the built static demo served by GitHub Pages, not the source code.

- Built with React, Vite and Tailwind CSS.
- The menu is read from [`api/data.json`](api/data.json), so the demo runs without a server.
- The staff sign-in page is visible at `/admin/login`, but signing in needs the backend, which this static demo does not include.
- The address, phone number and dishes are sample data.
