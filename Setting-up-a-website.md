# Setting up a website

## 1. Create an application password in WordPress

The plugin logs in to WordPress with an **application password**, not your normal password.

1. In WordPress, go to **Users › Profile**.
2. Under **Application Passwords**, enter a name such as "Capture One" and click **Add New Application Password**.
3. Copy the password WordPress shows. It's shown only once.

Your site needs HTTPS for application passwords.

## 2. Add the website in Capture One

Open **Capture One › Settings › Plugins › PhotoPress**, click **Add Website**, and fill in:

| Field | |
|---|---|
| **Name** | Optional. How the site is shown in the Publish dialog. Without it, the site's address is used. |
| **Site address** | The address of the WordPress site, for example `https://example.com`. |
| **Username** | Your WordPress username. |
| **Application password** | The password from step 1. It's stored in your Mac's Keychain. |

![PhotoPress settings in Capture One](images/settings-website.png)

Add as many websites as you publish to. Use the **Website** menu to switch between them, and **Remove This Website** to delete one; there's no confirmation.

## 3. Test Connection

Click **Test Connection**. It checks, in order, and stops at the first problem:

| Check | If there's a problem |
|---|---|
| The address is a WordPress site with its REST API on | "This address doesn't look like a WordPress site." Check the address. |
| The login works | "The username or application password is wrong.", or "WordPress didn't receive the login": some web servers remove the login header, and your host can turn that off. |
| PhotoPress is installed and active | "PhotoPress isn't installed on this site." |
| Your account can upload media | Use an account with the Author role or higher. |
| The WordPress features publishing needs are available | Either WordPress is older than 6.6, or a security plugin has turned some features off. The message says which, and lists them. |
| PhotoPress is up to date | "The PhotoPress plugin installed on this WordPress website is out of date." Update PhotoPress. |

When everything is fine, it shows the account it connected as, and the site's image size limit:

> ✅ Connected as photographer. PhotoPress is installed; images can be published, updated and added to galleries. Images may be up to 2560 px on the long edge; larger ones are not published.

Next: [Publishing](Publishing).
