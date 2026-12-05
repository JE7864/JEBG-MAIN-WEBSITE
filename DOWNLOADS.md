# JEBG Downloads Centre

GitHub Pages serves docs/downloads.html. The catalogue is docs/data/downloads.json.

## Add a download
Edit the JSON array and add an entry for each actual published file. Example (replace values and URL before enabling):

```json
[
  {
    "enabled": false,
    "product": "JEBG product name",
    "title": "Installer or document title",
    "description": "Brief explanation of this file.",
    "category": "installers",
    "version": "",
    "operatingSystem": "",
    "fileSize": "",
    "releaseDate": "",
    "downloadUrl": "",
    "releaseNotesUrl": "",
    "sha256": ""
  }
]
```

Categories: installers, brochures, documentation, resources.
Only entries with enabled set to true, a title, a recognised category and a valid URL are shown. Optional empty metadata is omitted. No downloads are configured initially.

## Installers
1. Open the appropriate product repository on GitHub.
2. Open Releases and create a release with a version tag.
3. Upload the installer as a release asset and publish the release.
4. Copy the asset download link into downloadUrl. Ensure it is publicly accessible if this is a public download.
5. Add the actual version, OS, file size, release date (YYYY-MM-DD), optional release notes URL and optional 64-character SHA-256.
6. Set enabled to true and commit the catalogue.

## PDFs and smaller resources
Upload the file under docs/files/ using a filename without spaces, then use ./files/filename.pdf as downloadUrl. Public HTTPS document links are also supported. For a Google Drive file, visitors need permission to view/download it.

## Publish an update
Publish a new versioned release asset, update its catalogue entry and commit. GitHub Pages deploys the changes. Open /downloads.html, check search/category filters, and test each link as a signed-out visitor.

Everything published here is accessible to website visitors. Customer-specific files should be distributed through an appropriately restricted service.
