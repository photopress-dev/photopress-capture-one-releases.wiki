# Publishing

Select the images in Capture One, then choose **PhotoPress** from the **Publish** menu (it's also in the right-click menu).

![PhotoPress in the Publish menu](images/publish-menu.png)

The Publish dialog has two PhotoPress tabs, **Publish** and **Advanced**, followed by Capture One's processing tabs.

## Publish tab

Where the images go.

![The Publish tab](images/publish-tab.png)

| Option | |
|---|---|
| **Publish to** | The website. It starts on "Choose a website…", and publishing waits until you choose one. |
| **Add images to a page's gallery** | Adds the published images to the gallery on a page. See [Galleries](Galleries). |
| **Attach new images to a page** | Attaches newly uploaded images to a page. See [Attaching images to a page](Attaching-images-to-a-page). |
| **Page Title** | Shown when either box above is ticked. The site's 40 most recently edited posts and 40 most recently edited pages, drafts and scheduled ones included. |
| **Page ID** | For a page that isn't in the list. Shown while Page Title is on "Select…". |

If you tick either box without choosing a page, publishing stops with "Select a page, or uncheck …".

![A gallery and a page chosen](images/publish-tab-gallery.png)

## Advanced tab

How images that are already on the site are handled. See [Updating images](Updating-images).

![The Advanced tab](images/advanced-tab.png)

| Option | Default | |
|---|---|---|
| **Update image meta-data** | On | When an image is updated, PhotoPress reads its keywords and alt text again from the new file. Turn off to keep an image's terms and hand-written alt text. |
| **Update alt text and caption usage** | On | When an image is updated, every post and gallery showing it gets its current alt text and caption. |
| **Duplicate existing images** | Off | Upload images as new copies instead of updating the ones already on the site. |
| **File name suffix** | Empty | Text added to the file name after a dot: `pa` publishes `IMG_1234.jpg` as `IMG_1234.pa.jpg`. |

The first two are shown only when **Duplicate existing images** is off, since they only apply to updates.

Images are matched by file name, so keep the suffix the same once you've used it. After a change, images published with the old suffix are uploaded again as new ones. Images published before you set a suffix are still updated. WordPress adds an underscore to a suffix that looks like a file type, such as `web`: the file is stored as `IMG_1234.web_.jpg`. To avoid that, use something like `web-2560`.

## Processing tabs

Capture One's own tabs: file format, size, sharpening and metadata. The plugin's defaults are JPEG at quality 85, 2560 px on the long edge, with copyright, keywords and other metadata included, and **GPS location left out**. Change them as you like; Capture One remembers them. See [Image size limit](Image-size-limit) for the size.

## Title, caption and alt text

These come from each image's metadata, read on the site: WordPress reads the title and caption when an image is uploaded, and PhotoPress sets alt text from its template. Set them in Capture One's metadata (IPTC) and they follow the image.

## Capture One remembers your choices

Capture One keeps the options you used last time, including the website and page. Check them before publishing to a different place.

## When publishing is done

Capture One shows the result as a notification, for example "WordPress: 2 new, 1 updated. Added 3 to the gallery." On some versions of macOS these notifications don't appear; see [Troubleshooting](Troubleshooting). Errors always appear in Capture One.
