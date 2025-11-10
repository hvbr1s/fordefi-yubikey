# Fordefi Backup Recovery with YubiKey

This guide explains how to recover private keys from a Fordefi `backup_snapshot.json` file using a YubiKey hardware token and the Fordefi recovery-tool.

## Overview

The recovery process uses:
- **YubiKey**: Hardware security token containing an RSA-2048 private key
- **Fordefi recovery-tool**: Binary that decrypts the backup snapshot
- **pkcs11_decrypt.sh**: Wrapper script that interfaces with the YubiKey
- **run_recovery.sh**: Main script that orchestrates the recovery process

## Prerequisites

### 1. Install Required Tools

```bash
brew install yubico-piv-tool
brew install opensc
brew install libp11
```

### 2. Required Files

Ensure you have these files in your working directory:
- `backup_snapshot.json` - Your Fordefi backup file
- `recovery-tool` - Fordefi's recovery binary
- `run_recovery.sh` - Main recovery script

## YubiKey Setup

### Generate RSA-2048 Key on YubiKey (One-time setup)

```bash
ykman piv keys generate --algorithm RSA2048 9d public.pem
```

This generates an RSA-2048 key pair in PIV slot 9D (Key Management) and exports the public key to `public.pem`.

**Important**: The public key in `public.pem` must match the public key used to encrypt the backup snapshot.

### Verify YubiKey Configuration

Check that your YubiKey is properly configured:

```bash
pkcs11-tool --module /opt/homebrew/lib/libykcs11.dylib --list-objects --pin YOUR_PIN
```

You should see:
- **Private Key Object**: RSA key in slot 9D with ID 03, labeled "Private key for Key Management"
- **Usage**: decrypt, sign
- **Type**: RSA 2048 bits

## Recovery Process

### Run the Recovery Command

Execute the recovery-tool with your YubiKey PIN:

```bash
./recovery-tool public-key-recover -d './run_recovery.sh YOUR_PIN' -p 'backup_snapshot.json' > private_keys.csv 2>&1
```

Replace `YOUR_PIN` with your actual YubiKey PIN (6-8 digits).

**Example:**
```bash
./recovery-tool public-key-recover -d './run_recovery.sh 123456' -p 'backup_snapshot.json' > private_keys.csv 2>&1
```

### Command Breakdown

- `./recovery-tool public-key-recover` - Run the Fordefi recovery tool in public-key mode
- `-d './run_recovery.sh YOUR_PIN'` - Specify the decrypt command (calls run_recovery.sh with your PIN)
- `-p 'backup_snapshot.json'` - Path to your backup snapshot file
- `> private_keys.csv` - Redirect output to CSV file
- `2>&1` - Capture both stdout and stderr to the CSV file

### How pkcs11_decrypt.sh Works

The `run_recovery.sh` script accepts your PIN as a command-line argument:

```bash
./run_recovery.sh <PIN>
```

**Security features:**
- PIN validation: Must be 6-8 digits
- Error handling: Clear error messages if PIN is missing or invalid
- No hardcoded credentials: PIN must be provided each time

**The script will:**
1. Validate the PIN format
2. Read encrypted data from stdin (provided by recovery-tool)
3. Call pkcs11-tool with your PIN to decrypt using the YubiKey
4. Output clean decrypted data to stdout (consumed by recovery-tool)

### What Happens During Recovery

1. **Recovery-tool** reads `backup_snapshot.json` and extracts encrypted device shares
2. For each encrypted share:
   - Recovery-tool pipes the encrypted data to `run_recovery.sh YOUR_PIN`
   - **run_recovery.sh** validates the PIN and interfaces with the YubiKey via PKCS11
   - YubiKey decrypts using its RSA private key (using the PIN you provided)
   - Decrypted session key is returned to recovery-tool
3. Recovery-tool uses the session keys to decrypt the master key shares
4. Master keys are reconstructed and output as private keys in CSV format

## Output

### Success

If successful, you'll see output similar to:

```text
=== PKCS11 Decrypt Started at Mon Nov 10 12:00:00 CET 2025 ===
Working Directory: /path/to/directory
User: username
Input size: 256 bytes
Using slot 0 with a present token (0x0)
Using decrypt algorithm RSA-PKCS-OAEP
mgf not set, defaulting to MGF1-SHA256
OAEP parameters: hashAlg=SHA256, mgf=MGF1-SHA256, source_type=1, source_ptr=0x0, source_len=0
Exit code from pkcs11-tool: 0
Output file size: 32 bytes
=== PKCS11 Decrypt Finished at Mon Nov 10 12:00:01 CET 2025 with exit code: 0 ===
[Multiple decrypt operations for each key...]

[Recovered private keys output to private_keys.csv]
```

The `private_keys.csv` file will contain your recovered private keys in CSV format.

## Troubleshooting

### Error: "CKR_DEVICE_ERROR"

- **Cause**: YubiKey communication error or incorrect PIN
- **Solution**:
  - Ensure YubiKey is properly inserted
  - Verify you're providing the correct PIN
  - Try unplugging and re-inserting the YubiKey
  - Check PIN tries remaining: `ykman piv info`

### Error: "crypto/aes: invalid key size"

- **Cause**: Decrypted data is corrupted (usually due to stdout/stderr mixing)
- **Solution**: This should be fixed in the current version of pkcs11_decrypt.sh. If you still see this, check that you're using the latest version of the scripts.

### Error: "Public key mismatch"

- **Cause**: The backup was encrypted with a different public key
- **Solution**: Ensure you're using the correct YubiKey that contains the matching private key for the public key used during backup encryption

### YubiKey Not Found

```bash
# List available PKCS11 slots
pkcs11-tool --module /opt/homebrew/lib/libykcs11.dylib --list-slots

# Check YubiKey PIV info
ykman piv info
```

## Security Notes

- **PIN Security**: The YubiKey PIN is passed as a command-line argument and is NOT hardcoded in the scripts
- **Hardware Security**: The private key never leaves the YubiKey hardware
- **On-Device Decryption**: All decryption happens entirely on the YubiKey
- **PIN Protection**: After 3 incorrect PIN attempts, the YubiKey will be locked
- **Best Practices**:
  - Use a strong, unique PIN (6-8 digits)
  - Never share your PIN or commit it to version control
  - Consider using a secure method to store/retrieve the PIN (e.g., password manager)
  - Change the default PIN if you're using a factory-default YubiKey

## Technical Details

### Encryption Parameters

- **Algorithm**: RSA-2048
- **Padding**: PKCS-OAEP
- **Hash**: SHA-256
- **MGF**: MGF1-SHA256

### PIV Slot Configuration

- **Slot**: 9D (Key Management)
- **PKCS11 ID**: 03
- **Key Type**: RSA 2048-bit
- **Usage**: Decrypt, Sign

## Files Reference

| File | Purpose |
|------|---------|
| `backup_snapshot.json` | Encrypted backup containing key shares |
| `recovery-tool` | Fordefi binary that orchestrates recovery |
| `run_recovery.sh` | Main script that runs the recovery process |
| `private_keys.csv` | Output file containing recovered keys |