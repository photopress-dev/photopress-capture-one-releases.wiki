# Galleries

PhotoPress can add the images you publish to a gallery on a page or post.

![Adding images to a page's gallery](images/publish-tab-gallery.png)

1. On the **Publish** tab, tick **Add images to a page's gallery**.
2. Choose the page under **Page Title**, or enter its **Page ID**.
3. If the page has more than one gallery, enter the gallery's **Anchor**.
4. Optionally, tick **Remove existing images from the gallery**.

Every image published is added, new or updated. An image that's already in the gallery isn't added twice.

## The gallery's anchor

A page with several galleries needs to know which one. In the WordPress editor, select the gallery, open **Advanced** in the block settings, and give it an **HTML anchor**, such as `spring-2026`. Enter the same text under **Anchor**.

Without an anchor, PhotoPress uses the page's only gallery. If there are several, the result lists their anchors so you can pick one.

## Replacing a gallery's images

**Remove existing images from the gallery** makes the published images take the place of everything in the gallery, in the order they're published. The images taken out stay in your Media Library.

New images are added in the same format as the gallery's last image (size, link and so on).

## Static and dynamic galleries

| Gallery | What happens |
|---|---|
| **Static** (a normal Gallery block) | The image is added to the block. It isn't attached to the page unless **Attach new images to a page** is ticked. |
| **Dynamic** (shows the page's attached images) | PhotoPress attaches new images to the page, as that's what makes them appear. A dynamic gallery can't be replaced, only added to, and the result says so. |

## If an image isn't added

Publishing still succeeds, and the result says why, for example "1 not added: post has several galleries (spring, summer)" or "Someone is editing the post". Fix it and publish again.

Deleting an image from the Media Library doesn't remove it from galleries. Remove it from the gallery in the editor too.
