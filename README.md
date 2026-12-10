# codomax-aws-s3-portfolio

- **Intern:** Sujal Pandey (`CDS/INT/2026/26110569`) — Codomax Digital Solutions (AWS Cloud & DevOps Track)
- **S3 Bucket & Storage Classes:** Created a dedicated S3 bucket in `ap-south-1` using **S3 Standard** for low-latency static asset delivery, understanding lifecycle transitions to Standard-IA and Glacier.
- **Access Control:** Disabled *Block All Public Access* and configured a least-privilege public-read **Bucket Policy** (`s3:GetObject` on `arn:aws:s3:::BUCKET/*`) while keeping write/delete permissions restricted.
- **Static Website Hosting:** Enabled S3 Static Website Hosting with `index.html` as the root document and deployed a live cloud portfolio website.
