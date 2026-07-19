<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>AI動物図鑑 - 撮影版</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    * { -webkit-tap-highlight-color: transparent; }
  </style>
</head>
<body class="bg-gray-100 min-h-screen p-4">

  <!-- 設定パネル -->
  <div id="apiPanel" class="bg-white p-4 rounded-xl shadow mb-4">
    <label class="block text-sm font-bold mb-2">Gemini APIキー (AIzaで始まるもの)</label>
    <input type="password" id="apiKeyInput" class="w-full border p-2 rounded mb-2">
    <button onclick="saveKey()" class="bg-emerald-600 text-white w-full py-2 rounded">キーを保存</button>
  </div>

  <!-- カメラ操作 -->
  <div class="bg-white p-4 rounded-xl shadow">
    <label class="block border-2 border-dashed border-emerald-400 p-8 text-center cursor-pointer">
      <span class="text-emerald-600 font-bold">写真を撮影して分析</span>
      <input type="file" id="imageInput" accept="image/*" capture="environment" class="hidden">
    </label>
    <img id="preview" class="w-full mt-4 rounded hidden">
    <button id="analyzeBtn" class="hidden bg-blue-600 text-white w-full py-3 rounded mt-4">AIで判定開始</button>
  </div>

  <!-- 結果表示 -->
  <div id="resultBox" class="mt-4 p-4 bg-white rounded shadow hidden">
    <h2 id="resName" class="font-bold text-xl"></h2>
    <p id="resDesc" class="text-sm text-gray-600 mt-2"></p>
  </div>

  <script>
    let apiKey = localStorage.getItem('animal_key') || "";
    document.getElementById('apiKeyInput').value = apiKey;

    function saveKey() {
      apiKey = document.getElementById('apiKeyInput').value.trim();
      localStorage.setItem('animal_key', apiKey);
      alert("キーを保存しました。");
    }

    const imageInput = document.getElementById('imageInput');
    const preview = document.getElementById('preview');
    const analyzeBtn = document.getElementById('analyzeBtn');

    imageInput.onchange = (e) => {
      const reader = new FileReader();
      reader.onload = (ev) => {
        preview.src = ev.target.result;
        preview.classList.remove('hidden');
        analyzeBtn.classList.remove('hidden');
      };
      reader.readAsDataURL(e.target.files[0]);
    };

    analyzeBtn.onclick = async () => {
      if(!apiKey.startsWith("AIza")) { alert("APIキーが正しくありません。AIzaから始まるものを設定してください。"); return; }
      
      const resBox = document.getElementById('resultBox');
      resBox.classList.add('hidden');
      alert("分析を開始します。通信には数秒かかります...");

      try {
        const base64Data = preview.src.split(',')[1];
        const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${apiKey}`, {
          method: 'POST',
          headers: {'Content-Type': 'application/json'},
          body: JSON.stringify({
            contents: [{parts: [{text: "この動物の名前と解説をJSONで答えて {name: '名前', description: '解説'}"}, {inlineData: {mimeType: "image/jpeg", data: base64Data}}]}],
            generationConfig: {responseMimeType: "application/json"}
          })
        });

        const json = await response.json();
        
        // エラー詳細チェック
        if (!response.ok) {
          throw new Error(json.error ? json.error.message : "サーバーエラーが発生しました");
        }
        if (!json.candidates || json.candidates.length === 0) {
          throw new Error("AIから回答が得られませんでした");
        }

        const data = JSON.parse(json.candidates[0].content.parts[0].text);
        document.getElementById('resName').textContent = data.name;
        document.getElementById('resDesc').textContent = data.description;
        resBox.classList.remove('hidden');

      } catch (e) {
        alert("エラーが発生しました: " + e.message);
      }
    };
  </script>
</body>
</html># -
