```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Download FUASK KekeGo README.md</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #f1f5f9;
      color: #0f172a;
      margin: 0;
      padding: 24px;
    }
    .card {
      max-width: 720px;
      margin: 0 auto;
      background: #fff;
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 10px 25px rgba(15, 23, 42, 0.08);
    }
    h1 { margin: 0 0 8px; font-size: 22px; }
    p { color: #475569; margin: 0 0 16px; }
    button {
      background: #0b3d91;
      color: #fff;
      border: 0;
      border-radius: 10px;
      padding: 12px 18px;
      font-weight: 700;
      cursor: pointer;
    }
    button:hover { background: #072861; }
    pre {
      background: #0f172a;
      color: #e2e8f0;
      padding: 16px;
      border-radius: 12px;
      overflow-x: auto;
      font-size: 13px;
      line-height: 1.5;
      margin-top: 16px;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>FUASK KekeGo — README.md</h1>
    <p>Click below to download <strong>README.md</strong> directly to your device, then upload it to your <code>fuask-kekego</code> repository.</p>
    <button id="downloadBtn" type="button">Download README.md</button>
    <pre id="readmePreview"></pre>
  </div>

  <script>
    const readmeContent = `# FUASK KekeGo

Campus ride booking and dispatch web app for **Federal University of Applied Sciences, Kachia (FUASK)**, built as a single-file \`index.html\` site for **GitHub Pages**.

**Developer:** Charles Divine Musa

## Features

- **Student Ride Booking:** Book **Keke NAPEP** or **Campus Bike** rides across campus routes with fare estimates in Naira (₦).
- **Role Portals & Layouts:** Switch between **Student**, **Rider**, **Admin**, and **Split** views.
- **PIN Authentication & Persistence:** Email/phone + PIN accounts, quick-fill chips, and browser \`localStorage\` persistence.
- **Rider Route & Fare Controls:** Rider-only management for campus routes and fares.
- **Two-Phone SMS Approval Fallback:** \`sms:\` dispatch links, copyable SMS templates, and manual accept/decline logging for button/small phones.
- **Admin & Backup Tools:** Login-gated Admin view (default \`admin@fuask.edu.ng\` / PIN \`0000\`), CSV/JSON exports, backup restore, sample data, and reset options.

## GitHub Pages Deployment

1. Open your \`fuask-kekego\` repository on GitHub.
2. Select **Add file -> Upload files** and upload \`index.html\` and \`README.md\` to the repository root (\`main\` branch).
3. Select **Commit changes**.
4. Go to **Settings -> Pages**, choose **Deploy from a branch**, select **\`main\`** and **\`/ (root)\`**, and save.
5. Wait for the **Actions** build to finish, then open \`https://<your-username>.github.io/fuask-kekego/\`.

## Google Search Console Verification

1. Add a **URL prefix** property for your live \`github.io\` URL.
2. Download the HTML verification file, upload it to the repository root alongside \`index.html\`, and commit.
3. After Pages finishes rebuilding, select **Verify**, then inspect the homepage URL and request indexing.

## Notes & Limitations

- GitHub Pages hosts static files only; automated background SMS requires an external backend or SMS gateway.
- Data is stored locally in browser \`localStorage\`; export CSV or JSON backups before clearing browser storage.
`;

    document.getElementById('readmePreview').textContent = readmeContent;

    document.getElementById('downloadBtn').addEventListener('click', () => {
      const blob = new Blob([readmeContent], { type: 'text/markdown;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'README.md';
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    });
  </script>
</body>
</html>
```
