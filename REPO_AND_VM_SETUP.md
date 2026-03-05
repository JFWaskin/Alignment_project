# VM + Repository Operating Guide (`vmi1`)

This guide gives you a **complete operational baseline** for your Google VM and the ongoing alignment project workflow.

---

## 1) What this VM command tells us

You provided this access command:

```bash
gcloud compute ssh \
  --zone "us-central1-a" \
  "instance-template-20260214-20260214-052559" \
  --project "project-8d3573cc-15ac-4a98-acb"
```

From that, we can infer:
- **Cloud provider:** Google Compute Engine (GCE)
- **Project ID:** `project-8d3573cc-15ac-4a98-acb`
- **Zone:** `us-central1-a`
- **Target VM name:** `instance-template-20260214-20260214-052559`
- **Access method:** OS Login / SSH managed through `gcloud`

---

## 2) One-time local setup (your laptop or admin machine)

Run these commands before first VM access:

```bash
# Authenticate and select project
gcloud auth login
gcloud config set project project-8d3573cc-15ac-4a98-acb

# Optional but recommended: confirm active account + project
gcloud config list
```

If the VM command fails, verify the instance exists:

```bash
gcloud compute instances list --zones us-central1-a
```

---

## 3) Connect to the VM

```bash
gcloud compute ssh \
  --zone "us-central1-a" \
  "instance-template-20260214-20260214-052559" \
  --project "project-8d3573cc-15ac-4a98-acb"
```

---

## 4) Initialize and push your `vmi1` GitHub repository

Use this exact sequence if starting fresh:

```bash
echo "# vmi1" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:JFWaskin/vmi1.git
git push -u origin main
```

If you already initialized once, use normal updates instead:

```bash
git add .
git commit -m "update"
git push
```

---

## 5) VM health + environment checks (run after SSH)

```bash
# Basic machine identity + OS
hostname
whoami
pwd
uname -a
cat /etc/os-release

# CPU / memory / disk
nproc
free -h
df -h

# Network basics
ip -br a
```

For Python readiness:

```bash
python3 --version
pip3 --version
```

---

## 6) Ongoing task context: Alignment project

The current repository (`Alignment_project`) is for **English–Chinese phrase alignment** and **POS shift analysis**.

Current artifacts indicate prior runs already generated:
- `source_sentences.txt`
- `target_sentences.txt`
- `source_annotations.jsonl`
- `target_annotations.jsonl`
- `pos_shift_probabilities.csv`
- `alignment_issues.csv`
- `pos_shifts.csv`

### Typical operating loop on VM

1. Pull latest code/data:
   ```bash
   git pull
   ```
2. Install dependencies (once per environment):
   ```bash
   pip install spacy jieba openai pandas
   python -m spacy download en_core_web_sm
   python -m spacy download zh_core_web_sm
   ```
3. Set API key securely:
   ```bash
   export OPENAI_API_KEY="<your_key>"
   ```
4. Run alignment pipeline script (if present in your branch), then inspect outputs.
5. Commit new outputs or code updates with a clear message.

---

## 7) Recommended “comprehensive understanding” checklist

After logging into the VM, gather this snapshot so every session starts with full context:

```bash
# Repo + branch state
pwd
git remote -v
git branch --show-current
git status

# Project inventory
ls

# Recent history and provenance
git log --oneline -n 10

# (Optional) track run outputs chronologically
ls -lt *.csv *.jsonl *.txt 2>/dev/null
```

This gives you fast visibility into:
- what machine you are on,
- what code/data version is active,
- what outputs were produced recently,
- and what to run next.

---

## 8) Quick troubleshooting

- **`Permission denied (publickey)` on push:** ensure your SSH key is added to GitHub and `ssh -T git@github.com` succeeds.
- **`gcloud compute ssh` fails:** confirm project/zone, VM name, IAM role, firewall, and OS Login settings.
- **Missing Python packages/models:** reinstall with `pip` and re-download spaCy models.
- **API failures:** confirm `OPENAI_API_KEY` is set in the current shell.

