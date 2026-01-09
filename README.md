# xfinder-agent

Agent minimal untuk menjalankan Xray Auto All Modes dari perangkat user (Termux).

## Instalasi (Termux)

```
pkg update -y
pkg install -y python git
cd xfinder-agent/cli
python -m venv .venv
./.venv/bin/pip install -r ../requirements.txt
./.venv/bin/python agent_client.py --server http://YOUR_SERVER:5000 --api-key YOUR_AGENT_KEY
```
