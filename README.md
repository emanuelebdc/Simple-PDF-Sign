# Simple PDF Sign // 100% Private Client-Side PDF Signing & Stamping

<p align="center">
  <img src="assets/social-preview.jpg" alt="Simple PDF Sign Cover Artwork" width="100%">
</p>

> **"Sign, stamp, and export PDF documents in seconds directly in your browser."**  
> Zero accounts. Zero cloud uploads. Zero subscriptions. 100% client-side privacy.  
> A lightweight, zero-backend web utility engineered for professionals who need to apply signatures, company stamps, and dates to contracts, NDAs, and agreements without exfiltrating sensitive corporate files to third-party clouds.

[![Live Web Tool](https://img.shields.io/badge/Live_Tool-emanuelebdc.com%2Fprojects%2Fsimple--pdf--sign-dfff00?style=for-the-badge&logo=googlechrome&logoColor=000000)](https://emanuelebdc.com/projects/simple-pdf-sign/app/)
[![YouTube Demo](https://img.shields.io/badge/YouTube-Video_Walkthrough-red?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/_kEl7B9Udy4)
[![GitHub Repo](https://img.shields.io/badge/GitHub-emanuelebdc%2FSimple--PDF--Sign-black?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emanuelebdc/Simple-PDF-Sign)
[![Privacy](https://img.shields.io/badge/Privacy-100%25_Client--Side-10b981?style=for-the-badge)](https://github.com/emanuelebdc/Simple-PDF-Sign)
[![License: MIT](https://img.shields.io/badge/License-MIT-black?style=for-the-badge)](LICENSE)

---

## ✦ The Genesis & Why This Exists

Every independent professional, corporate consultant, and studio director encounters this routine irritation:
You receive an agreement, lease contract, NDA, or invoice in PDF format. You merely need to stamp your signature PNG onto page 4, add the date, and email it back.

What are the conventional options available today?
1. **Commercial Cloud PDF SaaS**: Services like Smallpdf, Adobe Acrobat Online, or DocuSign force you to register an account, impose strict daily usage caps, bombard you with aggressive paywalls, and most alarmingly: **require uploading confidential financial and legal contracts to remote multi-tenant cloud servers**.
2. **Bloated Desktop Software Suites**: Installing 1GB+ desktop software packages that constantly prompt for cloud logins, demand subscription licenses, and consume heavy background RAM.

I built **Simple PDF Sign** in Milan out of pure necessity: **an instantaneous, razor-sharp web utility that lets you drop a PDF, paste your signature or official seal, position and scale it in real-time, and download the finished document in under 15 seconds.**

**Your documents never leave your machine.** Every byte of PDF parsing, canvas rendering, vector scaling, and document flattening executes strictly inside your browser's local sandbox RAM.

---

## ✦ Interfaccia Visiva & Screenshot Reale

<p align="center">
  <img src="assets/screenshot.jpg" alt="Simple PDF Sign — Interfaccia di Timbratura e Firma Digitale" width="100%">
</p>
<p align="center"><em>Workspace interattivo: caricamento PDF drag-and-drop, posizionamento millimetrico della firma trasparente e apposizione del timbro aziendale 100% in locale.</em></p>

---

## ✦ Video Walkthrough in Action

Watch the complete 15-second signing workflow demonstrated live:

<p align="center">
  <a href="https://youtu.be/_kEl7B9Udy4">
    <img src="https://img.youtube.com/vi/_kEl7B9Udy4/maxresdefault.jpg" alt="Simple PDF Sign Walkthrough Video" width="85%">
  </a>
</p>

---

## ✦ Come si usa

1. Apri un PDF oppure scegli **Prova con un PDF demo**.
2. Scegli **Firma** per disegnarla con mouse, dito o penna, importare un’immagine o riutilizzare una firma salvata nel browser.
3. Posiziona e ridimensiona la firma sulla pagina. Usa **Testo** per aggiungere una data o una nota.
4. Scegli **Scarica PDF** per esportare una nuova copia. L’app aggiunge una firma visiva.

## ✦ Download e avvio locale

Scarica [simple-pdf-sign.zip](https://github.com/emanuelebdc/Simple-PDF-Sign/raw/refs/heads/main/simple-pdf-sign.zip), estrailo e avvia un server locale dalla cartella estratta. Anche la copia clonata della repo funziona con lo stesso comando, eseguito dalla sua radice.

```bash
python3 -m http.server 8766 --bind 127.0.0.1
```

Apri [http://127.0.0.1:8766/](http://127.0.0.1:8766/). PDF.js e pdf-lib sono inclusi in `vendor/`. La versione online è installabile come app e può funzionare offline dopo il primo caricamento. I PDF restano sul dispositivo.

Questa versione deriva da [NAKED. Personal Tools](https://github.com/emaf205/naked-personal-tools/tree/8eba44b/site/tools/simple-pdf-sign). Lo ZIP v1, lo screenshot e il video documentano la prima versione. Per le licenze delle librerie consulta [THIRD_PARTY.md](THIRD_PARTY.md).

---

## ✦ Autore & Filosofia del Progetto

Ideato, progettato e sviluppato da **[Emanuele BDC](https://emaf205.com)** a Milano.  
Pubblicato all'interno del laboratorio di strumenti indipendenti **[EmaF205 Ideas Hub](https://emanuelebdc.com/ideas/)**.

Costruito per professionisti, consulenti e studi che esigono sovranità digitale, rispetto maniacale della privacy e velocità d'esecuzione senza compromessi.

Rilasciato sotto licenza open-source **[MIT License](LICENSE)**. Libero per utilizzi personali e commerciali.
