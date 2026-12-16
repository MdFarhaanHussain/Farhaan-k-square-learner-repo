# Day 3 field report: ClaimDesk's server, built from code

**Prepared for:** Ramesh's team, Meridian Mutual

## 1. Summary for Ramesh

I used Terraform to manage the infrastructure required to run ClaimDesk, including its EC2 server, security group, and S3 bucket.

The infrastructure was successfully destroyed and recreated from a fresh copy of the repository.

The Terraform rebuild took **1 minute and 3.092 seconds** (`real` time).

The application is configured to accept HTTP traffic on port 80 only from the public IP address configured in the security group.

The infrastructure can be recreated from code, but the claims stored in the server's database are not automatically restored.

The new application URL was generated successfully. Final verification through `GET /claims` is still pending.

## 2. What I did

### Job A: a home for claim documents

- **My Plan line:** `Plan: 1 to add, 0 to change, 0 to destroy.`
- **What I created:** An Amazon S3 bucket using Terraform, with a generated bucket name beginning with `claimdesk-documents-`.
- **Why it matters to Meridian:** S3 provides a separate storage location for claim documents instead of relying only on the application server's local storage. This makes it possible to manage documents independently of the server.

### Job B: somebody left the door open

- **What I did:** Manually added an HTTP ingress rule allowing traffic from `0.0.0.0/0` through port 80 in the AWS security group.
- **What Terraform showed me:** `terraform plan` detected that the actual AWS security group configuration differed from the Terraform configuration. It identified the manually added public ingress rule as a change to be reverted.
- **What I did next:** Ran `terraform apply` to restore the security group to the configuration defined in code.
- **What I would ask before closing the door at a real client:** Who needs access to ClaimDesk? Should access be limited to office networks, a VPN, or specifically authorized users? I would confirm these requirements before changing firewall rules.

### Job C: the handover test

- **How long the rebuild took:** `1m 3.092s` (`real` time), measured using `time terraform apply`.
- **Terraform result:** `Apply complete! Resources: 3 added, 0 changed, 0 destroyed.`
- **What came back:**
  - The EC2 application server.
  - The security group controlling network access.
  - The S3 bucket for claim documents.
  - The ClaimDesk application and PostgreSQL database, configured through the EC2 startup script.
- **What did not come back:**
  - The claim data stored in the previous server's PostgreSQL database.
  - Any documents or other data that existed only on resources that were destroyed.
- **New application URL:** `http://15.135.72.85/docs`
- **Verification:** Open the application after startup and execute `GET /claims` in Swagger. Expected response: `[]`. This final check is pending confirmation.

The important lesson is that infrastructure code can recreate servers and services, but it is not a backup of the data stored inside them.

## 3. One risk I see

One major risk is storing claims in a PostgreSQL database running inside the EC2 application server.

If the EC2 instance is destroyed or replaced, the database and its locally stored claim records can be lost.

For Meridian Mutual, losing claim records could affect customer service, claim processing, and business operations.

I would first check where the database stores its data, whether persistent storage is configured, and whether automated backups are available.

A better production approach would be to use a managed database such as Amazon RDS with automated backups and recovery procedures. Claim documents should be stored separately in S3, with appropriate backup and access controls.

## 4. How I used AI

- **The most useful question I asked:** What comes back when infrastructure is rebuilt from code, and what does not? I learned that Terraform recreates infrastructure, but it does not automatically restore application data that was lost when the original server was destroyed.
- **One thing the AI told me that I checked in my own terminal:** The AI explained that a fresh Terraform project should plan to create three resources. I checked this using `terraform plan` and got `Plan: 3 to add, 0 to change, 0 to destroy.` I also checked the final apply output and confirmed that all three resources were created.

## 5. One problem I hit

While preparing to push my Day 3 Terraform files to my GitHub fork, I encountered a Git detached HEAD state.

When I tried switching to the `main` branch, Git warned that the untracked `storage.tf` file would be overwritten.

I used `git stash push -u` to preserve both the modified and untracked files. After switching to my fork's `main` branch, `git stash pop` restored the tracked modification but could not restore `storage.tf` because a file with that name already existed.

I checked the stash using `git stash list` and `git stash show -u --name-only` and confirmed that both files were preserved.

This taught me how Git handles detached HEAD states, untracked files, and stashes.

