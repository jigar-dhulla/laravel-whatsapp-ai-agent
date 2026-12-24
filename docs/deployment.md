# Running in production

This package needs three long-running processes:

| Process | Command | What it does |
|---|---|---|
| wacli sync | `wacli sync --follow --refresh-contacts --refresh-groups` | Syncs WhatsApp messages into the local database |
| Listener | `php artisan wa:listen` | Routes new messages to your agents |
| Queue worker | `php artisan queue:work` | Runs agents and sends replies |

All three must stay running. If any one stops, replies stop: without sync
there are no new messages, without the listener nothing is routed, and
without the queue worker agents never run.

Use a real queue driver (`database`, `redis`, …) in production. The `sync`
driver runs jobs inside the listener process and blocks it, so it is only
suitable for local testing.

The examples below use `/var/www/your-app` as the app path and `www-data`
as the user — change both to match your server. The user running these
processes needs read/write access to the wacli store and database paths
configured in your `.env` (`WA_WACLI_STORE`, `WA_WACLI_DATABASE`).

## Supervisor

Create `/etc/supervisor/conf.d/whatsapp-agent.conf`:

```ini
[group:whatsapp-agent]
programs=wacli-sync,wa-listen,wa-queue

[program:wacli-sync]
command=wacli sync --follow --refresh-contacts --refresh-groups
directory=/var/www/your-app
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/your-app/storage/logs/wacli-sync.log

[program:wa-listen]
command=php /var/www/your-app/artisan wa:listen
directory=/var/www/your-app
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/your-app/storage/logs/wa-listen.log

[program:wa-queue]
command=php /var/www/your-app/artisan queue:work --tries=3 --timeout=120
directory=/var/www/your-app
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/your-app/storage/logs/wa-queue.log
stopwaitsecs=130
```

Then load and start it:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start whatsapp-agent:*
sudo supervisorctl status
```

## systemd

Create one unit per process in `/etc/systemd/system/`.

`wacli-sync.service`:

```ini
[Unit]
Description=wacli WhatsApp sync
After=network-online.target
Wants=network-online.target

[Service]
User=www-data
WorkingDirectory=/var/www/your-app
ExecStart=/usr/local/bin/wacli sync --follow --refresh-contacts --refresh-groups
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`wa-listen.service`:

```ini
[Unit]
Description=WhatsApp agent listener
After=network-online.target wacli-sync.service
Wants=network-online.target

[Service]
User=www-data
WorkingDirectory=/var/www/your-app
ExecStart=/usr/bin/php /var/www/your-app/artisan wa:listen
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`wa-queue.service`:

```ini
[Unit]
Description=WhatsApp agent queue worker
After=network-online.target
Wants=network-online.target

[Service]
User=www-data
WorkingDirectory=/var/www/your-app
ExecStart=/usr/bin/php /var/www/your-app/artisan queue:work --tries=3 --timeout=120
Restart=always
RestartSec=5
TimeoutStopSec=130

[Install]
WantedBy=multi-user.target
```

Enable and start all three:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wacli-sync wa-listen wa-queue
systemctl status wacli-sync wa-listen wa-queue
```

Adjust the `wacli` and `php` paths (`which wacli`, `which php`) if yours
differ.

## Restarting on deploy

After deploying new code, restart the listener and the queue worker so
they pick up the changes. The wacli sync process does not run your app
code and can keep running.

Supervisor:

```bash
php artisan queue:restart
sudo supervisorctl restart whatsapp-agent:wa-listen
```

systemd:

```bash
php artisan queue:restart
sudo systemctl restart wa-listen
```

`queue:restart` lets the worker finish its current job before restarting.

## Logs

- Supervisor: the `stdout_logfile` paths above, e.g.
  `storage/logs/wa-listen.log`. Tail them with
  `sudo supervisorctl tail -f whatsapp-agent:wa-listen`.
- systemd: the journal —
  `journalctl -u wa-listen -f` (same for `wacli-sync` and `wa-queue`).
- Laravel's own log (`storage/logs/laravel.log`) still records agent and
  job errors.

If replies stop, first check all three processes are running, then run
`php artisan wa:status` to confirm wacli is authenticated and connected.
