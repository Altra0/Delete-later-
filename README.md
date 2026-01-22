# Namecheap to Vercel Domain Transfer Guide

Complete guide and toolset for transferring your domain from Namecheap to Vercel, including DNS record preservation.

## Overview

This repository contains:
- Step-by-step instructions for domain transfer
- Python script to export DNS records from Namecheap
- DNS zone file conversion tool

## Prerequisites

- Active domain on Namecheap
- Vercel account
- Python 3.x installed
- Domain must not be within 60-day registration or previous transfer lock period

## Part 1: Prepare Domain for Transfer

### 1. Unlock Domain in Namecheap

1. Log into your Namecheap account
2. Go to **Domain List**
3. Click **Manage** next to your domain
4. Navigate to **Sharing & Transfer** (or **Registrar Lock**)
5. **Unlock the domain** if locked
6. **Disable privacy lock** to enable transfer

### 2. Get EPP Authorization Code

1. In the same section, click **Get EPP code**, **Auth Code**, or **Authorization Code**
2. Select a reason (e.g., "pricing") and confirm
3. The EPP code will be sent to your registrant/admin email
4. Check spam folder if you don't receive it within a few minutes
5. Save this code - you'll need it for Vercel

## Part 2: Export DNS Records from Namecheap

Namecheap doesn't provide a direct "export zone file" button. Follow these steps to fetch your DNS records:

### Step 1: Fetch DNS Records JSON

**Method 1: Via Browser**
1. Log into Namecheap
2. Go to **Domain List > Manage** for your domain
3. Open the **Advanced DNS** tab
4. Visit this URL (replace `YOURDOMAIN.com` with your actual domain):
   ```
   https://ap.www.namecheap.com/Domains/dns/GetAdvancedDnsInfo?domainName=YOURDOMAIN.com&fillTransferInfo=false
   ```
5. Save the JSON response to a file named `data.json`

**Method 2: Via curl**
```bash
curl "https://ap.www.namecheap.com/Domains/dns/GetAdvancedDnsInfo?domainName=YOURDOMAIN.com&fillTransferInfo=false" \
  -H "Cookie: YOUR_SESSION_COOKIE" \
  -o data.json
```

### Step 2: Convert to Zone File

Use the included Python script to convert the JSON to BIND zone file format:

```bash
python3 main.py data.json > zonefile.txt
```

**Options:**
- Default format: `python3 main.py data.json > zonefile.txt`
- Cloudflare format: `python3 main.py data.json --format cloudflare > zonefile.txt`

## Part 3: Transfer Domain to Vercel

### 1. Initiate Transfer in Vercel

1. Log into your Vercel account
2. Navigate to **Domains** section
3. Click **Transfer Domain** or **Add Domain**
4. Select **Transfer existing domain**
5. Enter your domain name

### 2. Enter EPP Code

1. Paste the EPP authorization code you received from Namecheap
2. Upload or paste your DNS zone file content (from `zonefile.txt`)
3. Review and confirm the transfer

### 3. Complete Transfer

- Transfer typically takes **5-7 days**
- You'll receive email notifications about transfer status
- Domain remains functional during transfer

### 4. Post-Transfer

1. Verify DNS records in Vercel's DNS settings
2. Update nameservers if needed
3. Test your domain to ensure no downtime
4. Update any DNS records that need adjustment

## DNS Record Script Usage

### Basic Usage

```bash
# Convert Namecheap JSON to zone file
python3 main.py data.json > zonefile.txt

# Output in Cloudflare format
python3 main.py data.json --format cloudflare > zonefile.txt
```

### Supported Record Types

The script supports the following DNS record types:
- A (IPv4 address)
- AAAA (IPv6 address)
- CNAME (Canonical name)
- MX (Mail exchange)
- TXT (Text records)
- NS (Nameserver)
- SRV (Service)
- CAA (Certification Authority Authorization)
- ALIAS (Alias records)
- URL Redirect

### Example Output

```
@       1800    IN      A       192.0.2.1
www     1800    IN      CNAME   example.com
@       1800    IN      MX      10 mail.example.com
@       1800    IN      TXT     "v=spf1 include:_spf.example.com ~all"
```

## Troubleshooting

### Domain Transfer Issues

**Error: Domain is locked**
- Go to Namecheap and unlock the domain in Sharing & Transfer settings

**Error: Domain recently registered/transferred**
- Wait until 60-day lock period expires
- Check domain creation date in WHOIS

**EPP code not received**
- Check spam/junk folder
- Verify registrant email address is correct
- Request code again from Namecheap

### DNS Export Issues

**Error: "JSON is in an unexpected format"**
- Verify you saved the complete JSON response
- Ensure you're logged into Namecheap when accessing the URL
- Try accessing via browser instead of curl

**Error: "No DNS records found in JSON"**
- Check if domain has any DNS records configured
- Verify the domain name in the URL is correct

**Script execution error**
- Ensure Python 3.x is installed: `python3 --version`
- Check JSON file is valid: `python3 -m json.tool data.json`

## Important Notes

- **Backup DNS records** before initiating transfer
- **Transfer takes 5-7 days** - plan accordingly
- Domain remains functional during transfer
- You can cancel transfer within the first 5 days if needed
- Ensure domain is unlocked and privacy is disabled
- Keep EPP code secure - treat it like a password

## Resources

- [Namecheap: What is an Auth/EPP code?](https://www.namecheap.com/support/knowledgebase/article.aspx/259/8/what-is-an-authepp-code/)
- [Namecheap: Transfer domain away](https://www.namecheap.com/support/knowledgebase/article.aspx/258/84/what-should-i-do-to-transfer-a-domain-from-namecheap/)
- [Vercel Domains Documentation](https://vercel.com/docs/concepts/projects/custom-domains)

## License

This project is provided as-is for educational and practical purposes.

## Credits

DNS export script based on [Namecheap DNS to zone file](https://gist.github.com/ashleykleynhans/69e4fb525d4f32d766313d3f9d22b688) by Ashley Kleynhans.
