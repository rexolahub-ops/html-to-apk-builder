# ToolNest Tools Hub

This folder contains the static browser-based tools for ToolNest.

## Deploy with GitHub Pages
1. Open repository Settings, then Pages.
2. Under Build and deployment, choose GitHub Actions as the source.
3. The workflow at .github/workflows/deploy-tools-hub.yml deploys this folder.
4. Expected site URL: https://rexolahub-ops.github.io/html-to-apk-builder/

## Tool paths
- html-viewer/
- html-to-apk/
- zip-to-apk/
- image-compressor/
- image-to-url/
- text-to-file/
- qr-generator/
- url-shortener/

## APK build handoff
The HTML-to-APK and ZIP-to-APK pages create latest_build.zip in the format expected by the existing workflow. Upload that file to builds/latest_build.zip, then manually run Actions -> Build HTML to APK. The current workflow uploads the APK as an Actions artifact; it does not automatically publish a public Release.

## Limitations
- HTML Viewer, Image Compressor, QR Generator and Text-to-File run in the browser.
- Image-to-URL currently creates an embedded Data URL only. Permanent image hosting requires a secure server-side upload API.
- URL Shortener requires the PHP API on the separate Main Website and CORS permission for this Pages origin.
- Never put a GitHub token in static files.
