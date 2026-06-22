# ⚡ EVEZ Firmament

**Infrastructure-as-code for the EVEZ mesh.**

## Contents
- `terraform/` — VPC, instances, security, DNS
- `systemd/` — Service units + firmament.target
- `scripts/` — start.sh, status.sh

## Usage
```bash
cd terraform && make init && make apply
sudo cp systemd/* /etc/systemd/system/ && sudo systemctl daemon-reload
sudo systemctl start evez-firmament.target
scripts/status.sh
```

## License
MIT
