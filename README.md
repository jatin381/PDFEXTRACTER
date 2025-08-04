
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>PDF Extractor with Voice & Translation</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.4.120/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5.0.3/dist/tesseract.min.js"></script>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: #f1f1f1;
      padding: 20px;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    input[type="file"], button, select {
      display: block;
      margin: 10px auto;
      padding: 10px 20px;
      font-size: 16px;
      border: none;
      border-radius: 6px;
      background: #007bff;
      color: white;
      cursor: pointer;
    }
    select {
      background: white;
      color: #007bff;
      border: 2px solid #007bff;
      width: 200px;
      text-align: center;
    }
    #output {
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      max-width: 900px;
      margin: auto;
      white-space: pre-wrap;
      box-shadow: 0 0 15px rgba(0,0,0,0.1);
      overflow-y: auto;
      max-height: 60vh;
    }
    #summary {
      background: #dff0d8;
      color: #3c763d;
      padding: 15px;
      border-radius: 6px;
      max-width: 900px;
      margin: 15px auto;
      font-style: italic;
    }
  </style>
</head>
<body>

<h1>📄 PDF Extractor </h1>

<input type="file" id="pdfFile" accept="application/pdf" />
<select id="langSelect">
  <option value="en-US">🔊 English (Read Aloud)</option>
  <option value="hi-IN">🔊 Hindi (Read Aloud)</option>
</select>
<select id="translateSelect">
  <option value="none">🌐 Translate Text To...</option>
  <option value="en">English</option>
  <option value="hi">Hindi</option>
</select>

<button id="downloadBtn" style="display:none;">⬇️ Download as .txt</button>
<button id="readBtn" style="display:none;">🔊 Read Aloud</button>
<button id="translateBtn" style="display:none;">🌐 Translate Text</button>

<div id="summary" style="display:none;"></div>
<div id="output">Upload a PDF file to view extracted text.</div>

<script>
  const fileInput = document.getElementById('pdfFile');
  const output = document.getElementById('output');
  const downloadBtn = document.getElementById('downloadBtn');
  const summaryDiv = document.getElementById('summary');
  const readBtn = document.getElementById('readBtn');
  const langSelect = document.getElementById('langSelect');
  const translateSelect = document.getElementById('translateSelect');
  const translateBtn = document.getElementById('translateBtn');

  function summarizeText(text, count = 3) {
    const sentences = text.split('.').filter(s => s.length > 40);
    sentences.sort((a, b) => b.length - a.length);
    return sentences.slice(0, count).join('. ') + '.';
  }

  function downloadText(filename, content) {
    const blob = new Blob([content], { type: 'text/plain' });
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = filename;
    link.click();
  }

  async function performOCRFromPDF(pdf, pageNum) {
    const page = await pdf.getPage(pageNum);
    const viewport = page.getViewport({ scale: 2 });
    const canvas = document.createElement('canvas');
    const context = canvas.getContext('2d');
    canvas.height = viewport.height;
    canvas.width = viewport.width;
    await page.render({ canvasContext: context, viewport }).promise;
    const dataUrl = canvas.toDataURL();
    const result = await Tesseract.recognize(dataUrl, 'eng');
    return result.data.text;
  }

  fileInput.addEventListener('change', async function () {
    const file = this.files[0];
    if (!file) return;

    output.textContent = 'Extracting text... please wait...';
    summaryDiv.style.display = 'none';
    downloadBtn.style.display = 'none';
    readBtn.style.display = 'none';
    translateBtn.style.display = 'none';

    const reader = new FileReader();
    reader.onload = async function () {
      const typedArray = new Uint8Array(this.result);
      const pdf = await pdfjsLib.getDocument(typedArray).promise;
      let finalText = '';

      for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
        const page = await pdf.getPage(pageNum);
        const textContent = await page.getTextContent();

        if (!textContent.items || textContent.items.length === 0) {
          const ocrText = await performOCRFromPDF(pdf, pageNum);
          finalText += `\n\n--- Page ${pageNum} (OCR) ---\n${ocrText}`;
          continue;
        }

        const lines = [];
        let lastY = null;
        let line = [];

        textContent.items.forEach(item => {
          const { str, transform } = item;
          const y = transform[5];

          if (lastY === null || Math.abs(lastY - y) < 5) {
            line.push(str);
          } else {
            lines.push(line.join(' '));
            line = [str];
          }
          lastY = y;
        });

        if (line.length) lines.push(line.join(' '));
        finalText += `\n\n--- Page ${pageNum} ---\n${lines.join('\n')}`;
      }

      output.textContent = finalText || 'No readable text found.';

      if (finalText.length > 20) {
        downloadBtn.style.display = 'block';
        readBtn.style.display = 'block';
        translateBtn.style.display = 'block';
        const summary = summarizeText(finalText);
        summaryDiv.style.display = 'block';
        summaryDiv.textContent = '📝 Summary:\n' + summary;
      }
    };

    reader.readAsArrayBuffer(file);
  });

  downloadBtn.addEventListener('click', () => {
    downloadText('extracted_text.txt', output.textContent);
  });

  readBtn.addEventListener('click', () => {
    const text = output.textContent;
    if (!text) return;

    const lang = langSelect.value;
    const utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = lang;
    utterance.rate = 1;

    const voices = speechSynthesis.getVoices();
    const match = voices.find(v => v.lang === lang);
    if (match) utterance.voice = match;

    speechSynthesis.cancel();
    speechSynthesis.speak(utterance);
  });

  translateBtn.addEventListener('click', () => {
    const text = output.textContent;
    const lang = translateSelect.value;
    if (lang === 'none') {
      alert('Please select a target language to translate.');
      return;
    }
    const encoded = encodeURIComponent(text);
    const url = `https://translate.google.com/?sl=auto&tl=${lang}&text=${encoded}&op=translate`;
    window.open(url, '_blank');
  });

  // Ensure voices load correctly
  speechSynthesis.onvoiceschanged = () => {};
</script>

</body>
</html>
