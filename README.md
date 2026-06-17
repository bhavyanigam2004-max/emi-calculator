# EMI Calculator — Loan Repayment Ledger

A free, single-page EMI (Equated Monthly Instalment) calculator. Enter a loan
amount, annual interest rate, and tenure (in years or months) to get the
monthly EMI, total interest, total payment, and a full month-by-month
amortization schedule.

Built for the Digital Heroes developer trial task.

- **Live demo:** _add your Vercel URL here after deploying_
- **Made by:** Bhavya Nigam — bhavyanigam2004@gmail.com

## How it works

Pure client-side HTML/CSS/JS — no backend, no API keys, no paid services.
The EMI is calculated with the standard formula:

```
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)
```

where `P` is the principal, `r` is the monthly interest rate, and `n` is the
number of months. The amortization table then walks through every month,
splitting each instalment into principal and interest until the balance
reaches zero.

## Run it locally

No build step needed. Just open `index.html` in a browser, or serve it:

```bash
npx serve .
```

## Deploy for free (GitHub + Vercel)

1. **Create a GitHub repo**
   - Go to github.com → New repository → make it **Public** → create it.
   - Upload `index.html` and `README.md` (use "Add file → Upload files" in
     the browser, or `git init`, `git add .`, `git commit`, `git push` if
     you're comfortable with the command line).

2. **Deploy on Vercel (free Hobby plan)**
   - Go to vercel.com → sign up/log in with your GitHub account (free, no
     card required).
   - Click **Add New → Project**, select your GitHub repo, and import it.
   - Framework preset: choose **Other** (it's a static site, no build
     command needed).
   - Click **Deploy**. Vercel will give you a live URL like
     `your-project.vercel.app`.

3. **Double-check the requirements**
   - Tool works and gives correct output ✓
   - "Built for Digital Heroes" button links to https://digitalheroesco.com ✓
   - Your full name and email are visible on the page ✓
   - Live on Vercel's free plan ✓
   - Public GitHub repo ✓
   - Add the project to your portfolio
   - ₹0 spent anywhere ✓

## Submission template

```
Live tool URL: <your-vercel-url>
GitHub repo: <your-public-repo-url>
Name: Bhavya Nigam
Email: bhavyanigam2004@gmail.com
What it is: An EMI calculator that works out monthly loan instalments,
total interest, and a full repayment schedule — I built it because I've
personally had to calculate EMI manually before taking a loan and wanted
something faster and free.
Portfolio link: <your-portfolio-url showing this project added>
```
