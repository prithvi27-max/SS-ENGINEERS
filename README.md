# S S Engineers website: update steps

Contact details: open "Contact details" to change the phone, WhatsApp or email. Turn "Show the phone number" off and visitors only see a "Call us" button that dials the number, without the digits on screen.

Every photo on the site can be changed from the admin panel at app.pagescms.org (sign in with GitHub, open the ss-engineers-site repository):
- Main site images: logo, the top photo, owner photo, TÜV badge
- Our work photos: add, delete, reorder, caption, and choose the segment. The first photo of a segment is also its picture in "What we make".
- Inside our shop photos: add, delete, reorder, caption
- Customers: add or remove names, add a logo

Click Save. The website updates in about a minute.

## Photo tips
Keep each photo under about 500 KB so the site stays fast. Free tool to shrink photos: squoosh.app.

## Updating the live site (what to do now)
GitHub accepts 100 files at a time, so the files come in two folders. Upload what is inside "Upload 1", commit, then do the same with "Upload 2". Together they hold:
index.html, .pages.yml, README.md, data/work.json, data/customers.json, images/work/, images/customers/ and images/workshop.jpg.
.pages.yml starts with a dot, so your computer may hide it. Turn on "Show hidden files" to see it.
Your logo, contact details, owner photo and shop photos are not in this folder, so they stay as they are.
data/work.json replaces the old "Our work" list, including any captions changed in the admin panel.
data/customers.json replaces the customer list and adds the logos.

## Photo style
New work photos look best at 1200 x 900 pixels on a plain white background.

## Not editable in the admin panel
Address, page text and images/workshop.jpg are changed in the files.
