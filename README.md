# Solana Wallet Analytics — Haikal Amri

Portofolio proyek sebagai Blockchain Analyst fokus pada ekosistem Solana. Repositori ini berisi toolkit reproducible untuk analisis wallet on‑chain, notebook riset, dan demo dashboard interaktif.

## Fitur utama
- Pengambilan transaksi Solana (SOL & SPL tokens) via RPC
- Ringkasan metrik wallet: inbound/outbound, token diversity, tx frequency
- Visualisasi aliran token dan time-series
- Template Streamlit untuk eksplorasi interaktif
- Notebook Jupyter reproducible untuk analisis contoh

## Struktur repo
- projects/wallet-analysis/ — skrip Python untuk fetch dan ringkasan
- projects/streamlit-dashboard/ — demo Streamlit untuk eksplorasi CSV output
- notebooks/ — Jupyter notebooks contoh
- .github/workflows/ — CI linting

## Quickstart
1. Clone repo:
   git clone https://github.com/ngj86xcvjf-commits/solana-wallet-analytics.git
2. Buat virtualenv & install:
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
3. Set .env (contoh):
   SOLANA_RPC_URL=https://your-solana-rpc.example
4. Jalankan contoh fetch:
   python projects/wallet-analysis/fetch_wallet.py --address <WALLET_PUBKEY>
5. Jalankan demo Streamlit:
   streamlit run projects/streamlit-dashboard/app.py

## Kontak
- Haikal Amri
- Email: haikalamri22@icloud.com
- Dune: https://dune.com/haikal_amri