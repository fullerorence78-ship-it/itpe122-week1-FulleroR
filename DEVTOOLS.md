# DevTools

Website: https://www.dorsu.edu.ph

## B1. Elements panel
![B1 Elements](screenshots/b1-elements.png)
Inspected Element: Main university title ("Davao Oriental State University") in the header
Tag Name: <h2>
Attribute: class="start-title"
Parent Element: <div class="site-branding">
Editing the text in DevTools only changes the temporary copy of the webpage loaded in my browser's memory. It does not modify the original website file stored on the DOrSU server. When I refresh the page, the browser loads the original version again, causing my changes to disappear.

## B2. Styles panel

**Selected element:** `<h2 id="start-title">` ("Start your DOrSU journey")

**color:** `#fff` (white), from the rule `#dorsu-home .dh-dark h1, h2, h3, h4` at (index):1090
**font-family:** `'Source Serif 4', Georgia, serif`, from the rule `#dorsu-home h1, h2, h3, h4` at (index):1079
**font-size:** `32px`, from the element's own inline `style="font-size: 32px"`

**Crossed-out property:** `color: var(--navy);` in the rule `#dorsu-home h1, #dorsu-home h2, #dorsu-home h3, #dorsu-home h4` at (index):1079

**Why the browser ignored it:**
The browser ignored color: var(--navy); because another CSS rule has higher specificity. The winning rule, #dorsu-home .dh-dark h2, is more specific because it includes an additional class selector, .dh-dark. Therefore, the browser prioritizes color: #fff; and displays the heading in white instead of navy.

![B2 Styles](screenshots/b2-styles.png)

## B3. Network panel

| What I checked | My finding |
| --- | --- |
| Request URL | https://www.dorsu.edu.ph/|
| Request method | GET|
| Status code | 200 |
| Content-Type (response header) | text/html; charset=UTF-8 |
| Server (response header shown) | cloudflare |
| Total number of requests | 79 |
| Total data transferred | 2.3 MB |
| Load time (no throttling) | 2.22 s |
| Load time (Slow 4G) | 14.60 s |
| Largest file and its size | Main banner image (680 kB) |

![B3 Network](screenshots/b3-network.png)

## B4. Reflection

The page sends many separate requests because the HTML file only contains the basic structure of the website. The browser still needs to download other files, such as CSS, JavaScript, fonts, and images, to display everything properly. When I changed the network to Slow 4G, the loading time increased from less than two seconds to almost fifteen seconds because the files, especially the images and scripts, take longer to download. This can be a problem for students living in different municipalities in Davao Oriental where internet connections are weak or unstable. They may experience slow loading or even timeouts when trying to check school announcements or access their student portals.