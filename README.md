# NERC 2027 website

This repository holds the website for NERC 2027, the National
Engineering Robotics Contest, organized by the Department of Mechatronics
Engineering, NUST College of E&ME.

Once published, the site address will be <https://ceme-dmts.github.io/nerc27/>.

## What each file does

| File | Purpose |
| --- | --- |
| `docs/index.html` | The words and links on the page |
| `docs/faq.html` | The questions and answers page |
| `docs/styles.css` | The colours, sizes and layout |
| `docs/images/` | The pictures on the page |
| `docs/files/` | The theme document people can download |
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

The theme section comes from the draft Indigenous category
theme, v0.9 (December 2026). When the
final theme is ready, open `docs/index.html`, find the word `THEME`, and check
every number below it. Then follow the `DRAFT NOTICE` comment to remove the yellow
notice, and remove the other uses of the word "draft".

To change a video, replace its code in `docs/index.html`. In
`https://youtu.be/rYXFtXqWSGE` the code is `rYXFtXqWSGE`. Each code appears
twice: in the player and in the link below it.

## Change a picture

Upload a new picture to `docs/images/`, then change the file name after `src=`
in `docs/index.html`. Also update the `alt` text, which describes the picture for
people who cannot see it. Pictures about 1600 pixels wide and under 300 KB load
quickly on phones.

## Add contest photos

The photos on the page are all from NERC 2026, so they sit under
"NERC 2026 highlights" without a heading of their own.

1. Choose clear upright photos, about 720 × 900 pixels and under 200 KB each.
   Get permission from the people shown, and from parents for school students.
   Team and robot names are fine to show.
2. Upload them to `docs/images/`, with simple names such as `past-11.jpg`.
3. In `docs/index.html`, find `PHOTO GALLERY`, copy one `<figure>` block, and
   change the file name and the `alt` text, which describes the photo for people
   who cannot see it.

## Add or change questions and answers

Open `docs/faq.html`, copy one block from `<details>` to `</details>`, and change
the words. The theme document says FAQs on this website are part of the rules, so
publish only answers the organizers have agreed.

## Replace the theme document

Upload the new PDF to `docs/files/`. In `docs/index.html`, find
`Download the draft theme` and change the file name and size on that line.
Check first that the PDF does not mention the old, hacked website.

## Change or add logos

Logos are in `docs/images/`. Find the words `LOGO AREA` near the top of
`docs/index.html` and copy or change an image line. File names must match
exactly, including capital letters.

## Change the colours

The colours are listed at the top of `docs/styles.css`. Keep text easy to read
against its background.

After changing `docs/styles.css`, raise the number in `styles.css?v=4` in both
`docs/index.html` and `docs/faq.html`. Otherwise some visitors keep seeing the
old design for a while.

## Keep private information out

Anyone can see this repository. Never upload participant names, CNICs, phone
numbers or email addresses, or registration spreadsheets. Deleting a file later
does not remove it from the repository's history. `.gitignore` does not protect
files uploaded through the GitHub website, so check before you upload.
