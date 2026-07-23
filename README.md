# Static Website Deployment

Hosted a responsive static website on AWS S3 with CloudFront for fast and secure content delivery.

> Originally built as hands-on work through a Google Cloud codelab; this repo
> turns that exercise into a standalone, runnable project.

## Tech Stack
- AWS S3
- CloudFront
- Route 53
- HTML
- CSS
- JavaScript

## Architecture

```mermaid
graph LR
  A[Route 53 DNS] --> B[CloudFront CDN]
  B --> C[S3 Static Bucket]
```

## What it does
A responsive static site (HTML/CSS/vanilla JS) with a build-free structure ready to sync straight to an S3 bucket.

## Running locally

```bash
git clone https://github.com/jaswanthk993/static-website-deployment.git
cd static-website-deployment
Just open index.html, or serve locally:
python -m http.server 8000
```

## Production deployment note
Deployed via S3 static website hosting behind CloudFront, with Route 53 for the custom domain.

## License
MIT — see [LICENSE](LICENSE).
