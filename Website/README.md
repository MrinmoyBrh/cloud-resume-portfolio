# Serverless Secure Cloud Portfolio

A high-performance, secure, and globally distributed portfolio website hosted on AWS using serverless primitives.

## 🏗️ Architecture

- **Storage:** AWS S3 (Completely private, blocking all public direct access).
- **CDN:** AWS CloudFront (Caches content globally at edge locations for sub-millisecond delivery).
- **Security:** Origin Access Control (OAC) enforcing the Principle of Least Privilege, alongside forced HTTP-to-HTTPS redirection.

## 🚀 Key Takeaways & Learned Concepts

- **Least Privilege Security:** Configured IAM bucket policies so that the storage layer is 100% private and only trusts the CDN via cryptographic service principals.
- **Edge Caching & Latency:** Understood how CDNs decrease latency by caching assets close to the end-user.
- **Cloud Debugging:** Diagnosed and resolved standard `AccessDenied` XML errors by configuring Default Root Objects (`index.html`) and verifying resource-based policies.
