All of these DNS records are public information, so archiving them here is unproblematic.


### quansight.com

|   Subdomain              |  Type  |   Value                       |    TTL     |    Priority     |                 Note              |
| ------------------------ | ------ | ----------------------------- | ---------- | --------------- | --------------------------------- |
|      *                   | CNAME  |  cname.vercel-dns.com         |    60      |     (none)      |  Managed by Vercel                |
|    (empty)               |   A    |   76.76.21.21                 |    60      |     (none)      |  Managed by Vercel                |
|    (empty)               |  CAA   |  0 issue "letsencrypt.org"    |    60      |     (none)      |  Managed by Vercel                |
|    (empty)               |  MX    |  aspmx.l.google.com           |   3600     |       1         |  [G-Suite Email Preset][1]        |
|    (empty)               |  MX    |  alt1.aspmx.l.google.com      |   3600     |       5         |  [G-Suite Email Preset][1]        |
|    (empty)               |  MX    |  alt2.aspmx.l.google.com      |   3600     |       5         |  [G-Suite Email Preset][1]        |
|    (empty)               |  MX    |  alt3.aspmx.l.google.com      |   3600     |       10        |  [G-Suite Email Preset][1]        |
|    (empty)               |  MX    |  alt4.aspmx.l.google.com      |   3600     |       10        |  [G-Suite Email Preset][1]        |
|    gh-mail               |  TXT   |      (1)                      |    60      |     (none)      |  [Greenhouse IT Instructions][2]  |
| mailo._domainkey.gh-mail |  TXT   |      (2)                      |    60      |     (none)      |  [Greenhouse IT Instructions][2]  |
|    gh-mail               |  MX    |  mxa.mailgun.org              |    60      |       10        |  [Greenhouse IT Instructions][2]  |
|    gh-mail               |  MX    |  mxb.mailgun.org              |    60      |       10        |  [Greenhouse IT Instructions][2]  |
|    email.gh-mail         | CNAME  |  mailgun.org                  |    60      |     (none)      |  [Greenhouse IT Instructions][2]  |


(1) v=spf1 include:mg-spf.greenhouse.io ~all  
(2) k=rsa; p={key hash, omitted for brevity -- easily regenerated from [Greenhouse instructions][2]}


### quansight.org

All of these entries are automatically managed by Vercel.

|  Subdomain    |  Type  |           Value               |    TTL     |    Priority     |
| ------------- | ------ | ----------------------------- | ---------- | --------------- |
|     *         | CNAME  |  cname.vercel-dns.com         |    60      |      (none)     |
|   (none)      |   A    |      76.76.21.21              |    60      |      (none)     |
|   (none)      |  CAA   |   0 issue "letsencrypt.org"   |    60      |      (none)     |


 [1]: https://vercel.com/docs/concepts/projects/custom-domains#dns-email-presets
 [2]: https://support.greenhouse.io/hc/en-us/articles/201111684-Email-domain-verification