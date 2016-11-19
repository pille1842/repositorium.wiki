Repositorium ships with a few methods to export data from your project repository through the browser.

## Raw content

You can see the source code of any file in your repository by simply adding the `raw` GET query parameter to the URL, like this: http://localhost:8000/diary/2016/november/23rd.md?raw

This is also useful if you wish to display images that are in your project repository, since by default, Repositorium will display images surrounded by the full page layout. To include an image from your project repository somewhere else, simply link to it like this:

```markdown
![This is the alt-text](/path/to/image.png?raw)
```

To get the raw view of a file, you can also use the "Raw" link in the "Export" menu on the top right of any page.

## Download

You can download any file's source by clicking on the "Download" link in the "Export" menu on the top right, or by appending `?download` to the URL.

## Slideshow

Repositorium comes with [Remark](https://remarkjs.com/), a JavaScript slideshow tool that automatically converts Markdown files into beautiful slideshows in your browser. With this feature, you can present any page in your wiki as an instant slideshow (pretty cool, huh?). Simply click on the "Slideshow" link in the "Export" menu on the top right of the page, or append `?remark` to the page URL in your browser.

Individual slides are separated by horizontal rulers that you can put in your page source like this:

```markdown
# This is slide 1

Some text to be displayed.

---

# This is slide 2

Another slide with some text and an image:

![Cool](/path/to/image.png?raw)
```

For more information on this topic, see Remark's own manual.