# KCKPS Responsible AI Toolkit

Self-paced training for Kansas City Kansas Public Schools staff on using district-approved AI tools safely: in the right account, without entering student or staff information, and in line with Board Policy IIBE.

**Live site:** `https://<organization>.github.io/<repository>/` *(fill in after publishing)*

## What's in this repository

| File | Page |
| --- | --- |
| `index.html` | Homepage. Share this link with staff. |
| `account-check.html` | AI account check: confirm you're in the district account for each approved tool |
| `anonymizing-lab.html` | Anonymizing lab: practice removing student and staff information before using AI |
| `policy-explained.html` | Board Policy IIBE, explained, with a self-check quiz |

All four files must stay in the same folder with these names. The pages link to each other by file name, so renaming a file breaks the links to it.

## Publishing with GitHub Pages

1. Upload all four HTML files and this README to the root of the repository's `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`. Save.
4. After a minute or two, GitHub shows the site's address. Add it to the top of this README.

Use a repository owned by the district's GitHub organization, not a personal account, so the site stays under district control.

## Requirements

- Static hosting only. No server code, database, or build step.
- Each page is a single HTML file with its styles, scripts, and images (district logo and redacted screenshots) built in.
- The only outside resource the pages load is the Lato font from Google Fonts. If it's blocked, the pages fall back to the device's system font and still work.
- Links to outside sites (Google Drive, Google Forms, the board policy site, kckschools.org, the TIS ticket system, and federal and state agency pages) open in a new tab.

## Data and privacy

- The pages collect no information and send nothing anywhere.
- Two small conveniences are saved in the viewer's own browser (localStorage): which practice scenarios they finished, and the role they chose in the policy guide. This data never leaves the device.
- All names and numbers in the practice scenarios are fictional. Names, email addresses, and photos in the screenshots are blurred.
- A public repository makes the site public. The toolkit contains no student or staff information, but confirm with TIS that a public site is acceptable.

## Direct links

Add these to the end of a page's address to open a specific part, for use in emails or other pages.

| Page | Add to the address |
| --- | --- |
| Account check, by tool | `#chatgpt`, `#gemini`, `#notebooklm`, `#claude`, `#goalbook`, `#canva`, `#adobe`, `#other` |
| Policy explainer, by section | `#why`, `#tools`, `#privacy`, `#integrity`, `#never`, `#after`, `#related` |
| Policy explainer, quiz | `#quiz` |
| Anonymizing lab, by scenario | `#iep`, `#behavior`, `#data`, `#attendance`, `#frontoffice`, `#progress`, `#transport`, `#allergy`, `#eval`, `#hidden` |

Example: `account-check.html#canva`

## Testing after publishing

1. Open the site's homepage in a private or incognito window.
2. Click into each of the three tools from the homepage.
3. Try a direct link, such as **Canva** under "Check a specific tool."
4. Repeat on a phone.

## Updating

When district AI documents change, the toolkit owner prepares updated files following the KCKPS AI Toolkit: Update Checklist.

1. Upload the new files over the old ones with the same file names, and commit.
2. GitHub Pages republishes automatically within a few minutes. The site address doesn't change.
3. Record the change in the Update Checklist's change log.

## Contact

Toolkit owner: ____________________
