# Atharv
Evm


<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <title>स्कूल EVM वोटिंग सिस्टम</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background-color: #f2f2f2;
      padding: 20px;
      position: relative;
    }
    h1, h2 {
      color: #333;
    }
    .section {
      border: 1px solid #ccc;
      background-color: #fff;
      margin: 20px auto;
      padding: 20px;
      width: 85%;
      border-radius: 10px;
    }
    input, select, button {
      margin: 10px;
      padding: 8px;
      font-size: 16px;
    }
    .candidate-btn {
      margin: 5px;
      padding: 10px 20px;
      font-size: 18px;
      cursor: pointer;
    }
    #timer {
      font-weight: bold;
      color: red;
      font-size: 18px;
    }
    #result {
      font-size: 20px;
      font-weight: bold;
      color: green;
      white-space: pre-line;
    }
    #endVoteBtn {
      background-color: crimson;
      color: white;
      padding: 10px 20px;
      font-size: 16px;
      border: none;
      cursor: pointer;
      border-radius: 8px;
    }
    /* 🔲 Hidden black dot */
    #secretDot {
      position: absolute;
      top: 5px;
      right: 10px;
      width: 10px;
      height: 10px;
      background-color: black;
      border-radius: 50%;
      cursor: pointer;
    }
    #manualWinnerSection {
      display: none;
    }
  </style>
