# Secure Web Hosting on AWS: S3, CloudFront & WAF

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya/aws-secure-website-oac-waf?label=Release)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya/aws-secure-website-oac-waf)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya/aws-secure-website-oac-waf)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya/aws-secure-website-oac-waf)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya/aws-secure-website-oac-waf)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya/aws-secure-website-oac-waf)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya/aws-secure-website-oac-waf)](https://github.com/subhamay-bhattacharyya/aws-secure-website-oac-waf/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/5c33f0ba73bbfc669ffff84c6999f63e/raw/aws-secure-website-oac-waf.json)](https://gist.github.com/subhamay-bhattacharyya/5c33f0ba73bbfc669ffff84c6999f63e)

---

## Architecture

### Runtime Flow

```mermaid
flowchart LR
    visitor["Visitor browser"]
    dns["Route 53 alias<br/>secure-website.aws-projects.space"]
    cf["CloudFront distribution<br/>OAC, HTTPS only"]
    acm["ACM certificate<br/>us-east-1"]
    s3[("S3 website bucket<br/>versioned, private")]

    visitor --> dns
    dns -- "A / AAAA alias" --> cf
    acm -- "ViewerCertificate" --> cf
    cf -- "SigV4-signed GetObject" --> s3
```

1. The visitor resolves the site hostname, which the Route 53 alias record points at the CloudFront distribution.
2. CloudFront serves the request over HTTPS using the ACM certificate, and redirects HTTP to HTTPS.
3. On a cache miss, CloudFront fetches the object from the private S3 bucket. The bucket policy allows only this distribution.

### Deployment Stack

```mermaid
flowchart TB
    root["Root stack<br/>cloudformation/template.yaml"]

    subgraph nested["Nested stacks (templates in S3)"]
        b["WebsiteS3Bucket<br/>cfn-nested-aws-s3-bucket"]
        acm["AcmCertificate<br/>cfn-aws-nested-acm-dns"]
        cf["CloudFrontDistribution<br/>cfn-nested-aws-cloudfront-distribution"]
        r53["Route53Alias<br/>cfn-nested-aws-route53-alias-record"]
    end

    root --> b
    root --> acm
    root --> cf
    root --> r53
    b -- "S3BucketName" --> cf
    acm -- "CertificateArn" --> cf
    cf -- "DistributionDomainName" --> r53
```

The root stack creates the bucket, the certificate and the distribution. The distribution takes the bucket name and certificate ARN, and the alias record takes the distribution's domain name. The `AcmCertificate` stack runs with `CreateDnsRecord` set to `"false"`, so it creates only the certificate and its DNS validation records.

### Website (`website/`)

The site is a static, single-page "Foody Woody" restaurant landing page:

- Sections for Home, About, Services, Menu of the week, and Contact
- Responsive navigation with a mobile menu toggle
- Active navigation link that tracks the section in view
- Scroll-to-top button
- Light and dark theme toggle, saved in `localStorage`

The `website/` files are not uploaded by the root stack. They are copied to the bucket by the `deploy-website.yaml` workflow.

## CI/CD Pipeline

The pipeline is built on GitHub Actions and authenticates to AWS with OIDC (`id-token: write`), so no long-lived AWS keys are stored in the repository.

### Workflows

| Workflow | Trigger | What it does |
| -------- | ------- | ------------ |
| `ci.yaml` (CI Build Workflow) | Manual. Push and pull request triggers are commented out | Reads `cloudformation/stack-config.json`, deploys the stack through a reusable workflow in the `ci` environment, and on `main` generates the changelog and creates a release |
| `deploy-website.yaml` (Deploy website) | Manual, with an environment and AWS region input | Copies the site files to the website bucket and invalidates the CloudFront distribution |
| `setup-environments.yaml` | Manual | Creates the AWS environments used by the other workflows |
| `create-branch.yaml` | Issue assigned | Creates a `CFN-` prefixed feature branch for the issue |
| `claude.yaml`, `claude-code-review.yaml` | `@claude` mentions; pull requests | Responds to `@claude` mentions and reviews pull requests |

### CI Build and Release

1. **Load configuration.** The `load-config` job reads the stack name, template file, and parameter file from `cloudformation/stack-config.json`.
2. **Build and validate.** The `ci-build` job calls the shared `cfn-ci-build-reusable-wf` workflow with the stack configuration.
3. **Changelog (main only).** `generate-changelog` generates `CHANGELOG.md` and commits it.
4. **Release (main only).** `create-release` publishes a GitHub release after the build succeeds.

### Setup Notes

- The `ci` GitHub environment must trust the OIDC role and provide the `CFN_TEMPLATES_S3_BUCKET` variable.
- Commit messages must follow the Conventional Commits format (`feat:`, `fix:`, `BREAKING CHANGE:`) so that the changelog and release versions are generated correctly.

## Parameters (`cloudformation/template.yaml`)

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| `NestedStacksS3BucketName` | `subhamay-cfn-templates-bucket-270453428528-us-east-1` | S3 bucket that holds the nested templates |
| `ProjectName` | `proj-ztc` | Project prefix for the bucket. Lowercase letters, numbers, and hyphens; max 20 characters |
| `BucketBaseName` | `foody-woody` | Base name for the bucket. Lowercase letters, numbers, hyphens, and dots; max 20 characters |
| `Environment` | `devl` | Deployment environment label |
| `KmsKey` | `SB-KMS` | KMS key for bucket encryption. Accepts a key name, an `alias/` name, or a key ARN. Leave empty for no KMS encryption |
| `HostedZoneId` | `Z0019965XN60B1DQFBPF` | ID of the existing public Route 53 hosted zone that contains the domain |
| `DomainName` | `aws-projects.space` | Domain name of the hosted zone |
| `SubDomainName` | `secure-website` | Subdomain for the site. Leave empty to use the bare domain |
| `CiSuffix` | `""` | Optional suffix appended to the bucket name, used for CI deployments |

`EnableBucketKey` is hardcoded to `"false"` in the template. The CloudFront nested template accepts only `devl`, `test` and `prod` for `Environment`.

### Bucket Naming

The nested S3 template builds the bucket name from the parameters:

```text
{ProjectName}-{BucketBaseName}-{AccountId}-{Environment}-{Region}[-{CiSuffix}]
```

Example: `proj-ztc-foody-woody-123456789012-devl-us-east-1`. The exact pattern is set by the nested template, so confirm it against the deployed bucket name.

## Outputs (`cloudformation/template.yaml`)

| Output | Value |
| ------ | ----- |
| `NestedStackId` | ID of the S3 bucket nested stack |
| `S3BucketName` | Name of the S3 bucket |
| `S3BucketArn` | ARN of the S3 bucket |
| `CloudFrontDistributionId` | ID of the CloudFront distribution |
| `CloudFrontDomainName` | Domain name of the CloudFront distribution (`dXXXX.cloudfront.net`) |
| `AcmCertificateArn` | ARN of the ACM certificate for the site domain (us-east-1) |
| `AliasRecordFQDN` | Domain name of the Route 53 alias record |

The outputs have no `Export` values.

## Usage

### 1. Upload Nested Templates to S3

The root stack loads these templates from `NestedStacksS3BucketName`:

```text
cfn-nested-aws-s3-bucket/template.yaml
cfn-nested-aws-cloudfront-distribution/template.yaml
cfn-aws-nested-acm-dns/template.yaml
cfn-nested-aws-route53-alias-record/template.yaml
```

### 2. Deploy the Root Stack

Deploy in `us-east-1`. CloudFront only accepts ACM certificates from that region. The root stack has no IAM resources, so no `--capabilities` flag is needed.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name aws-secure-website-oac-waf-stack \
  --region us-east-1 \
  --parameter-overrides \
    ProjectName=proj-ztc \
    BucketBaseName=foody-woody \
    Environment=devl \
    KmsKey=SB-KMS \
    CiSuffix=""
```

### 3. Read the Outputs

```bash
aws cloudformation describe-stacks \
  --stack-name aws-secure-website-oac-waf-stack \
  --query 'Stacks[0].Outputs[?OutputKey==`CloudFrontDomainName`].OutputValue' \
  --output text
```

The site hostname resolves to CloudFront only when the alias record points at the distribution. The distribution must also accept the hostname as an alternate domain name, which requires the CloudFront nested template that accepts `AlternateDomainNames` and `AcmCertificateArn`.

## Best Practices Implemented

- Versioning enabled on the bucket (per the nested template's stated purpose)
- Public access blocked on the bucket
- KMS encryption with an optional S3 Bucket Key
- CloudFront reaches the bucket through Origin Access Control with SigV4 signing, so the bucket stays private
- HTTP redirects to HTTPS on the CloudFront default cache behavior
- ACM certificate with Certificate Transparency logging, validated by DNS, and a TLS 1.2 minimum when attached to CloudFront
- Bucket names scoped by project, account, environment, and region
- Outputs for cross-stack references

## Roadmap

- [x] AWS S3 website bucket
- [x] AWS CloudFront with Origin Access Control
- [x] AWS ACM certificate
- [x] AWS Route 53 alias record
- [ ] Website upload verified through the deploy workflow
- [ ] AWS WAF
- [ ] AWS CloudWatch
- [ ] AWS CloudTrail

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Credits

This project is an implementation of Lucy Wang's **Zero to Cloud - 5 AWS Cloud Projects to Become a Cloud Security Engineer** project, **[Secure Web Hosting on AWS: S3, CloudFront & WAF](https://learn.zerotocloud.co/courses/2888315/lectures/63446808)**.

---

## License

MIT
