# Cedar & Ash — Static Website (AWS Hosting Project)

A static informational website deployed on AWS using a security-focused,
highly available architecture: S3 (private storage) → CloudFront (CDN + HTTPS)
→ [Route 53, if used].

## Live site
https://[your-cloudfront-url].cloudfront.net

## Architecture
- **S3** — stores the static site files (HTML/CSS/JS), fully private with
  Block Public Access enabled.
- **CloudFront** — global CDN that serves the site over HTTPS and is the
  only entity permitted to read from the S3 bucket, via Origin Access
  Control (OAC).
- **[ACM]** — issues the free TLS certificate (if using a custom domain).
- **[Route 53]** — DNS routing for the custom domain (if used).

## Why this architecture
- **High availability**: S3 is multi-AZ by design; CloudFront's global edge
  network removes any single point of failure.
- **Security**: the S3 bucket has zero public access. All traffic is
  HTTPS-only, enforced at the CloudFront layer.
- **Cost-effectiveness**: no servers to run or patch; pay only for storage
  and data transfer, both minimal for a low-traffic informational site.

## Local development
Just open `index.html` in a browser — no build step required.

## Deployment
Files are uploaded to the S3 bucket, and CloudFront serves the cached
result globally. See `.github/workflows/deploy.yml` for automated deployment
(if you set up the optional CI/CD step below).  