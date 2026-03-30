<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>學測單字衝刺工具</title>
    <style>
        body {
            font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            color: #333;
        }
        .card {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            text-align: center;
            width: 350px;
            min-height: 300px;
        }
        .word {
            font-size: 36px;
            font-weight: bold;
            color: #4a148c;
            margin-bottom: 10px;
        }
        .pronunciation {
            color: #777;
            font-style: italic;
            margin-bottom: 20px;
        }
        #meaning-area {
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid #eee;
            display: none; /* 預設隱藏 */
        }
        .chinese {
            font-size: 22px;
            color: #e67e22;
            font-weight: bold;
        }
        .example {
            font-size: 14px;
            color: #555;
            margin-top: 10px;
            text-align: left;
            line-height: 1.4;
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-size: 16px;
            transition: 0.3s;
        }
        .btn-next { background: #4a148c; color: white; }
        .btn-show { background: #eee; color: #333; margin-right: 10px; }
        button:hover { opacity: 0.8; }
    </style>
</head>
<body>

<div class="card">
    <div id="word-display" class="word">準備好了嗎？</div>
    <div id="pron-display" class="pronunciation">GSAT Vocab Master</div>
    
    <div id="meaning-area">
        <div id="chinese-display" class="chinese">點擊下方按鈕開始</div>
        <div id="example-display" class="example"></div>
    </div>

    <div style="margin-top: 30px;">
        <button class="btn-show" onclick="showMeaning()">顯示意思</button>
        <button class="btn-next" onclick="nextWord()">下一個</button>
    </div>
</div>

<script>
    // 這裡可以無限擴充學測單字
    const vocabList = [
        { word: "Pivotal", pron: "/ˈpɪv.ə.t̬əl/", chinese: "關鍵的；核心的", example: "The speech was a pivotal moment in his career. (這場演講是他職業生涯中的關鍵時刻。)" },
        { word: "Crucial", pron: "/ˈkruː.ʃəl/", chinese: "至關重要的", example: "Vitamins are crucial for maintaining good health. (維生素對於維持健康至關重要。)" },
        { word: "Abundant", pron: "/əˈbʌn.dənt/", chinese: "豐富的；充足的", example: "The country has abundant natural resources. (這個國家擁有豐富的天然資源。)" },
        { word: "Resilient", pron: "/rɪˈzɪl.jənt/", chinese: "有彈性的；恢復力強的", example: "She is resilient and soon got over the shock. (她很有韌性，很快就從震驚中恢復過來。)" },
        { word: "Substitute", pron: "/ˈsʌb.stə.tuːt/", chinese: "代替；替換", example: "You can substitute honey for sugar in this recipe. (在這個食譜中，你可以用蜂蜜代替糖。)" }
    ];

    function nextWord() {
        const randomIndex = Math.floor(Math.random() * vocabList.length);
        const item = vocabList[randomIndex];
        
        document.getElementById("word-display").innerText = item.word;
        document.getElementById("pron-display").innerText = item.pron;
        document.getElementById("chinese-display").innerText = item.chinese;
        document.getElementById("example-display").innerText = item.example;
        
        // 隱藏答案區
        document.getElementById("meaning-area").style.display = "none";
    }

    function showMeaning() {
        document.getElementById("meaning-area").style.display = "block";
    }
</script>

</body>
</html>
