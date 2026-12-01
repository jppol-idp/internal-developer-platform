---
title: Sending email from an application
nav_order: 30
parent: How to...
domain: public
layout: last-reviewed
last_reviewed_on: 2026-12-01
review_in: 6 months
---
# Sending email from an application
{: .no_toc }

Applications on IDP can send email through Amazon Simple Email Service (SES), from an address on your own domain, for example `noreply@webshop.jppol.dk`.

Your application sends through the SES API with the AWS SDK. It authenticates with the IAM role of its Kubernetes service account (IAM Roles for Service Accounts, IRSA), so there is no password to store or rotate.

As a rule, IDP does not support sending through SMTP. SES SMTP needs a static username and password tied to an IAM user, and IDP does not hand those out to applications. If your application can only send through SMTP, talk to the IDP team before you start.

---

## Table of contents
{: .no_toc }

- TOC
{:toc}

---

## How the work is split

| Who | What |
|-----|------|
| IDP team | Sets up your domain in SES in the cluster's AWS account, including DKIM signing and a bounce domain with SPF, and verifies it. |
| Your team | Gives your application's IAM role permission to send from the domain, and sends email from your code. |

The examples on this page use a fictional customer, Webshop. Webshop runs the service `orders` with idp-advanced in the namespace `webshop-test` on the cluster `idp-shared-test`, and wants to send from `noreply@staging.webshop.jppol.dk`.

## Step 1: Ask the IDP team to set up your domain

Write to the IDP team in your team's onboarding channel on Slack and include:

- the domain you want to send from, for example `staging.webshop.jppol.dk`
- the cluster your application runs on, for example `idp-shared-test`
- the sender address, for example `noreply@staging.webshop.jppol.dk`

The domain must be a DNS zone in the cluster's AWS account, because the IDP team adds the SES records to that zone. See [DNS records and custom domains](./dns-records) for which zones each cluster has.

A common setup is a `staging.` subdomain on the test cluster and the main domain on the production cluster, for example `staging.webshop.jppol.dk` on `idp-shared-test` and `webshop.jppol.dk` on `idp-shared-prod`. Each domain is set up in one cluster's account only.

When the domain is verified, the IDP team sends you its SES identity ARN. It looks like this:

```
arn:aws:ses:eu-west-1:111122223333:identity/staging.webshop.jppol.dk
```

`111122223333` is the cluster's AWS account ID.

## Step 2: Give your application permission to send

Add a statement to the IRSA role that idp-advanced creates for your service, with `serviceAccount.irsa.iamPolicyStatements` in the service's values file:

```yaml
# apps/webshop-test/orders/app/values.yaml
serviceAccount:
  create: true
  irsa:
    enabled: true
    iamPolicyStatements:
      - Effect: Allow
        Action:
          - ses:SendEmail
          - ses:SendRawEmail
        Resource:
          - arn:aws:ses:eu-west-1:111122223333:identity/staging.webshop.jppol.dk
        Condition:
          StringEquals:
            ses:FromAddress: noreply@staging.webshop.jppol.dk
```

- Use the ARN the IDP team sent you as `Resource`.
- The `ses:FromAddress` condition limits the role to one sender address. Leave out the `Condition` block if the service needs to send from several addresses on the domain.
- If `iamPolicyStatements` already has statements, for example for an S3 bucket, add this one to the same list. Helm replaces lists instead of merging them, so a second `iamPolicyStatements` list in another values file overwrites the first.

If you deploy with your own Helm chart instead of idp-advanced, add the same statement to the IAM role your chart creates for the service account.

## Step 3: Send email from your code

The AWS SDK picks up the IRSA credentials automatically. Use the SES v2 client in the region `eu-west-1`. Example in Python with boto3:

```python
import boto3

ses = boto3.client("sesv2", region_name="eu-west-1")

ses.send_email(
    FromEmailAddress="noreply@staging.webshop.jppol.dk",
    Destination={"ToAddresses": ["someone@jppol.dk"]},
    Content={
        "Simple": {
            "Subject": {"Data": "Your order has shipped"},
            "Body": {"Text": {"Data": "Order 1234 is on its way."}},
        }
    },
)
```

The SDKs for other languages have the same operation, `SendEmail`, on their SES v2 client.

To test without sending to a real mailbox, send to `success@simulator.amazonses.com`. SES accepts the email and does not deliver it anywhere.

## Limits

- The sending quota belongs to the AWS account, so every team on the cluster shares it: 50,000 emails per 24 hours and 14 emails per second. Ask the IDP team if you expect to send more.
- This setup is for sending only. SES does not receive email for your domain.

## Troubleshooting

`AccessDeniedException: ... is not authorized to perform 'ses:SendEmail' on resource ...`
: Check that the pod runs with the service account idp-advanced creates, that the statement from step 2 is deployed, and that `FromEmailAddress` matches `ses:FromAddress` exactly.

`MessageRejected: Email address is not verified`
: The domain in `FromEmailAddress` is not set up in SES in this cluster's account. Check that you send from the domain the IDP team set up for this cluster, and that you use the region `eu-west-1`.

If none of this helps, contact the IDP team in your team's onboarding channel on Slack.
