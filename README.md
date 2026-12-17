# HTML Practical File

**Student Name:** Dilpreet Singh
**Roll Number:** 2610998541
**College:** Chitkara University

A static website that works as my HTML practical file. The home page lists all 8 practicals. Practical 1 opens a theory PDF, and Practicals 2 to 8 each open a page that shows the complete, syntax-highlighted source code together with a live output.

No build tools, no server and no installation are required.

## Practicals

| No. | Practical | Labs | CO | Opens |
|-----|-----------|------|----|-------|
| 1 | Client–Server Architecture and HTTP Requests and Responses (Theory) | 1–2 | CO1 | `practical1.pdf` |
| 2 | Blog Webpage Using Semantic HTML | 3–6 | CO2 | `practical2.html` |
| 3 | Contact Form, Product Table, Favicon and Meta Tags | 7–10 | CO2 | `practical3.html` |
| 4 | Internal, External and Inline CSS with Selectors and Specificity | 11–12 | CO3 | `practical4.html` |
| 5 | CSS Text Formatting, Box Model and CSS Units | 13–16 | CO3 | `practical5.html` |
| 6 | Responsive Navigation Bar with Flexbox and Media Queries | 17–20 | CO3 | `practical6.html` |
| 7 | Pseudo-classes, Pseudo-elements and CSS Animation | 21–26 | CO4 | `practical7.html` |
| 8 | Bootstrap Grid Layout and Deploying a Static Website to GitHub Pages | 27–30 | CO5, CO6 | `practical8.html` |

The heading shown at the top of every practical's output is the name of that practical.

## Folder Structure

```
HTML-Practical-File/
├── index.html              <- Home page (open this first)
├── practical1.pdf          <- Practical 1: theory (PDF)
├── practical2.html         <- Practical 2: source code + live output
├── practical3.html         <- Practical 3
├── practical4.html         <- Practical 4
├── practical5.html         <- Practical 5
├── practical6.html         <- Practical 6
├── practical7.html         <- Practical 7
├── practical8.html         <- Practical 8
├── output/                 <- The actual runnable practical files
│   ├── practical2.html
│   ├── practical3.html
│   ├── practical4.html
│   ├── practical4.css      <- External style sheet used by Practical 4
│   ├── practical5.html
│   ├── practical6.html
│   ├── practical7.html
│   ├── practical8.html
│   └── images/
│       └── blog-banner.svg <- Image used in Practicals 2, 4 and 7
├── assets/
│   ├── css/style.css       <- Style sheet of the home page and code pages
│   ├── js/main.js          <- "Copy code" button
│   └── img/logo.svg        <- College logo placeholder
├── .nojekyll               <- Tells GitHub Pages to serve the files as they are
└── README.md
```

## How to Open the Project

**On your computer:** double-click `index.html`. It opens in your default browser, and all links work without a server.

**Online (GitHub Pages):** see the steps below. The home page is the default page of the published site.

## How to Run a Practical Separately

Every file inside the `output/` folder is a complete web page that runs on its own.

* Practicals 2, 3, 5, 6, 7 and 8: open the file in any browser.
* Practical 4: keep `practical4.html` and `practical4.css` in the same folder.
* Practicals 2, 4 and 7: keep the `images` folder next to the HTML file.
* Practical 8 uses Bootstrap from a CDN, so it needs an internet connection.

You can also copy the code from any practical page with its **Copy code** button, or use the **Download** button.

## Upload to GitHub and Publish with GitHub Pages

1. Create a new **public** repository on GitHub (for example `html-practical-file`).
2. Upload everything inside the `HTML-Practical-File` folder so that `index.html` is in the **root** of the repository. Use either the web page (*Add file → Upload files*) or Git:

   ```bash
   git init
   git add .
   git commit -m "Add HTML practical file"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repository>.git
   git push -u origin main
   ```

3. Go to **Settings → Pages**.
4. Under *Build and deployment*, choose **Deploy from a branch**, select the branch **main** and the folder **/ (root)**, then click **Save**.
5. After one or two minutes the site is live at:

   ```
   https://<your-username>.github.io/<your-repository>/
   ```

All links in the project are **relative** (for example `practical1.pdf` and `output/practical2.html`), so they work on your computer, on GitHub Pages and from any repository name.

## Changing the College Logo

The home page and the code pages use `assets/img/logo.svg` as a placeholder. To use your own logo, replace that file with your logo saved under the same name. If your logo is a PNG or JPG file, save it as `assets/img/logo.png` and change `logo.svg` to `logo.png` in `index.html` and in the `practical2.html` to `practical8.html` files.

## Technologies Used

HTML5, CSS3, JavaScript, Flexbox, Bootstrap 5.3 (CDN).
