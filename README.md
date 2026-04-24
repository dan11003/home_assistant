# Home Assistant

Docker-based Home Assistant installation managed via `docker-compose`.

## Structure

```
homeassistant/
├── docker-compose.yml          # Service definition
├── .gitignore
├── README.md
└── config/                     # Bind-mounted to /config inside the container
    ├── configuration.yaml
    ├── automations.yaml
    ├── scripts.yaml
    ├── scenes.yaml
    ├── secrets.yaml            # Gitignored — never committed
    ├── secrets.yaml.example    # Template for secrets.yaml
    ├── blueprints/
    └── themes/
```

Runtime files (`deps/`, `.storage/`, `*.db`, `*.log`, `.cache/`, `.cloud/`) live inside
`config/` but are gitignored — Home Assistant regenerates them automatically.

## Deployment

| Item | Value |
| --- | --- |
| Image | `homeassistant/home-assistant:stable` |
| Network | host |
| Config mount | `./config:/config` |
| Timezone | `Europe/Berlin` |
| Web UI | `http://<host-ip>:8123` |

## Usage

```bash
# Start
docker compose up -d

# Stop
docker compose down

# Logs
docker compose logs -f

# Restart
docker compose restart homeassistant
```

## Secrets

Copy `config/secrets.yaml.example` to `config/secrets.yaml` and fill in real values.
Reference them in `configuration.yaml` with `!secret key_name`.

`secrets.yaml` is gitignored and must never be committed.

## Access

- Local: `http://127.0.0.1:8123`
- LAN: `http://<host-ip>:8123`

Host IP may change if DHCP reassigns it. Consider a static lease on your router.