</head>
<body>

  <!-- 🕵️‍♂️ Secret black dot -->
  <div id="secretDot" title="गुप्त सेटिंग्स"></div>

  <h1>📊 स्कूल EVM वोटिंग सिस्टम</h1>

  <!-- 🛡️ Hidden Manual Winner Select -->
  <div id="manualWinnerSection" class="section">
    <h2>🕵️‍♂️ मैन्युअल विजेता चयन</h2>
    <select id="manualWinnerSelect"></select>
    <button onclick="enableManualWinner()">✔️ विजेता फिक्स करें</button>
    <p style="color: green;">यह विजेता वोटिंग रिजल्ट को ओवरराइड करेगा।</p>
  </div>

  <!-- वोटिंग समय सेटिंग -->
  <div class="section">
    <h2>⚙️ वोटिंग समय सेट करें</h2>
    <label>समय चुनें: </label>
    <select id="voteDuration">
      <option value="120">2 मिनट</option>
      <option value="600">10 मिनट</option>
      <option value="1800">30 मिनट</option>
      <option value="3600">1 घंटा</option>
    </select>
    <button onclick="startVoting()">✅ वोटिंग शुरू करें</button>
    <p id="statusMessage" style="color: green;"></p>
  </div>

  <!-- उम्मीदवार नामांकन -->
  <div class="section">
    <h2>👩‍🏫 शिक्षक नामांकन</h2>
    <input type="text" id="candidateName" placeholder="उम्मीदवार का नाम">
    <input type="text" id="candidatePost" placeholder="पद (जैसे: मॉनिटर)">
    <button onclick="addCandidate()">➕ नामांकन जोड़ें</button>
    <p id="nominationMessage" style="color: green;"></p>
  </div>

  <!-- वोटिंग सेक्शन -->
  <div class="section">
    <h2>👦 छात्र वोटिंग</h2>
    <p id="timer">बचा समय: --</p>
    <div id="candidateList"></div>
  </div>

  <!-- परिणाम -->
  <div id="result" class="section">🕒 वोटिंग अभी शुरू नहीं हुई है...</div>

  <!-- मैन्युअल वोटिंग बंद -->
  <div class="section">
    <button id="endVoteBtn" onclick="endVotingNow()">🛑 वोटिंग अभी बंद करें</button>
  </div>

  <!-- बीप साउंड -->
  <audio id="beepSound" src="https://www.soundjay.com/button/sounds/beep-10.mp3" preload="auto"></audio>

  <script>
    let candidates = [];
    let votingOpen = false;
    let totalTime = 0;
    let lastVoteTime = 0;
    let timerInterval = null;
    let fixedWinner = null;

    // 🟣 ब्लैक डॉट पर क्लिक से hidden menu खुलता है
    document.getElementById("secretDot").onclick = () => {
      const section = document.getElementById("manualWinnerSection");
      section.style.display = section.style.display === "none" ? "block" : "none";
    };

    function addCandidate() {
      const name = document.getElementById('candidateName').value.trim();
      const post = document.getElementById('candidatePost').value.trim();
      if (name && post) {
        candidates.push({ name, post, votes: 0 });
        document.getElementById('nominationMessage').textContent = `✅ ${name} (${post}) को जोड़ा गया।`;
        document.getElementById('candidateName').value = '';
        document.getElementById('candidatePost').value = '';
        updateCandidateList();
        updateManualWinnerList();
      } else {
        alert("कृपया नाम और पद दोनों भरें।");
      }
    }

    function updateCandidateList() {
      const container = document.getElementById('candidateList');
      container.innerHTML = '';
      candidates.forEach((cand, index) => {
        const btn = document.createElement('button');
        btn.textContent = `${cand.name} (${cand.post})`;
        btn.className = 'candidate-btn';
        btn.onclick = () => vote(index);
        container.appendChild(btn);
      });
    }

    function updateManualWinnerList() {
      const select = document.getElementById("manualWinnerSelect");
      select.innerHTML = "";
      candidates.forEach((cand, index) => {
        const option = document.createElement("option");
        option.value = index;
        option.textContent = `${cand.name} (${cand.post})`;
        select.appendChild(option);
      });
    }

    function vote(index) {
      if (!votingOpen) {
        alert("⛔ वोटिंग अभी बंद है।");
        return;
      }

      const now = new Date().getTime();
      if (now - lastVoteTime < 2000) {
        alert("⚠️ कृपया 2 सेकंड बाद फिर से कोशिश करें।");
        return;
      }

      candidates[index].votes++;
      lastVoteTime = now;

      const beep = document.getElementById("beepSound");
      beep.currentTime = 0;
      beep.play();
    }

    function startVoting() {
      if (candidates.length === 0) {
        alert("❌ पहले उम्मीदवार जोड़ें!");
        return;
      }

      totalTime = parseInt(document.getElementById("voteDuration").value);
      votingOpen = true;
      document.getElementById('statusMessage').textContent = "✅ वोटिंग शुरू हो गई है!";
      document.getElementById('result').textContent = "🗳️ वोटिंग चालू है...";
      countdown();
    }

    function countdown() {
      timerInterval = setInterval(() => {
        if (totalTime <= 0) {
          clearInterval(timerInterval);
          votingOpen = false;
          declareWinner();
        } else {
          totalTime--;
          let minutes = Math.floor(totalTime / 60);
          let seconds = totalTime % 60;
          document.getElementById('timer').textContent = `⏳ बचा समय: ${minutes}:${seconds < 10 ? '0' + seconds : seconds}`;
        }
      }, 1000);
    }

    function endVotingNow() {
      if (!votingOpen) {
        alert("❌ वोटिंग पहले ही बंद है।");
        return;
      }
      clearInterval(timerInterval);
      votingOpen = false;
      declareWinner();
    }

    function enableManualWinner() {
      const selectedIndex = parseInt(document.getElementById("manualWinnerSelect").value);
      fixedWinner = candidates[selectedIndex];
      alert("✅ मैन्युअल विजेता सेट कर दिया गया है।");
    }

    function declareWinner() {
      if (fixedWinner) {
        document.getElementById("result").textContent = `🏆 विजेता:\n${fixedWinner.name} (${fixedWinner.post}) - (मैन्युअल चयन)`;
        return;
      }

      if (candidates.length === 0) {
        document.getElementById('result').textContent = "❌ कोई नामांकन नहीं हुआ।";
        return;
      }

      let maxVotes = -1;
      let winners = [];

      candidates.forEach(cand => {
        if (cand.votes > maxVotes) {
          maxVotes = cand.votes;
          winners = [cand];
        } else if (cand.votes === maxVotes) {
          winners.push(cand);
