# Paradox IP150 – Arm Alarm via PHP

PHP script that logs in to a **Paradox IP150** module and arms the alarm. Can be triggered from **Alexa** or **Google Home** via webhooks (e.g. IFTTT).

## Setup

Requires PHP with cURL. Edit the config at the top of `paradox.php`:

```php
$passw  = 'your-ip150-password'; // IP150 password
$user   = '0000';                // user PIN
$domain = 'http://192.168.1.2/'; // IP150 address
```

Put the script on a web server and call it:

```bash
curl http://your-server/paradox.php
```

## Notes

- Anyone who can reach the URL can arm the alarm – protect it.
- The IP150 allows only one session; log out of other apps if login fails.
- Calls are logged to `paradox.log`.
