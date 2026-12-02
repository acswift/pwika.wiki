In 2024 (Illustrator **28.6** through **28.7.1**), Adobe experimented with changing the format of exported SVG files. With the release of Illustrator 2025, Illustrator has reverted back to the original format.

The permanent format is called **Data-Name**, and the temporary format was called **x2F**.

* * *

> ### Illustrator Version Information
>
> | Illustrator Version       | Data-Name SVG | x2F SVG |
> |---------------------------|---------------|---------|
> | 2023 · 27.x               | √             |         |
> | 2024 · 28.5 (and earlier) | √             |         |
> | 2024 · 28.6-28.7.4        |               | √       |
> | 2025 · 29.x               | √             |         |

---
### Configure Your Pwika Site

The SVG format affects which versions of **Pwika Vibe** and **Cloud Module** you will need.

In **Pwika Cloud**, navigate to **Script Sets**, and:

1.  enable the version of Pwika Vibe which applies
2.  disable the version of Pwika Vibe which does *not* apply

In **Pwika Cloud**, navigate to **Modules** › **Cloud Module** and:

1.  enable the Script › SVG which is compatible
2.  disable the incompatible version

You must do this for both the mobile and computer versions of Cloud Module.

---
### How Can I Be Sure?

You can download this [test file](https://files.svija.love/SVG%20Format.zip) and follow these steps. In Illustrator:

1.  File › Export › Export As…
2.  Choose "Format: SVG" then click "Export"
3.  Click "Show Code" (in the SVG options dialog)

You will see either:

1.  `<rect id="x_x2F_y" class="cls-1"`   **x2F format**
2.  `<rect id="x_y" data-name="x/y" class="cls-1"`   **Data-Name format**
