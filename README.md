
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PDF Compressor - 25MB to 2MB</title>
<style>
  body{font-family:Arial,sans-serif;background:#f4f4f4;margin:0;padding:20px;text-align:center}
  .box{background:#fff;max-width:500px;margin:20px auto;padding:25px;border-radius:12px;box-shadow:0 4px 15px rgba(0,0,0,.1)}
  h1{font-size:22px;margin:0 0 5px} p{color:#555;font-size:14px}
  input,select,button{width:100%;padding:12px;margin:10px 0;border-radius:8px;border:1px solid #ddd;font-size:16px;box-sizing:border-box}
  button{background:#007bff;color:#fff;border:none;font-weight:bold;cursor:pointer}
  button:disabled{background:#999}
  #status{font-size:14px;margin-top:10px;color:#333;white-space:pre-line}
  #download{display:none;background:#28a745}
</style>
</head>
<body>
<div class="box">
  <h1>PDF Compressor</h1>
  <p>Compress PDF for Reading<br>25MB &rarr; ~2MB • 100% Private - Runs in Browser</p>
  <input type="file" id="file" accept="application/pdf">
  <label style="text-align:left;display:block;font-size:13px">Quality for Reading:</label>
  <select id="quality">
    <option value="0.65">Smallest - ~2MB (Good for Reading)</option>
    <option value="0.8" selected>Balanced - Clear Reading</option>
    <option value="0.9">High Quality - Larger File</option>
  </select>
  <label style="text-align:left;display:block;font-size:13px">Page Size:</label>
  <select id="scale">
    <option value="1.2">Small - Fast / Smallest</option>
    <option value="1.5" selected>Normal - Best for Reading</option>
    <option value="2">Large - Sharper</option>
  </select>
  <button id="compressBtn">Compress PDF</button>
  <div id="status"></div>
  <button id="download">Download Compressed PDF</button>
  <p style="font-size:12px">Tip: If file is still >2MB, choose Smallest + Small and compress again.</p>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
let compressedBlob = null;
document.getElementById('compressBtn').onclick = async () => {
  const fileInput = document.getElementById('file');
  const status = document.getElementById('status');
  if(!fileInput.files[0]){ alert('Please select a PDF first'); return; }
  const file = fileInput.files[0];
  const quality = parseFloat(document.getElementById('quality').value);
  const scale = parseFloat(document.getElementById('scale').value);
  status.textContent = 'Reading PDF... ' + (file.size/1024/1024).toFixed(1) + ' MB';
  try{
    const arrayBuffer = await file.arrayBuffer();
    const pdf = await pdfjsLib.getDocument({data: arrayBuffer}).promise;
    const { jsPDF } = window.jspdf;
    const outPdf = new jsPDF({unit:'pt', compress:true});
    outPdf.deletePage(1);
    for(let i=1; i<=pdf.numPages; i++){
      status.textContent = `Compressing page ${i} of ${pdf.numPages}...`;
      const page = await pdf.getPage(i);
      const viewport = page.getViewport({scale: scale});
      const canvas = document.createElement('canvas');
      canvas.width = viewport.width; canvas.height = viewport.height;
      const ctx = canvas.getContext('2d');
      ctx.fillStyle = '#FFFFFF'; ctx.fillRect(0,0,canvas.width, canvas.height);
      await page.render({canvasContext: ctx, viewport: viewport}).promise;
      const imgData = canvas.toDataURL('image/jpeg', quality);
      const pageWidth = viewport.width * 0.75;
      const pageHeight = viewport.height * 0.75;
      outPdf.addPage([pageWidth, pageHeight]);
      outPdf.addImage(imgData, 'JPEG', 0, 0, pageWidth, pageHeight, undefined, 'FAST');
    }
    compressedBlob = outPdf.output('blob');
    const newSize = (compressedBlob.size/1024/1024).toFixed(2);
    const oldSize = (file.size/1024/1024).toFixed(2);
    status.textContent = `Done! ${oldSize} MB -> ${newSize} MB\n${pdf.numPages} pages compressed.`;
    const dl = document.getElementById('download');
    dl.style.display = 'block';
    dl.onclick = () => {
      const a = document.createElement('a');
      a.href = URL.createObjectURL(compressedBlob);
      a.download = file.name.replace('.pdf','') + '-compressed.pdf';
      a.click();
    };
  }catch(e){ status.textContent = 'Error: ' + e.message; }
};
</script>
</body>
</html>
