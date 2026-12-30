# NERC 2027 website

This repository holds the website for NERC 2027, the National
Engineering Robotics Contest, organized by the Department of Mechatronics
Engineering, NUST College of E&ME.

Once published, the site address will be <https://ceme-dmts.github.io/nerc27/>.

## What each file does

| File | Purpose |
| --- | --- |
| `docs/index.html` | The words and links on the page |
| `docs/styles.css` | The colours, sizes and layout |
| `docs/images/` | The pictures on the page |
| `docs/.nojekyll` | An empty file telling GitHub to publish the files as they are. Leave it alone. |
| `.gitignore` | Kinds of files Git should leave out, such as spreadsheets |
| `CLAUDE.md` | Rules for the AI assistant working on this repository |

## Publish the site (first time only)

The website files must be on the `main` branch first.

1. Open the repository on GitHub and click **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the branch **main** and the folder **/docs**, then click **Save**.
4. Wait a few minutes, then refresh the Pages screen to see the site address.

You need admin access to the repository to do this. Afterwards, every change
that reaches `main` is published automatically.

## Change the words on the page

1. On GitHub, open `docs/index.html` and click the pencil icon.
2. Change only the text between the tags. For example, in
   `<h2>What is NERC?</h2>`, change `What is NERC?` and keep `<h2>` and `</h2>`.
   Write `&amp;` where you want an `&` sign.
3. Click **Commit changes**, choose **Create a new branch**, and follow the
   steps to open a pull request.
4. Check the changes, then click **Merge pull request**. The site updates a few
   minutes later.

If the page looks old, refresh it with Ctrl+F5 (Cmd+Shift+R on a Mac).

## Preview on your computer

On the repository page, click **Code**, then **Download ZIP**. Unzip it and
double-click `docs/index.html`. It opens in your browser, with no other
software needed.

## Update the theme details

The theme section comes from the modified draft Indigenous category
theme (December 2026). When the
final theme is ready, open `docs/index.html`, find the word `THEME`, and check
every number below it. Then follow the `DRAFT NOTICE` comment to remove the yellow
notice, and remove the other uses of the word "draft".

The video picture links to YouTube. To change the video, replace the
`https://youtu.be/...` address in `docs/index.html`.

## Change a picture

Upload a new picture to `docs/images/`, then change the file name after `src=`
in `docs/index.html`. Also update the `alt` text, which describes the picture for
people who cannot see it. Pictures about 1600 pixels wide and under 300 KB load
quickly on phones.

## Add logos

1. Upload the logo files into a folder `docs/images/`.
2. In `docs/index.html`, find the words `LOGO AREA` near the top.
3. Follow the example written there. File names must match exactly, including
   capital letters.

Until you add logos, that space stays hidden from visitors.

## Change the colours

The colours are listed at the top of `docs/styles.css`. Keep text easy to read
against its background.

## Keep private information out

Anyone can see this repository. Never upload participant names, CNICs, phone
numbers or email addresses, or registration spreadsheets. Deleting a file later
does not remove it from the repository's history. `.gitignore` does not protect
files uploaded through the GitHub website, so check before you upload.
