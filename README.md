<p align="center">
  <img src="assets/banner.svg" alt="Solana Wallet Analytics" width="950"/>
</p>

<p align="center">
  <img src="assets/rainbow-divider.svg" alt="divider" width="880" />
</p>

<h1 align="center">Solana Wallet Analytics — Haikal Amri</h1>

<p align="center">
  <strong>Solana on‑chain wallet analysis tools & portfolio — Python</strong><br/>
  Toolkit reproducible untuk analisis wallet SOL & SPL tokens, forensik on‑chain, dan dashboard interaktif.
</p>

<p align="center">
  <!-- Badges (update URLs/names setelah repo dibuat) -->
  <a href="https://github.com/ngj86xcvjf-commits/solana-wallet-analytics"><img src="https://img.shields.io/badge/github-solana--wallet--analytics-8A2BE2?style=for-the-badge&logo=github" alt="repo"/></a>
  <img src="https://img.shields.io/badge/language-Python-3776AB?style=for-the-badge&logo=python" alt="python"/>
  <img src="https://img.shields.io/badge/streamlit-demo-orange?style=for-the-badge" alt="streamlit"/>
  <img src="https://img.shields.io/badge/solana-mainnet-00FFA3?style=for-the-badge" alt="solana"/>
  <img src="https://img.shields.io/badge/status-alpha-yellow?style=for-the-badge" alt="status"/>
</p>

---

## Ringkasan singkat
Repositori ini menampilkan portofolio kerja sebagai Blockchain Analyst (Solana). Fokus pada:
- Pengambilan data on‑chain (RPC), parsing SOL & SPL token transfers
- Ringkasan metrik wallet (inbound/outbound, token diversity, fees, activity span)
- Visualisasi aliran token & time-series untuk presentasi hasil
- Demo interaktif (Streamlit) untuk eksplorasi CSV hasil ekstraksi

## Fitur utama
- ✅ Fetch transaksi via Solana RPC (solana-py)
- ✅ Parse dan simpan ringkasan transaksi (CSV)
- ✅ Ringkasan metrik wallet (tx count, avg fee, active span)
- ✅ Dashboard demo Streamlit untuk eksplorasi interaktif
- ✅ Notebook Jupyter reproducible (template)

## Struktur repo
- projects/wallet-analysis/ — fetch_wallet.py, summarize_wallet.py, sample output
- projects/streamlit-dashboard/ — Streamlit demo (app.py)
- assets/ — banner.svg, rainbow-divider.svg (gambar README)
- notebooks/ — notebook analisis contoh
- .github/workflows/ — CI linting
- requirements.txt, .env.example

## Quickstart
1. Clone:
   git clone https://github.com/ngj86xcvjf-commits/solana-wallet-analytics.git
2. Virtualenv & install:
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
3. Set RPC:
   copy .env.example to .env dan isi SOLANA_RPC_URL
4. Fetch transaksi contoh:
   python projects/wallet-analysis/fetch_wallet.py --address <WALLET_PUBKEY>
5. Jalankan demo:
   streamlit run projects/streamlit-dashboard/app.py

## Contoh visual & tips
- Untuk hasil terbaik di GitHub, gunakan file SVG (assets/banner.svg) seperti di repo ini — GitHub merender SVG langsung di README.
- Jika mau tampilan mirip screenshot (dark background, boxed hero), aktifkan GitHub repository dark theme (penggunaannya di client) — README yang saya buat estetika-nya sudah kompatibel dengan dark mode.

---

## Kontak
- Haikal Amri — haikalamri22@icloud.com  
- Dune: https://dune.com/haikal_amri