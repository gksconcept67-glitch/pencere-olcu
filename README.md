# Pencere Ölçü

Prise de cotes fenêtres et volets (GKS Concept). Tek sayfalık uygulama: `index.html`.

- Veriler telefonun/bilgisayarın tarayıcısında saklanır (localStorage).
- Menüdeki "Yedek al" / "Yedekten yükle" ile veriler dosyaya alınır ve geri yüklenir.
- PDF ve Fiche Fransızca üretilir (jsPDF, `jspdf.umd.min.js`, depoda yerel kopya).
- `sw.js` ve `manifest.webmanifest` sayesinde telefonda ana ekrana eklenebilir, internet yokken de açılır.
