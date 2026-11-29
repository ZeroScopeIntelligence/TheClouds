# AWS Transfer Family: Generate and Register SSH Keys

## Purpose

This guide follows the AWS documentation for creating an SSH key pair on macOS, Linux, or Unix and registering the **public key** for an AWS Transfer Family service-managed user.

**Important distinction:** This is the SSH-key workflow for AWS Transfer Family file-transfer users. It is not the same setup as connecting to a Linux EC2 instance. For EC2 administration, use [Lab 01: Secure SSH access to a Linux VM](./LAB-01-secure-ssh-access.md).

## What you will learn

- Understand the difference between a public key and a private key.
- Generate an SSH key pair with OpenSSH.
- Keep the private key protected on your own device.
- Identify where an authorized administrator registers the public key in AWS Transfer Family.

## Prerequisites

- An authorized AWS account and an existing AWS Transfer Family server.
- A service-managed user on that server, or permission from the account administrator to configure one.
- A terminal with OpenSSH installed.
- Permission to make changes to the selected Transfer Family server and user.

Do not create a Transfer Family server just to follow this key-registration walkthrough. Review current AWS pricing first; the service can incur ongoing charges.

## Step 1: Generate a key pair

In a terminal on macOS, Linux, or Unix, run:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/aws-transfer-lab -C "aws-transfer-lab"
```

When prompted, set a passphrase to help protect the private key. Keep the passphrase private.

The command creates two files:

| File | Purpose |
|---|---|
| `aws-transfer-lab` | Private key. Keep it secret and on your device. |
| `aws-transfer-lab.pub` | Public key. This is the key you provide to the AWS Transfer Family user. |

AWS Transfer Family documentation also lists RSA and ECDSA key formats. Use a key type supported by the service and your organization's requirements.

## Step 2: Protect the private key

On macOS or Linux, restrict access to the private key:

```bash
chmod 600 ~/.ssh/aws-transfer-lab
```

Never upload the private key to GitHub, paste it into chat, or share it with another person. Only the public key ending in `.pub` should be registered with the service.

## Step 3: Register the public key

An authorized AWS administrator can:

1. Open the AWS Transfer Family console.
2. Select **Servers**, then choose the intended server.
3. Select the service-managed user that should authenticate with this key.
4. Find the **SSH public keys** section and choose **Add SSH public key**.
5. Copy the contents of `aws-transfer-lab.pub` and paste that public key into the field.
6. Add the key and verify that it appears in the user's SSH public-key list.

Do not paste the private key file contents into the console.

## Step 4: Verify and document

- Confirm the public key is associated with the intended service-managed user.
- Record the server and user identifiers in your private lab notes, not in a public repository if they expose account details.
- Do not record the private key or passphrase.
- Follow your administrator's approved client instructions for connecting to the Transfer Family endpoint.

## Cleanup and key management

- Remove the public key from the Transfer Family user when the lab access is no longer needed.
- If the private key was created only for this exercise and is no longer needed, remove it securely from your device.
- Never remove keys used by another application, account, or environment.
- Review AWS billing and confirm that any lab resources you were authorized to create have been removed. Deleting a key does not delete or stop a Transfer Family server.

## Official AWS reference

[Creating SSH keys on macOS, Linux, or Unix — AWS Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/macOS-linux-unix-ssh.html)
