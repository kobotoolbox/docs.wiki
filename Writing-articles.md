# Dynamic Data Attachment

Adding an image:

1. Have an article page `some_name_here.md`.
2. Create new directory at `source/images/some_name_here` if such directory doesn't exist yet.
3. Add your image file to `source/images/some_name_here/FILENAME WITH EXTENSION`.
4. In your article write: `![image](/images/some_name_here/FILENAME WITH EXTENSION)`.

Adding a video:

1. Add your: `mp4` file to `source/_static/files/`
2. In your article write: `<video controls><source src="./_static/files/FILENAME WITH EXTENSION" type="video/mp4"></video>`

Downloadable file link:

1. Add your file to `source/_static/files/`
2. In your article write: `<a download href="./_static/files/FILENAME WITH EXTENSION">LINK TEXT</a>`
