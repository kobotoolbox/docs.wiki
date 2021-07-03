# Dynamic Data Attachment

Using files with spaces in name is illegal - please use `_` or `-` to be safe. If you encounter any issues please contact [@magicznyleszek](https://github.com/magicznyleszek) :)

Adding an image:

1. Have an article page `some_name_here.md`.
2. Create new directory at `source/images/some_name_here` if such directory doesn't exist yet.
3. Add your image file to `source/images/some_name_here/FILENAME WITH EXTENSION`.
4. In your article write: `![image](/images/some_name_here/FILENAME WITH EXTENSION)`.

Adding a video:

1. Have an article page `some_name_here.md`.
2. Create new directory at `source/_static/files/some_name_here` if such directory doesn't exist yet.
3. Add your video file to `source/_static/files/some_name_here/FILENAME WITH EXTENSION` (`mp4` is prefered).
4. In your article write: `<video controls><source src="./_static/files/some_name_here/FILENAME WITH EXTENSION" type="video/mp4"></video>`. Note: if you use other format than `mp4` you will need to update `type=` attribute accordingly.

Downloadable file link:

1. Have an article page `some_name_here.md`.
2. Create new directory at `source/_static/files/some_name_here` if such directory doesn't exist yet.
3. Add your file to `source/_static/files/some_name_here/FILENAME WITH EXTENSION`.
4. In your article write: `<a download href="./_static/files/some_name_here/FILENAME WITH EXTENSION">LINK TEXT</a>`.
