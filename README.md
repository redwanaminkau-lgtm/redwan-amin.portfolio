# Redwan Amin — Classic academic portfolio

Restored cream-and-teal version with the circular portrait, sticky profile sidebar, serif headings, compact research cards, and academic timelines.

## Included

- Supplied portrait, name, affiliation, and contact links
- Complete seven-paragraph biography; expand “Read more about me” for the full text
- Six research directions and current M.S. thesis topic
- Three published research papers with DOI links, search, year sorting, and citation copying
- Conferences, fellowship, training, skills, education, experience, and leadership/service
- Responsive mobile section navigation and saved light/dark theme

No CV download, PDF, unpublished article records, or referee contact information is included.

## Files

- index.html — page structure and static content
- profile.js — personal and academic content
- style.css — classic academic styling
- script.js — content rendering and interactions
- assets/redwan-amin.jpg — cropped and optimized version of the supplied photograph
- .nojekyll — GitHub Pages support

Most academic updates can be made in profile.js. New publications must have a unique numeric id, year, `status: 'Published'`, topic, title, authors, journal, and DOI without the `https://doi.org/` prefix. Keep static content in index.html synchronized for visitors without JavaScript. No external fonts or libraries are required.

## Local preview

```sh
python3 -m http.server 3000 --bind 0.0.0.0
```

Open http://localhost:3000.

## Publish on GitHub Pages

1. Create a public repository named YOUR-USERNAME.github.io, replacing YOUR-USERNAME with your exact GitHub username.
2. Extract the ZIP and upload the contents of its inner folder to the repository root. Do not upload the ZIP itself or put index.html inside another folder. Include the assets folder.
3. Open Settings → Pages.
4. Choose Deploy from a branch → main → / (root), then save.
5. Wait for GitHub to display the public website address.

To replace an already published version, overwrite the corresponding files in the same repository and commit your changes. Relative asset paths support both a main personal website and a project website.

This site has not been publicly deployed or pushed to GitHub. Contact links open email or WhatsApp; there is no message-storage backend.
