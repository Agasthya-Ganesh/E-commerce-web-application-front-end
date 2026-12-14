# Sports storefront

A responsive product catalogue built with HTML and CSS. The page groups cricket bats, balls and clothing into separate sections beneath a promotional area.

## Preview

Open [item.html](project1/item.html) in a browser, or run the following command from the repository root and visit [the catalogue](http://localhost:8000/item.html).

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory project1
```

Some images are hosted on external sites. Their availability depends on those sources.

## Layout walkthrough

Compare the page at **1200px** and **390px**. Resize through **600px** to inspect how the smaller-screen rules change the layout.

| Stylesheet | What to inspect |
| --- | --- |
| [style.css](project1/style.css) | Main page and product display |
| [utility.css](project1/utility.css) | Shared utility classes |
| [responsive.css](project1/responsive.css) | Layout overrides at 600px and below |

The search control and navigation illustrate the interface. The project does not include a product database, payment processing or an order service.
