# Troubleshooting

## Start with Test Connection

In **Capture One › Settings › Plugins › PhotoPress**, choose the website and click **Test Connection**. It names most problems with the site, the login and PhotoPress. See [Setting up a website](Setting-up-a-website#3-test-connection).

## "PhotoPress needs a license."

The trial has ended, or your license can't be used any more. The message says which. See [If your license stops working](License#if-your-license-stops-working).

## The success notification doesn't appear

On current versions of macOS, Capture One's "publish finished" notifications for plugins can be blocked by macOS, even with notifications allowed. This is a Capture One issue, not the plugin's. The images are still published; errors are always shown. Check the result in your WordPress Media Library, or in the plugin's log.

## An image was added again instead of updated

Images are matched by file name. See [How images are matched](Updating-images#how-images-are-matched). Check that:

- Capture One's output name is the image name, and the image wasn't renamed.
- **Duplicate existing images** is off, on the Advanced tab.

Then delete the extra copy in WordPress, and remove it from any gallery it was added to.

## "Select a page, or uncheck …"

**Add images to a page's gallery** or **Attach new images to a page** is ticked, but no page is chosen. Choose one, or untick the box. Capture One remembers ticked boxes from last time.

## "… images are larger than the site allows"

See [Image size limit](Image-size-limit).

## "This image is already on the site, and it cannot be updated."

Updating needs PhotoPress on the site. Install or update it, or tick **Duplicate existing images** to publish a new copy.

## The page I chose last time is gone

Capture One only keeps options that are visible. If you untick both page boxes, the page is forgotten when the dialog closes. Choose it again.

## The plugin's log

The plugin records what it did in `~/Library/Logs/com.captureone.PhotoPressPluginHost.log`: each image, whether it was new or updated, and gallery results. In Finder, choose **Go › Go to Folder…** and enter `~/Library/Logs`.

When you [report a problem](https://github.com/photopress-dev/photopress-capture-one-releases/issues/new/choose), paste the lines from around that time. Remove your site's address or file names if you'd rather not share them.
