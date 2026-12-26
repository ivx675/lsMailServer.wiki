
> [!IMPORTANT]
> **🚧 Coming Soon**
>
> This feature is currently under development and is not yet available in lsMailServer.
# Command-Line Message Validator

lsMailServer supports external command-line applications for validating incoming email messages before accepting them.

This feature allows administrators to integrate antivirus scanners, spam filters, or custom validation programs without modifying lsMailServer.

The external application receives the email message as a temporary `.eml` file, along with optional SMTP connection information. It examines the message and returns an exit code indicating whether the message should be accepted or rejected.

## Configuration

Open the lsMailServer web administration interface and locate the **External Message Validator** setting.

Enter the command line used to execute the validator, including any required arguments.

Leave the setting empty to disable external message validation.

### Command-Line Arguments

The following placeholders are supported:

| Placeholder | Description |
|---|---|
| `{file}` | Full path to the temporary `.eml` message file. |
| `{from}` | SMTP envelope sender address (`MAIL FROM`). |
| `{to}` | Semicolon-separated list of SMTP envelope recipients (`RCPT TO`). |
| `{remoteIP}` | IP address of the connected SMTP client. |

Placeholders are replaced with their corresponding values when the validator is executed.

Example:

`"C:\Tools\MailValidator.exe" --file "{file}" --from "{from}" --to "{to}" --ip "{remoteIP}"`

The validator is executed once per message, regardless of the number of recipients.

## Validation Process

When an incoming message is received:

1. lsMailServer saves the message to a temporary `.eml` file.
2. The configured external application is executed.
3. The application examines the message and returns an exit code.
4. lsMailServer accepts or rejects the message based on the result.

The exit codes are interpreted as follows:

| Exit Code | Result |
|---|---|
| `0` | Message accepted. |
| Nonzero | Message rejected. |

If the external application cannot be executed or fails to complete within the internal timeout, the error is logged and the message is accepted.

The message file is provided with read-only sharing access. External validators should not attempt to modify it.

## Example: Microsoft Defender Antivirus (Windows)

Microsoft Defender Antivirus is included with Windows and can be used to scan incoming email messages for malware.

### 1. Enable Email Scanning

Microsoft Defender's email scanning functionality must be enabled to inspect MIME attachments inside `.eml` messages.

Open PowerShell as Administrator and execute:

`Set-MpPreference -DisableEmailScanning $false`

Verify the setting:

`Get-MpPreference | Select-Object DisableEmailScanning`

The expected value is `False`.

**Note:** This changes a system-wide Microsoft Defender setting.

### 2. Configure the Validator

Enter the following command in the **External Message Validator** setting:

`"C:\Program Files\Windows Defender\MpCmdRun.exe" -Scan -ScanType 3 -File "{file}" -DisableRemediation`

Arguments:

| Argument | Description |
|---|---|
| `-Scan` | Starts an antivirus scan. |
| `-ScanType 3` | Performs a custom scan. |
| `-File "{file}"` | Specifies the email message to scan. |
| `-DisableRemediation` | Requests detection without automatic remediation. |

Microsoft Defender can inspect MIME attachments inside `.eml` messages, including Base64-encoded attachments.

### 3. Test the Configuration

You can verify antivirus detection using the harmless EICAR antivirus test file.

Download the test files from the official EICAR website:

https://www.eicar.org/download-anti-malware-testfile/

Create an `.eml` message containing the EICAR test file as a MIME attachment and scan it using Microsoft Defender.

When detected, Defender reports a threat similar to:

`Virus:DOS/EICAR_Test_File`

The detection information identifies the attachment within the email message.

**Important:** Microsoft Defender's command-line behavior depends on its configuration. Verify that the scanner returns a nonzero exit code when malware is detected and does not unexpectedly quarantine message files before using it in production.

## Custom Validators

Administrators can develop their own validation applications using any programming language.

A custom validator should:

1. Read the message file specified by `{file}`.
2. Optionally examine the sender, recipients, and remote IP address.
3. Return exit code `0` if the message is acceptable.
4. Return a nonzero exit code if the message should be rejected.

Custom validators can implement additional checks such as:

- Antivirus scanning
- Spam detection
- Sender or recipient restrictions
- Attachment restrictions
- Organization-specific message policies

The validator does not need to implement SMTP or communicate directly with lsMailServer. It only needs to process the supplied information and return an appropriate exit code.

## Important Considerations

- **Performance:** Validation runs during SMTP message processing and may increase delivery latency.
- **Concurrency:** Multiple incoming messages may cause multiple validator processes to execute simultaneously.
- **Timeouts:** Validators should complete promptly to avoid delaying SMTP transactions.
- **Security:** Only configure trusted applications. External validators execute with the permissions of the lsMailServer process.
- **Error handling:** Scanner execution failures are logged, and messages are accepted when validation cannot be completed.
- **Message integrity:** Validators should treat message files as read-only.

External message validation is optional and disabled by default.b